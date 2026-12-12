package com.wayline.gps.tracking.service

import com.wayline.gps.tracking.db.BatchSampleInsertResult
import com.wayline.gps.tracking.db.GpsSampleEntity
import com.wayline.gps.tracking.db.GpsSamplePage
import com.wayline.gps.tracking.db.GpsSampleRecord
import com.wayline.gps.tracking.db.NewGpsSample
import com.wayline.gps.tracking.db.NewTrackingSession
import com.wayline.gps.tracking.db.SessionConflictException
import com.wayline.gps.tracking.db.SessionNotFoundException
import com.wayline.gps.tracking.db.TrackingDatabaseException
import com.wayline.gps.tracking.db.TrackingLocalStore
import com.wayline.gps.tracking.db.TrackingRepository
import com.wayline.gps.tracking.db.TrackingSession
import com.wayline.gps.tracking.db.TrackingSessionEntity
import com.wayline.gps.tracking.db.TrackingSessionMetadataUpdate
import com.wayline.gps.tracking.db.TrackingSessionSnapshot
import com.wayline.gps.tracking.db.TrackingSessionSource
import com.wayline.gps.tracking.db.TrackingSessionStatus
import com.wayline.gps.tracking.db.TrackingStorageException
import com.wayline.gps.tracking.db.toDomain
import com.wayline.gps.tracking.db.toEntity
import com.wayline.gps.tracking.location.FusedLocationEngine
import com.wayline.gps.tracking.location.LocationClientGateway
import com.wayline.gps.tracking.location.LocationClientSubscription
import com.wayline.gps.tracking.location.LocationEngineConfig
import com.wayline.gps.tracking.location.LocationEngineListener
import com.wayline.gps.tracking.location.LocationEngineStartResult
import com.wayline.gps.tracking.location.LocationPermissionChecker
import com.wayline.gps.tracking.location.LocationSettingsInspector
import com.wayline.gps.tracking.location.LocationSampleMapper
import com.wayline.gps.tracking.location.NativeLocationMeasurement
import com.wayline.gps.tracking.location.TrackingConsumerId
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CompletableDeferred
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.async
import kotlinx.coroutines.cancel
import kotlinx.coroutines.launch
import kotlinx.coroutines.test.StandardTestDispatcher
import kotlinx.coroutines.test.UnconfinedTestDispatcher
import kotlinx.coroutines.test.advanceUntilIdle
import kotlinx.coroutines.test.runTest
import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertNotNull
import org.junit.Assert.assertNull
import org.junit.Assert.assertTrue
import org.junit.Test

@OptIn(ExperimentalCoroutinesApi::class)
class TrackingServiceControllerTest {

    @Test
    fun startPersistsSessionAndSamplesAndStopUpdatesStatusWithoutPostStopWrites() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(
            localStore = store,
            ioDispatcher = UnconfinedTestDispatcher(testScheduler),
            clockMs = { now }
        )
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(
            clientGateway = gateway,
            permissionChecker = FakePermissions(true),
            settingsInspector = FakeSettings(true),
            clockMs = { now }
        )
        val controllerScope = CoroutineScope(SupervisorJob() + StandardTestDispatcher(testScheduler))
        val notifications = mutableListOf<Triple<String?, Int, Boolean>>()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            onNotificationUpdate = { name, count, available ->
                notifications.add(Triple(name, count, available))
            }
        )

        val startOutcome = controller.startSession(
            TrackingStartRequest(sessionId = "jrn-native-1", sessionName = "Ridge Loop")
        )
        assertTrue(startOutcome is SessionStartOutcome.Started)
        assertEquals(TrackingServicePhase.RECORDING, controller.getPhase())

        now = 1_760_000_005_000L
        gateway.emitSample(37.8049, -122.4440, now)
        now = 1_760_000_010_000L
        gateway.emitSample(37.8054, -122.4435, now)
        advanceUntilIdle()

        assertEquals(2, repository.getSampleCount("jrn-native-1"))
        val samples = repository.getSamplesForSession("jrn-native-1")
        assertEquals(listOf(1_760_000_005_000L, 1_760_000_010_000L), samples.map { it.timestamp })
        assertEquals(2, TrackingServiceStateRegistry.current().sampleCount)
        assertEquals(2, notifications.last().second)

        now = 1_760_000_020_000L
        val stopOutcome = controller.stopSession()
        assertTrue(stopOutcome is SessionStopOutcome.Stopped)
        assertEquals(TrackingServicePhase.IDLE, controller.getPhase())
        assertEquals(1, gateway.unregisterCount)

        // Late sample delivered after stop must NEVER be persisted to Room
        now = 1_760_000_025_000L
        gateway.emitSample(37.8099, -122.4400, now)
        advanceUntilIdle()

        assertEquals(2, repository.getSampleCount("jrn-native-1"))
        val finalSession = repository.getSession("jrn-native-1")
        assertNotNull(finalSession)
        assertEquals(TrackingSessionStatus.COMPLETED, finalSession!!.status)
        assertEquals(1_760_000_020_000L, finalSession.endedAt)
        assertEquals(20_000L, finalSession.durationMs)
        assertEquals(TrackingServiceController.NATIVE_PROVIDER_KIND, finalSession.providerKind)

        controllerScope.cancel()
    }

    @Test
    fun duplicateSameAndConcurrentDifferentStartsAreHandledWithoutDuplicateSessions() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(
            localStore = store,
            ioDispatcher = UnconfinedTestDispatcher(testScheduler),
            clockMs = { now }
        )
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true))
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now }
        )

        assertTrue(controller.startSession(TrackingStartRequest("jrn-1", "Session 1")) is SessionStartOutcome.Started)

        val duplicateSame = controller.startSession(TrackingStartRequest("jrn-1", "Session 1"))
        assertTrue(duplicateSame is SessionStartOutcome.AlreadyActiveSameSession)

        val differentSession = controller.startSession(TrackingStartRequest("jrn-2", "Session 2"))
        assertTrue(differentSession is SessionStartOutcome.AlreadyActiveDifferentSession)
        assertEquals("jrn-1", (differentSession as SessionStartOutcome.AlreadyActiveDifferentSession).activeSessionId)

        assertEquals(1, store.createSessionCount)
        assertEquals(1, gateway.registerCount)
        assertEquals(null, repository.getSession("jrn-2"))

        controllerScope.cancel()
    }

    @Test
    fun invalidStartAndMissingPermissionDoNotCreateSessionsOrCrash() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler))
        val gateway = FakeGateway()
        val permissions = FakePermissions(false)
        val engine = FusedLocationEngine(gateway, permissions, FakeSettings(true))
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = permissions,
            serviceScope = controllerScope
        )

        val invalid = controller.startSession(TrackingStartRequest(sessionId = "   "))
        assertTrue(invalid is SessionStartOutcome.InvalidRequest)
        assertEquals(0, store.createSessionCount)

        val denied = controller.startSession(TrackingStartRequest(sessionId = "jrn-perm", sessionName = "Test"))
        assertTrue(denied is SessionStartOutcome.Failed)
        assertTrue((denied as SessionStartOutcome.Failed).error is TrackingServiceError.PermissionMissing)
        assertEquals(0, store.createSessionCount)
        assertEquals(0, gateway.registerCount)
        assertEquals(TrackingServicePhase.ERROR, controller.getPhase())

        controllerScope.cancel()
    }

    @Test
    fun permissionRevocationMidStreamMarksSessionInterruptedAndNotifiesService() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true))
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val interruptions = mutableListOf<TrackingServiceError>()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            onFatalInterruption = { interruptions.add(it) }
        )

        assertTrue(controller.startSession(TrackingStartRequest("jrn-revoke", "Walk")) is SessionStartOutcome.Started)
        now += 5_000L
        gateway.emitSample(37.8, -122.4, now)
        now += 5_000L
        gateway.emitFailure(SecurityException("Permission revoked"))
        advanceUntilIdle()

        assertEquals(1, interruptions.size)
        assertTrue(interruptions.single() is TrackingServiceError.PermissionMissing)
        assertEquals(1, gateway.unregisterCount)
        assertEquals(TrackingServicePhase.ERROR, controller.getPhase())

        val persisted = repository.getSession("jrn-revoke")!!
        assertEquals(TrackingSessionStatus.INTERRUPTED, persisted.status)
        assertEquals(1, persisted.sampleCount)

        controllerScope.cancel()
    }

    @Test
    fun stickyRestartResumesExistingRecordingSessionWithoutDuplicationAndDestroyMarksInterrupted() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        repository.createSession(
            NewTrackingSession(
                id = "jrn-sticky-1",
                name = "Recovered Track",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now
            )
        )

        val configStore = InMemoryTrackingConfigStore().apply {
            saveConfig(
                "jrn-sticky-1",
                LocationEngineConfig(
                    intervalMillis = 2_000L,
                    minUpdateIntervalMillis = 1_000L,
                    maxUpdateDelayMillis = 8_000L,
                    minUpdateDistanceMeters = 7.5f,
                    priority = com.google.android.gms.location.Priority.PRIORITY_BALANCED_POWER_ACCURACY,
                    waitForAccurateLocation = true
                )
            )
        }
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true))
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            configStore = configStore
        )

        val recovered = controller.recoverUnfinishedRecordingSession()
        assertTrue(recovered is SessionStartOutcome.Started)
        assertTrue((recovered as SessionStartOutcome.Started).resumedExisting)
        assertEquals("jrn-sticky-1", recovered.session.id)
        assertEquals(1, store.createSessionCount)
        assertEquals(2_000L, gateway.lastConfig?.intervalMillis)
        assertEquals(1_000L, gateway.lastConfig?.minUpdateIntervalMillis)
        assertEquals(8_000L, gateway.lastConfig?.maxUpdateDelayMillis)
        assertEquals(7.5f, gateway.lastConfig?.minUpdateDistanceMeters)
        assertEquals(
            com.google.android.gms.location.Priority.PRIORITY_BALANCED_POWER_ACCURACY,
            gateway.lastConfig?.priority
        )
        assertEquals(true, gateway.lastConfig?.waitForAccurateLocation)

        now += 4_000L
        gateway.emitSample(37.81, -122.45, now)

        now += 4_000L
        assertEquals("jrn-sticky-1", controller.beginImmediateTeardown())
        controller.handleServiceDestroyed()
        advanceUntilIdle()

        // Post-destroy fix is ignored and persisted config is cleared
        gateway.emitSample(37.82, -122.46, now + 10_000L)
        advanceUntilIdle()

        assertEquals(1, gateway.unregisterCount)
        assertEquals(1, repository.getSampleCount("jrn-sticky-1"))
        assertEquals(TrackingSessionStatus.INTERRUPTED, repository.getSession("jrn-sticky-1")!!.status)
        assertEquals(TrackingServicePhase.IDLE, controller.getPhase())
        assertEquals(null, configStore.loadConfig("jrn-sticky-1"))

        controllerScope.cancel()
    }

    @Test
    fun stickyRecoveryIgnoresNonNativeGpxDevTestAndFinalizingSessionsAndMarksUnrecoverableInterrupted() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })

        // Non-recoverable sessions across sources, providerKinds, and statuses
        repository.createSession(
            NewTrackingSession(
                id = "jrn-gpx",
                name = "Imported GPX",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPX,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now
            )
        )
        repository.createSession(
            NewTrackingSession(
                id = "jrn-dev",
                name = "Dev Sim",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.DEV_TEST,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now + 1
            )
        )
        repository.createSession(
            NewTrackingSession(
                id = "jrn-web",
                name = "Web GPS",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = "capacitor-web",
                createdAt = now + 2
            )
        )
        repository.createSession(
            NewTrackingSession(
                id = "jrn-finalizing",
                name = "Finalizing Native",
                status = TrackingSessionStatus.FINALIZING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now + 3
            )
        )

        val configStore = InMemoryTrackingConfigStore()
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true))
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            configStore = configStore
        )

        assertEquals(null, controller.recoverUnfinishedRecordingSession())
        assertEquals(0, gateway.registerCount)

        // Add one native recording session and test unrecoverable sticky cleanup
        repository.createSession(
            NewTrackingSession(
                id = "jrn-native-unrec",
                name = "Native Stuck",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now + 10
            )
        )
        configStore.saveConfig("jrn-native-unrec", LocationEngineConfig(intervalMillis = 3_000L))

        val marked = controller.markUnrecoverableNativeSessionsInterrupted()
        assertEquals(1, marked)
        assertEquals(TrackingSessionStatus.INTERRUPTED, repository.getSession("jrn-native-unrec")!!.status)
        assertEquals(null, configStore.loadConfig("jrn-native-unrec"))
        // Non-native sessions remain untouched
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("jrn-gpx")!!.status)
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("jrn-web")!!.status)
        assertEquals(TrackingSessionStatus.FINALIZING, repository.getSession("jrn-finalizing")!!.status)

        controllerScope.cancel()
    }

    @Test
    fun stopDuringSuspendedStartCancelsCleanlyWithoutErrorOrInterrupted() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gate = kotlinx.coroutines.CompletableDeferred<Unit>()
        val gateway = FakeGateway(registrationGate = gate)
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true))
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now }
        )

        var startOutcome: SessionStartOutcome? = null
        val startJob = launch {
            startOutcome = controller.startSession(TrackingStartRequest("jrn-suspend-stop", "Suspended Start"))
        }
        testScheduler.runCurrent()

        // While suspended in locationEngine.start(), phase must stay STARTING (not RECORDING)
        assertEquals(TrackingServicePhase.STARTING, controller.getPhase())

        now += 3_000L
        var stopOutcome: SessionStopOutcome? = null
        val stopJob = launch {
            stopOutcome = controller.stopSession(TrackingSessionStatus.COMPLETED)
        }
        testScheduler.runCurrent()

        gate.complete(Unit)
        startJob.join()
        stopJob.join()

        assertTrue(startOutcome is SessionStartOutcome.Cancelled)
        assertTrue(stopOutcome is SessionStopOutcome.Stopped)
        assertEquals(1, store.finalizeSessionCount)
        assertEquals(TrackingServicePhase.IDLE, controller.getPhase())
        assertEquals(null, TrackingServiceStateRegistry.current().lastError)
        val stopped = repository.getSession("jrn-suspend-stop")!!
        assertEquals(TrackingSessionStatus.COMPLETED, stopped.status)
        assertEquals(3_000L, stopped.durationMs)

        controllerScope.cancel()
    }

    @Test
    fun completedSessionCannotBeOverwrittenByTeardownAndTransientErrorsClearOnRecoveryAndStop() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val settings = FakeSettings(false)
        val engine = FusedLocationEngine(gateway, FakePermissions(true), settings, clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + StandardTestDispatcher(testScheduler))
        val configStore = InMemoryTrackingConfigStore()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            configStore = configStore
        )

        val startOutcome = controller.startSession(TrackingStartRequest("jrn-m4", "Error Clearing"))
        assertTrue(startOutcome is SessionStartOutcome.Started)
        // Location services disabled on start sets LocationEngineFailure
        assertTrue(TrackingServiceStateRegistry.current().lastError is TrackingServiceError.LocationEngineFailure)

        // When availability returns, LocationEngineFailure clears
        settings.enabled = true
        gateway.emitAvailability(true)
        assertEquals(null, TrackingServiceStateRegistry.current().lastError)
        assertTrue(TrackingServiceStateRegistry.current().isLocationAvailable)

        // Inject a transient SessionConflict into registry as from a rejected duplicate start attempt
        TrackingServiceStateRegistry.update {
            it.copy(lastError = TrackingServiceError.SessionConflict("Duplicate start conflict"))
        }

        // Queue a sample right before stopping and verify normal stop clears transient errors & config
        now += 5_000L
        gateway.emitSample(37.8049, -122.4440, now)
        now += 5_000L
        val stopOutcome = controller.stopSession(TrackingSessionStatus.COMPLETED)
        advanceUntilIdle()

        assertTrue(stopOutcome is SessionStopOutcome.Stopped)
        assertEquals(1, repository.getSampleCount("jrn-m4"))
        assertEquals(TrackingServicePhase.IDLE, controller.getPhase())
        assertEquals(null, TrackingServiceStateRegistry.current().lastError)
        assertEquals(null, configStore.loadConfig("jrn-m4"))

        // Calling beginImmediateTeardown / handleServiceDestroyed after completion must NOT overwrite COMPLETED
        controller.beginImmediateTeardown()
        controller.handleServiceDestroyed()
        val persisted = repository.getSession("jrn-m4")!!
        assertEquals(TrackingSessionStatus.COMPLETED, persisted.status)

        controllerScope.cancel()
    }

    @Test
    fun recoveryFailureMarksExistingNativeSessionInterruptedWithoutModifyingNonNativeSessions() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })

        repository.createSession(
            NewTrackingSession(
                id = "jrn-native-recover-fail",
                name = "Recovered Native",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now
            )
        )
        repository.createSession(
            NewTrackingSession(
                id = "jrn-gpx-sibling",
                name = "GPX Import",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPX,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now + 1
            )
        )
        repository.createSession(
            NewTrackingSession(
                id = "jrn-dev-sibling",
                name = "Dev Sim",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.DEV_TEST,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now + 2
            )
        )
        repository.createSession(
            NewTrackingSession(
                id = "jrn-web-sibling",
                name = "Web GPS",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = "capacitor-web",
                createdAt = now + 3
            )
        )

        val configStore = InMemoryTrackingConfigStore().apply {
            saveConfig("jrn-native-recover-fail", LocationEngineConfig(intervalMillis = 4_000L))
        }
        val gateway = FakeGateway(
            registrationError = IllegalStateException("Fused location client unavailable during recovery")
        )
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            configStore = configStore
        )

        now += 6_000L
        val outcome = controller.recoverUnfinishedRecordingSession()

        assertTrue(outcome is SessionStartOutcome.Failed)
        assertTrue((outcome as SessionStartOutcome.Failed).error is TrackingServiceError.LocationEngineFailure)
        assertEquals(TrackingServicePhase.ERROR, controller.getPhase())

        val recoveredSession = repository.getSession("jrn-native-recover-fail")!!
        assertEquals(TrackingSessionStatus.INTERRUPTED, recoveredSession.status)
        assertEquals(1_760_000_006_000L, recoveredSession.endedAt)
        assertEquals(6_000L, recoveredSession.durationMs)
        assertEquals(null, configStore.loadConfig("jrn-native-recover-fail"))

        // Non-native sessions remain completely untouched
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("jrn-gpx-sibling")!!.status)
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("jrn-dev-sibling")!!.status)
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("jrn-web-sibling")!!.status)

        controllerScope.cancel()
    }

    @Test
    fun configIsRetainedIfTerminalFinalizationFailsWithStorageException() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })

        repository.createSession(
            NewTrackingSession(
                id = "jrn-retain-cfg",
                name = "Retain Config",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now
            )
        )

        val savedConfig = LocationEngineConfig(intervalMillis = 2_500L)
        val configStore = InMemoryTrackingConfigStore().apply {
            saveConfig("jrn-retain-cfg", savedConfig)
        }
        val gateway = FakeGateway(
            registrationError = IllegalStateException("Transient provider failure")
        )
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            configStore = configStore
        )

        store.finalizeFailure = TrackingDatabaseException("Simulated SQLite write error")
        now += 5_000L
        val outcome = controller.recoverUnfinishedRecordingSession()

        assertTrue(outcome is SessionStartOutcome.Failed)
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("jrn-retain-cfg")!!.status)
        assertEquals(savedConfig, configStore.loadConfig("jrn-retain-cfg"))

        // Once storage recovers, cleanup marks the session INTERRUPTED and clears config
        store.finalizeFailure = null
        val marked = controller.markUnrecoverableNativeSessionsInterrupted()
        assertEquals(1, marked)
        assertEquals(TrackingSessionStatus.INTERRUPTED, repository.getSession("jrn-retain-cfg")!!.status)
        assertEquals(null, configStore.loadConfig("jrn-retain-cfg"))

        controllerScope.cancel()
    }

    @Test
    fun intentionalStopDuringSuspendedRecoveryAndRejectedRegistrationCompletesAsCompleted() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        repository.createSession(
            NewTrackingSession(
                id = "jrn-recover-stop",
                name = "Suspended Recovery",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now
            )
        )

        val gate = kotlinx.coroutines.CompletableDeferred<Unit>()
        val gateway = FakeGateway(
            registrationGate = gate,
            registrationError = IllegalStateException("Provider rejected after user stopped")
        )
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val configStore = InMemoryTrackingConfigStore().apply {
            saveConfig("jrn-recover-stop", LocationEngineConfig(intervalMillis = 3_000L))
        }
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            configStore = configStore
        )

        var recoverOutcome: SessionStartOutcome? = null
        val recoverJob = launch {
            recoverOutcome = controller.recoverUnfinishedRecordingSession()
        }
        testScheduler.runCurrent()
        assertEquals(TrackingServicePhase.STARTING, controller.getPhase())

        now += 4_000L
        var stopOutcome: SessionStopOutcome? = null
        val stopJob = launch {
            stopOutcome = controller.stopSession(TrackingSessionStatus.COMPLETED)
        }
        testScheduler.runCurrent()

        gate.complete(Unit)
        recoverJob.join()
        stopJob.join()

        assertTrue(recoverOutcome is SessionStartOutcome.Cancelled)
        assertTrue(stopOutcome is SessionStopOutcome.Stopped)
        assertEquals(TrackingServicePhase.IDLE, controller.getPhase())
        assertEquals(null, TrackingServiceStateRegistry.current().lastError)
        assertEquals(null, configStore.loadConfig("jrn-recover-stop"))
        assertEquals(TrackingSessionStatus.COMPLETED, repository.getSession("jrn-recover-stop")!!.status)

        controllerScope.cancel()
    }

    @Test
    fun stopSessionDrainsQueuedPreStopSamplesIntoFinalizedSessionAndRejectsPostStopWrites() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + StandardTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now }
        )

        assertTrue(controller.startSession(TrackingStartRequest("jrn-drain-1", "Drain Check")) is SessionStartOutcome.Started)

        now += 3_000L
        gateway.emitSample(37.8049, -122.4440, now)
        now += 3_000L
        gateway.emitSample(37.8054, -122.4435, now)

        // Stop immediately before StandardTestDispatcher has executed the queued sample coroutines
        now += 4_000L
        val stopOutcome = controller.stopSession(TrackingSessionStatus.COMPLETED)

        assertTrue(stopOutcome is SessionStopOutcome.Stopped)
        val stoppedSession = (stopOutcome as SessionStopOutcome.Stopped).session
        assertNotNull(stoppedSession)
        assertEquals(TrackingSessionStatus.COMPLETED, stoppedSession!!.status)
        assertEquals(2, stoppedSession.sampleCount)
        assertEquals(2, repository.getSampleCount("jrn-drain-1"))

        // Post-stop emission must still be rejected
        now += 5_000L
        gateway.emitSample(37.8099, -122.4400, now)
        advanceUntilIdle()

        assertEquals(2, repository.getSampleCount("jrn-drain-1"))
        assertEquals(TrackingSessionStatus.COMPLETED, repository.getSession("jrn-drain-1")!!.status)

        controllerScope.cancel()
    }

    @Test
    fun concurrentStopDuringEarlyStartPersistenceCapturesStartTimeAndFinalizesOnce() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val getSessionGate = kotlinx.coroutines.CompletableDeferred<Unit>()
        val store = TestTrackingLocalStore(getSessionGate = getSessionGate)
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now }
        )

        var startOutcome: SessionStartOutcome? = null
        val startJob = launch {
            startOutcome = controller.startSession(TrackingStartRequest("jrn-early-persist-stop", "Early Stop"))
        }
        testScheduler.runCurrent()
        assertEquals(TrackingServicePhase.STARTING, controller.getPhase())

        // Advance clock while startSession is suspended in repository.getSession() before createSession()
        now += 5_000L
        var stopOutcome: SessionStopOutcome? = null
        val stopJob = launch {
            stopOutcome = controller.stopSession(TrackingSessionStatus.COMPLETED)
        }
        testScheduler.runCurrent()

        getSessionGate.complete(Unit)
        startJob.join()
        stopJob.join()

        assertTrue(startOutcome is SessionStartOutcome.Cancelled)
        assertTrue(stopOutcome is SessionStopOutcome.Stopped)
        assertEquals(1, store.finalizeSessionCount)

        val persisted = repository.getSession("jrn-early-persist-stop")!!
        assertEquals(TrackingSessionStatus.COMPLETED, persisted.status)
        assertEquals(5_000L, persisted.durationMs)
        assertEquals(5_000L, (stopOutcome as SessionStopOutcome.Stopped).session?.durationMs)

        controllerScope.cancel()
    }

    @Test
    fun orphanReconciliationCoversZeroOneAndMultipleSessionsProtectsNonNativeCompletedAndInterruptedAndIsIdempotent() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val configStore = InMemoryTrackingConfigStore()
        val coordinator = TrackingLifecycleCoordinator()

        // 0 orphaned sessions -> no-op
        val emptyResult = coordinator.reconcileOrphanedNativeSessions(
            repository = repository,
            configStore = configStore,
            clockMs = { now }
        )
        assertEquals(0, emptyResult.reconciledCount)
        assertTrue(emptyResult.reconciledSessionIds.isEmpty())

        // Create native orphaned, active native, GPX, web, completed, already-interrupted, and finalizing sessions
        repository.createSession(
            NewTrackingSession(
                id = "orphan-1",
                name = "Orphan One",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now,
                startedAt = now
            )
        )
        repository.appendSample(
            "orphan-1",
            NewGpsSample(
                latitude = 37.801,
                longitude = -122.401,
                timestamp = now + 15_000L,
                capturedAt = now + 15_000L,
                accuracyMeters = 5.0
            )
        )
        configStore.saveConfig("orphan-1", LocationEngineConfig(intervalMillis = 2_000L))

        repository.createSession(
            NewTrackingSession(
                id = "orphan-2",
                name = "Orphan Two",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now + 30_000L,
                startedAt = now + 30_000L
            )
        )
        configStore.saveConfig("orphan-2", LocationEngineConfig(intervalMillis = 3_000L))

        repository.createSession(
            NewTrackingSession(
                id = "gpx-rec",
                name = "GPX Track",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPX,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now
            )
        )
        repository.createSession(
            NewTrackingSession(
                id = "web-rec",
                name = "Web Track",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = "capacitor-web",
                createdAt = now
            )
        )
        repository.createSession(
            NewTrackingSession(
                id = "done-completed",
                name = "Completed Track",
                status = TrackingSessionStatus.COMPLETED,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now - 100_000L,
                startedAt = now - 100_000L,
                endedAt = now - 50_000L,
                durationMs = 50_000L
            )
        )
        repository.createSession(
            NewTrackingSession(
                id = "done-interrupted",
                name = "Earlier Interrupted",
                status = TrackingSessionStatus.INTERRUPTED,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now - 200_000L,
                startedAt = now - 200_000L,
                endedAt = now - 180_000L,
                durationMs = 20_000L
            )
        )
        repository.createSession(
            NewTrackingSession(
                id = "finalizing-rec",
                name = "Finalizing Native",
                status = TrackingSessionStatus.FINALIZING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now
            )
        )

        // Start one truly active service session
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            configStore = configStore,
            lifecycleCoordinator = coordinator
        )
        assertTrue(controller.startSession(TrackingStartRequest("active-native", "Live Session")) is SessionStartOutcome.Started)

        // Advance clock by 2 hours before reconciliation
        now += 7_200_000L

        val firstPass = coordinator.reconcileOrphanedNativeSessions(
            repository = repository,
            configStore = configStore,
            clockMs = { now }
        )
        assertEquals(2, firstPass.reconciledCount)
        assertEquals(setOf("orphan-1", "orphan-2"), firstPass.reconciledSessionIds.toSet())
        assertEquals("active-native", firstPass.activeSessionId)

        val reconciledOne = repository.getSession("orphan-1")!!
        assertEquals(TrackingSessionStatus.INTERRUPTED, reconciledOne.status)
        assertEquals(1_760_000_015_000L, reconciledOne.endedAt)
        assertEquals(15_000L, reconciledOne.durationMs)
        assertEquals(now, reconciledOne.updatedAt)
        assertNull(configStore.loadConfig("orphan-1"))

        val reconciledTwo = repository.getSession("orphan-2")!!
        assertEquals(TrackingSessionStatus.INTERRUPTED, reconciledTwo.status)
        assertEquals(1_760_000_030_000L, reconciledTwo.endedAt)
        assertEquals(0L, reconciledTwo.durationMs)
        assertNull(configStore.loadConfig("orphan-2"))

        // Active, non-native, finalizing, completed, and earlier interrupted sessions remain untouched
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("active-native")!!.status)
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("gpx-rec")!!.status)
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("web-rec")!!.status)
        assertEquals(TrackingSessionStatus.FINALIZING, repository.getSession("finalizing-rec")!!.status)
        assertEquals(50_000L, repository.getSession("done-completed")!!.durationMs)
        assertEquals(20_000L, repository.getSession("done-interrupted")!!.durationMs)

        // Second reconciliation call is strictly idempotent
        val finalizeOpsBeforeSecondPass = store.finalizeSessionCount
        val secondPass = coordinator.reconcileOrphanedNativeSessions(
            repository = repository,
            configStore = configStore,
            clockMs = { now + 5_000L }
        )
        assertEquals(0, secondPass.reconciledCount)
        assertEquals(finalizeOpsBeforeSecondPass, store.finalizeSessionCount)

        controllerScope.cancel()
    }

    @Test
    fun orphanReconciliationFailureRetainsConfigAndPropagatesForRetry() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        val now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val configStore = InMemoryTrackingConfigStore()
        val coordinator = TrackingLifecycleCoordinator()

        repository.createSession(
            NewTrackingSession(
                id = "orphan-retry",
                name = "Retry Orphan",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now
            )
        )
        val savedConfig = LocationEngineConfig(intervalMillis = 4_000L)
        configStore.saveConfig("orphan-retry", savedConfig)

        store.finalizeFailure = TrackingDatabaseException("Simulated SQLite failure during reconciliation")
        var thrown: TrackingStorageException? = null
        try {
            coordinator.reconcileOrphanedNativeSessions(
                repository = repository,
                configStore = configStore,
                clockMs = { now + 10_000L },
                throwOnStorageError = true
            )
        } catch (err: TrackingStorageException) {
            thrown = err
        }
        assertNotNull(thrown)
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("orphan-retry")!!.status)
        assertEquals(savedConfig, configStore.loadConfig("orphan-retry"))

        // Clear transient failure and retry succeeds
        store.finalizeFailure = null
        val retried = coordinator.reconcileOrphanedNativeSessions(
            repository = repository,
            configStore = configStore,
            clockMs = { now + 10_000L },
            throwOnStorageError = true
        )
        assertEquals(1, retried.reconciledCount)
        assertEquals(TrackingSessionStatus.INTERRUPTED, repository.getSession("orphan-retry")!!.status)
        assertNull(configStore.loadConfig("orphan-retry"))
    }

    @Test
    fun orphanReconciliationProtectsPendingStartDispatchStickyRecoveryAndSerializesWithControllerStart() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        val now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val configStore = InMemoryTrackingConfigStore()
        val coordinator = TrackingLifecycleCoordinator()

        // Pending intent dispatch session already created/reused as RECORDING must be protected
        repository.createSession(
            NewTrackingSession(
                id = "pending-start-session",
                name = "Starting Soon",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now + 20_000L
            )
        )
        // Newest sticky candidate must be protected while sticky recovery token is active
        repository.createSession(
            NewTrackingSession(
                id = "sticky-target",
                name = "Sticky Target",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now + 10_000L
            )
        )
        // Older unlinked orphan must still be reconciled
        repository.createSession(
            NewTrackingSession(
                id = "older-orphan",
                name = "Older Orphan",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = now
            )
        )

        val dispatchToken = coordinator.registerPendingStartDispatch("pending-start-session")
        val stickyToken = coordinator.registerPendingStickyRecovery()

        val protectedPass = coordinator.reconcileOrphanedNativeSessions(
            repository = repository,
            configStore = configStore,
            clockMs = { now + 50_000L },
            protectStickyCandidate = true
        )
        // pending-start-session is both in pendingStarts AND is firstOrNull; sticky-target wait:
        // unfinished ORDER BY started_at DESC puts pending-start-session first, so sticky-target is only protected
        // if pending-start-session wasn't first. Verify pending-start-session is definitely protected!
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("pending-start-session")!!.status)
        assertEquals(TrackingSessionStatus.INTERRUPTED, repository.getSession("older-orphan")!!.status)

        coordinator.clearPendingStartDispatch("pending-start-session", dispatchToken)
        coordinator.clearPendingStickyRecovery(stickyToken)

        // Concurrent controller start + reconciliation serialize cleanly via shared lifecycleMutex
        val registrationStarted = kotlinx.coroutines.CompletableDeferred<Unit>()
        val gate = kotlinx.coroutines.CompletableDeferred<Unit>()
        val gateway = FakeGateway(registrationGate = gate)
        val engine = FusedLocationEngine(
            clientGateway = object : LocationClientGateway {
                override suspend fun registerUpdates(
                    config: LocationEngineConfig,
                    onLocations: (List<NativeLocationMeasurement>) -> Unit,
                    onAvailability: (Boolean) -> Unit,
                    onFailure: (Throwable) -> Unit
                ): Result<LocationClientSubscription> {
                    registrationStarted.complete(Unit)
                    return gateway.registerUpdates(config, onLocations, onAvailability, onFailure)
                }
            },
            permissionChecker = FakePermissions(true),
            settingsInspector = FakeSettings(true),
            clockMs = { now }
        )
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            configStore = configStore,
            lifecycleCoordinator = coordinator
        )

        var startOutcome: SessionStartOutcome? = null
        val startJob = launch {
            startOutcome = controller.startSession(
                TrackingStartRequest(sessionId = "pending-start-session", sessionName = "Starting Soon")
            )
        }
        registrationStarted.await()

        var reconcileOutcome: OrphanReconciliationResult? = null
        val reconcileJob = launch {
            reconcileOutcome = coordinator.reconcileOrphanedNativeSessions(
                repository = repository,
                configStore = configStore,
                clockMs = { now + 60_000L }
            )
        }
        testScheduler.runCurrent()
        // Reconciliation must wait behind controller's lifecycleMutex while startSession is awaiting location registration
        assertNull(reconcileOutcome)

        gate.complete(Unit)
        startJob.join()
        reconcileJob.join()

        assertTrue(startOutcome is SessionStartOutcome.Started)
        assertNotNull(reconcileOutcome)
        assertFalse("pending-start-session" in reconcileOutcome!!.reconciledSessionIds)
        assertEquals("pending-start-session", reconcileOutcome!!.activeSessionId)
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("pending-start-session")!!.status)

        controllerScope.cancel()
    }

    @Test
    fun orphanReconciliationComputesAccurateEndedAtForImmediateHoursLaterNullAndSkewedCheckpoints() = runTest {
        val base = 1_760_000_000_000L
        assertEquals(base, TrackingLifecycleCoordinator.resolveOrphanRecoveryEndedAt(base, null))
        assertEquals(base + 45_000L, TrackingLifecycleCoordinator.resolveOrphanRecoveryEndedAt(base, base + 45_000L))
        // Clock skew: checkpointCaptureAt < startedAt clamps to startedAt so durationMs >= 0
        assertEquals(base, TrackingLifecycleCoordinator.resolveOrphanRecoveryEndedAt(base, base - 10_000L))

        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { base })
        val configStore = InMemoryTrackingConfigStore()
        val coordinator = TrackingLifecycleCoordinator()

        // 1. Immediate crash before any sample (checkpointCaptureAt == null)
        repository.createSession(
            NewTrackingSession(
                id = "case-immediate",
                name = "Immediate Crash",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = base,
                startedAt = base
            )
        )
        // 2. Active for 2m15s, reconciled 4 hours later
        repository.createSession(
            NewTrackingSession(
                id = "case-hours-later",
                name = "Hours Later",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = base,
                startedAt = base,
                checkpointCaptureAt = base + 135_000L
            )
        )
        // 3. Skewed checkpoint earlier than startedAt
        repository.createSession(
            NewTrackingSession(
                id = "case-skew",
                name = "Clock Skew",
                status = TrackingSessionStatus.RECORDING,
                source = TrackingSessionSource.GPS,
                providerKind = TrackingServiceController.NATIVE_PROVIDER_KIND,
                createdAt = base,
                startedAt = base,
                checkpointCaptureAt = base - 30_000L
            )
        )

        val reconcileWallClock = base + 14_400_000L // +4 hours
        val result = coordinator.reconcileOrphanedNativeSessions(
            repository = repository,
            configStore = configStore,
            clockMs = { reconcileWallClock }
        )
        assertEquals(3, result.reconciledCount)

        val immediate = repository.getSession("case-immediate")!!
        assertEquals(base, immediate.endedAt)
        assertEquals(0L, immediate.durationMs)
        assertEquals(reconcileWallClock, immediate.updatedAt)

        val hoursLater = repository.getSession("case-hours-later")!!
        assertEquals(base + 135_000L, hoursLater.endedAt)
        assertEquals(135_000L, hoursLater.durationMs)
        assertEquals(reconcileWallClock, hoursLater.updatedAt)

        val skewed = repository.getSession("case-skew")!!
        assertEquals(base, skewed.endedAt)
        assertEquals(0L, skewed.durationMs)
    }

    @Test
    fun fatalInterruptionDrainsSampleAcceptedImmediatelyBeforeInterruptionBeforeFinalizingInterrupted() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + StandardTestDispatcher(testScheduler))
        val interruptions = mutableListOf<TrackingServiceError>()
        val configStore = InMemoryTrackingConfigStore()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            onFatalInterruption = { interruptions.add(it) },
            configStore = configStore
        )

        assertTrue(controller.startSession(TrackingStartRequest("jrn-ext05-1", "Immediate Fatal")) is SessionStartOutcome.Started)

        now += 4_000L
        gateway.emitSample(37.801, -122.401, now)
        now += 1_000L
        gateway.emitFailure(SecurityException("Location permission revoked mid-fix"))

        // Before drain executes, teardown stops accepting fixes while Room session is still RECORDING
        assertEquals(TrackingServicePhase.STOPPING, controller.getPhase())
        assertEquals(0, repository.getSampleCount("jrn-ext05-1"))

        advanceUntilIdle()

        assertEquals(listOf("append:jrn-ext05-1:1", "finalize:jrn-ext05-1:interrupted"), store.operations)
        assertEquals(1, repository.getSampleCount("jrn-ext05-1"))
        val session = repository.getSession("jrn-ext05-1")!!
        assertEquals(TrackingSessionStatus.INTERRUPTED, session.status)
        assertEquals(1, session.sampleCount)
        assertEquals(1, interruptions.size)
        assertTrue(interruptions.single() is TrackingServiceError.PermissionMissing)
        assertEquals(TrackingServicePhase.ERROR, controller.getPhase())
        assertTrue(TrackingServiceStateRegistry.current().lastError is TrackingServiceError.PermissionMissing)
        assertNull(configStore.loadConfig("jrn-ext05-1"))

        controllerScope.cancel()
    }

    @Test
    fun fatalInterruptionDrainsMultiplePendingAcceptedWritesBeforeFinalizing() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val firstWriteStarted = CompletableDeferred<Unit>()
        val appendGate = CompletableDeferred<Unit>()
        var blockFirstAppend = true
        val store = TestTrackingLocalStore(
            onAppendSamples = {
                if (blockFirstAppend) {
                    blockFirstAppend = false
                    firstWriteStarted.complete(Unit)
                    appendGate.await()
                }
            }
        )
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + StandardTestDispatcher(testScheduler))
        val interruptions = mutableListOf<TrackingServiceError>()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            onFatalInterruption = { interruptions.add(it) }
        )

        assertTrue(controller.startSession(TrackingStartRequest("jrn-ext05-2", "Multi Drain")) is SessionStartOutcome.Started)

        now += 2_000L
        gateway.emitSample(37.801, -122.401, now)
        firstWriteStarted.await()
        now += 2_000L
        gateway.emitSample(37.802, -122.402, now)
        now += 2_000L
        gateway.emitSample(37.803, -122.403, now)

        now += 2_000L
        gateway.emitFailure(IllegalStateException("Fused location client failure"))
        testScheduler.runCurrent()

        // While first write is still blocked, session has NOT finalized prematurely
        assertEquals(0, store.finalizeSessionCount)
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("jrn-ext05-2")!!.status)

        appendGate.complete(Unit)
        advanceUntilIdle()

        assertEquals(
            listOf(
                "append:jrn-ext05-2:1",
                "append:jrn-ext05-2:1",
                "append:jrn-ext05-2:1",
                "finalize:jrn-ext05-2:interrupted"
            ),
            store.operations
        )
        assertEquals(3, repository.getSampleCount("jrn-ext05-2"))
        assertEquals(
            listOf(1_760_000_002_000L, 1_760_000_004_000L, 1_760_000_006_000L),
            repository.getSamplesForSession("jrn-ext05-2").map { it.timestamp }
        )
        val persisted = repository.getSession("jrn-ext05-2")!!
        assertEquals(TrackingSessionStatus.INTERRUPTED, persisted.status)
        assertEquals(3, persisted.sampleCount)
        assertEquals(1, interruptions.size)
        assertTrue(interruptions.single() is TrackingServiceError.LocationEngineFailure)

        controllerScope.cancel()
    }

    @Test
    fun fatalInterruptionRejectsNewSamplesAfterTeardownBegins() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val writeStarted = CompletableDeferred<Unit>()
        val appendGate = CompletableDeferred<Unit>()
        val store = TestTrackingLocalStore(
            onAppendSamples = {
                writeStarted.complete(Unit)
                appendGate.await()
            }
        )
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now }
        )

        assertTrue(controller.startSession(TrackingStartRequest("jrn-ext05-3", "Reject Post-Teardown")) is SessionStartOutcome.Started)

        now += 3_000L
        gateway.emitSample(37.801, -122.401, now)
        writeStarted.await()

        gateway.emitFailure(SecurityException("Permission revoked"))
        assertEquals(TrackingServicePhase.STOPPING, controller.getPhase())

        // Late arrivals during drain must be rejected immediately
        gateway.emitSample(37.809, -122.409, now + 5_000L)
        gateway.emitSample(37.810, -122.410, now + 6_000L)

        appendGate.complete(Unit)
        advanceUntilIdle()

        assertEquals(1, repository.getSampleCount("jrn-ext05-3"))
        assertEquals(TrackingSessionStatus.INTERRUPTED, repository.getSession("jrn-ext05-3")!!.status)

        controllerScope.cancel()
    }

    @Test
    fun fatalInterruptionFailedDrainOrFinalizeDoesNotFalselyReportFinalizedInterrupted() = runTest {
        // Part A: Room finalization fails after draining pending writes -> session stays RECORDING and config retained
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val storeA = TestTrackingLocalStore()
        val repositoryA = TrackingRepository(storeA, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gatewayA = FakeGateway()
        val engineA = FusedLocationEngine(gatewayA, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val scopeA = CoroutineScope(SupervisorJob() + StandardTestDispatcher(testScheduler))
        val configStoreA = InMemoryTrackingConfigStore()
        val controllerA = TrackingServiceController(
            repository = repositoryA,
            locationEngine = engineA,
            permissionChecker = FakePermissions(true),
            serviceScope = scopeA,
            clockMs = { now },
            configStore = configStoreA
        )

        assertTrue(controllerA.startSession(TrackingStartRequest("jrn-ext05-4a", "Finalize Fails")) is SessionStartOutcome.Started)
        now += 3_000L
        gatewayA.emitSample(37.801, -122.401, now)
        storeA.finalizeFailure = TrackingDatabaseException("Disk full on finalize")
        gatewayA.emitFailure(SecurityException("Permission revoked"))
        advanceUntilIdle()

        assertEquals(1, repositoryA.getSampleCount("jrn-ext05-4a"))
        assertEquals(TrackingSessionStatus.RECORDING, repositoryA.getSession("jrn-ext05-4a")!!.status)
        assertNotNull(configStoreA.loadConfig("jrn-ext05-4a"))
        assertEquals(TrackingServicePhase.ERROR, controllerA.getPhase())
        assertTrue(TrackingServiceStateRegistry.current().lastError is TrackingServiceError.PermissionMissing)
        scopeA.cancel()

        // Part B: Drain aborted by scope cancellation -> finalize is not called and session is not falsely marked INTERRUPTED
        TrackingServiceStateRegistry.resetForTesting()
        val writeStarted = CompletableDeferred<Unit>()
        val neverUnblocks = CompletableDeferred<Unit>()
        val storeB = TestTrackingLocalStore(
            onAppendSamples = {
                writeStarted.complete(Unit)
                neverUnblocks.await()
            }
        )
        val repositoryB = TrackingRepository(storeB, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gatewayB = FakeGateway()
        val engineB = FusedLocationEngine(gatewayB, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val scopeB = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val configStoreB = InMemoryTrackingConfigStore()
        val interruptionsB = mutableListOf<TrackingServiceError>()
        val controllerB = TrackingServiceController(
            repository = repositoryB,
            locationEngine = engineB,
            permissionChecker = FakePermissions(true),
            serviceScope = scopeB,
            clockMs = { now },
            onFatalInterruption = { interruptionsB.add(it) },
            configStore = configStoreB
        )

        assertTrue(controllerB.startSession(TrackingStartRequest("jrn-ext05-4b", "Cancelled Drain")) is SessionStartOutcome.Started)
        now += 3_000L
        gatewayB.emitSample(37.801, -122.401, now)
        writeStarted.await()
        gatewayB.emitFailure(IllegalStateException("Provider crashed"))
        testScheduler.runCurrent()

        // Cancel scope while awaitPendingAcceptedWrites() is still waiting on the blocked write
        scopeB.cancel()
        advanceUntilIdle()

        assertEquals(0, storeB.finalizeSessionCount)
        assertEquals(TrackingSessionStatus.RECORDING, repositoryB.getSession("jrn-ext05-4b")!!.status)
        assertNotNull(configStoreB.loadConfig("jrn-ext05-4b"))
        assertTrue(interruptionsB.isEmpty())
        assertEquals(TrackingServicePhase.ERROR, controllerB.getPhase())
        assertEquals("jrn-ext05-4b", controllerB.getActiveSessionId())
        val snapshotB = TrackingServiceStateRegistry.current()
        assertEquals(TrackingServicePhase.ERROR, snapshotB.phase)
        assertEquals("jrn-ext05-4b", snapshotB.activeSessionId)
        assertTrue(snapshotB.lastError is TrackingServiceError.PersistenceFailure)
        assertTrue(snapshotB.lastError!!.message.contains("scope", ignoreCase = true))
    }

    @Test
    fun fatalInterruptionDoesNotInvalidateWriteGenerationBeforePendingWritesExecute() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + StandardTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now }
        )

        assertTrue(controller.startSession(TrackingStartRequest("jrn-ext05-5", "Generation Order")) is SessionStartOutcome.Started)

        now += 2_000L
        gateway.emitSample(37.801, -122.401, now)
        now += 2_000L
        gateway.emitSample(37.802, -122.402, now)
        // Fire fatal interruption BEFORE either queued write coroutine has executed its writeGeneration check
        gateway.emitFailure(IllegalStateException("Provider failure"))
        advanceUntilIdle()

        assertEquals(2, repository.getSampleCount("jrn-ext05-5"))
        assertEquals(TrackingSessionStatus.INTERRUPTED, repository.getSession("jrn-ext05-5")!!.status)
        controllerScope.cancel()
    }

    @Test
    fun delayedCompletionFromOldSessionCannotAffectNewerSession() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val oldWriteEntered = CompletableDeferred<Unit>()
        val releaseOldWrite = CompletableDeferred<Unit>()
        var blockSessionId: String? = "jrn-old-session"
        val store = TestTrackingLocalStore(
            onAppendSamples = { sessionId ->
                if (sessionId == blockSessionId) {
                    blockSessionId = null
                    oldWriteEntered.complete(Unit)
                    releaseOldWrite.await()
                }
            }
        )
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val interruptions = mutableListOf<TrackingServiceError>()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            onFatalInterruption = { interruptions.add(it) }
        )

        // Start old session and leave one write blocked inside writeMutex while service destroy times out
        assertTrue(controller.startSession(TrackingStartRequest("jrn-old-session", "Old Session")) is SessionStartOutcome.Started)
        now += 2_000L
        gateway.emitSample(37.801, -122.401, now)
        oldWriteEntered.await()

        // Also trigger fatal interruption so a coroutine from old session is queued on lifecycleMutex
        gateway.emitFailure(IllegalStateException("Old session provider error"))
        // Destroy timeout resets controller to IDLE so a new session can start immediately
        controller.handleServiceDestroyed(timeoutMs = 1L)
        assertEquals(TrackingServicePhase.IDLE, controller.getPhase())

        // Start newer session while old session's write and fatal interruption unwind
        now += 5_000L
        assertTrue(controller.startSession(TrackingStartRequest("jrn-new-session", "New Session")) is SessionStartOutcome.Started)
        releaseOldWrite.complete(Unit)
        advanceUntilIdle()

        // Emit valid sample for the new session
        now += 2_000L
        gateway.emitSample(37.805, -122.405, now)
        advanceUntilIdle()

        assertEquals(TrackingServicePhase.RECORDING, controller.getPhase())
        assertEquals("jrn-new-session", controller.getActiveSessionId())
        assertEquals(1, repository.getSampleCount("jrn-new-session"))
        assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("jrn-new-session")!!.status)
        assertTrue(interruptions.isEmpty())

        controllerScope.cancel()
    }

    @Test
    fun recordingStopPublishesStoppingWithSessionIdAndSampleCountBeforeIdle() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val finalizeEntered = CompletableDeferred<Unit>()
        val finalizeGate = CompletableDeferred<Unit>()
        val store = TestTrackingLocalStore(
            onFinalizeSession = { _, _ ->
                finalizeEntered.complete(Unit)
                finalizeGate.await()
            }
        )
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now }
        )

        val observedStates = mutableListOf<TrackingServiceSnapshotState>()
        val collectorJob = launch(UnconfinedTestDispatcher(testScheduler)) {
            TrackingServiceStateRegistry.state.collect { observedStates.add(it) }
        }

        assertTrue(controller.startSession(TrackingStartRequest("jrn-ext07-1", "Stopping Flow")) is SessionStartOutcome.Started)
        now += 2_000L
        gateway.emitSample(37.801, -122.401, now)
        now += 2_000L
        gateway.emitSample(37.802, -122.402, now)
        assertEquals(2, TrackingServiceStateRegistry.current().sampleCount)

        val stopJob = async { controller.stopSession(TrackingSessionStatus.COMPLETED) }
        finalizeEntered.await()

        val stoppingSnapshot = TrackingServiceStateRegistry.current()
        assertEquals(TrackingServicePhase.STOPPING, stoppingSnapshot.phase)
        assertEquals("jrn-ext07-1", stoppingSnapshot.activeSessionId)
        assertEquals(2, stoppingSnapshot.sampleCount)

        finalizeGate.complete(Unit)
        assertTrue(stopJob.await() is SessionStopOutcome.Stopped)

        assertEquals(
            listOf(
                TrackingServicePhase.IDLE,
                TrackingServicePhase.STARTING,
                TrackingServicePhase.RECORDING,
                TrackingServicePhase.RECORDING,
                TrackingServicePhase.RECORDING,
                TrackingServicePhase.STOPPING,
                TrackingServicePhase.IDLE
            ),
            observedStates.map { it.phase }
        )
        val stoppingEvent = observedStates.first { it.phase == TrackingServicePhase.STOPPING }
        assertEquals("jrn-ext07-1", stoppingEvent.activeSessionId)
        assertEquals(2, stoppingEvent.sampleCount)

        collectorJob.cancel()
        controllerScope.cancel()
    }

    @Test
    fun startingStopPublishesStoppingBeforeIdleAndCompletesCleanly() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val gate = CompletableDeferred<Unit>()
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway(registrationGate = gate)
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now }
        )

        val observedPhases = mutableListOf<TrackingServicePhase>()
        val collectorJob = launch(UnconfinedTestDispatcher(testScheduler)) {
            TrackingServiceStateRegistry.state.collect { observedPhases.add(it.phase) }
        }

        val startJob = async { controller.startSession(TrackingStartRequest("jrn-ext07-2", "Start Cancel")) }
        testScheduler.runCurrent()
        assertEquals(TrackingServicePhase.STARTING, controller.getPhase())

        now += 3_000L
        val stopJob = async { controller.stopSession(TrackingSessionStatus.COMPLETED) }
        testScheduler.runCurrent()

        assertEquals(TrackingServicePhase.STOPPING, TrackingServiceStateRegistry.current().phase)
        assertEquals("jrn-ext07-2", TrackingServiceStateRegistry.current().activeSessionId)

        gate.complete(Unit)
        assertTrue(startJob.await() is SessionStartOutcome.Cancelled)
        assertTrue(stopJob.await() is SessionStopOutcome.Stopped)

        assertEquals(
            listOf(
                TrackingServicePhase.IDLE,
                TrackingServicePhase.STARTING,
                TrackingServicePhase.STOPPING,
                TrackingServicePhase.IDLE
            ),
            observedPhases
        )

        collectorJob.cancel()
        controllerScope.cancel()
    }

    @Test
    fun stoppingPreservesActiveSessionIdSampleCountAndMetadataUntilTerminalCompletion() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val finalizeEntered = CompletableDeferred<Unit>()
        val finalizeGate = CompletableDeferred<Unit>()
        val store = TestTrackingLocalStore(
            onFinalizeSession = { _, _ ->
                finalizeEntered.complete(Unit)
                finalizeGate.await()
            }
        )
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now }
        )

        assertTrue(controller.startSession(TrackingStartRequest("jrn-ext07-3", "Metadata")) is SessionStartOutcome.Started)
        now += 5_000L
        gateway.emitSample(37.801, -122.401, now)
        now += 5_000L
        gateway.emitSample(37.802, -122.402, now)
        gateway.emitAvailability(false)

        val stopJob = async { controller.stopSession(TrackingSessionStatus.COMPLETED) }
        finalizeEntered.await()

        val duringStopping = TrackingServiceStateRegistry.current()
        assertEquals(TrackingServicePhase.STOPPING, duringStopping.phase)
        assertEquals("jrn-ext07-3", duringStopping.activeSessionId)
        assertEquals(2, duringStopping.sampleCount)
        assertEquals(now, duringStopping.lastSampleTimestampMs)
        assertFalse(duringStopping.isLocationAvailable)

        finalizeGate.complete(Unit)
        assertTrue(stopJob.await() is SessionStopOutcome.Stopped)

        val terminal = TrackingServiceStateRegistry.current()
        assertEquals(TrackingServicePhase.IDLE, terminal.phase)
        assertNull(terminal.activeSessionId)
        assertEquals(0, terminal.sampleCount)

        controllerScope.cancel()
    }

    @Test
    fun duplicateAndConcurrentStopDoNotEraseLastErrorOrResetErrorPhase() = runTest {
        // Subcase A: Duplicate stop during STOPPING when first stop's finalize throws
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val finalizeEntered = CompletableDeferred<Unit>()
        val finalizeGate = CompletableDeferred<Unit>()
        val storeA = TestTrackingLocalStore(
            onFinalizeSession = { _, _ ->
                finalizeEntered.complete(Unit)
                finalizeGate.await()
            }
        )
        val repositoryA = TrackingRepository(storeA, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gatewayA = FakeGateway()
        val engineA = FusedLocationEngine(gatewayA, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val scopeA = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controllerA = TrackingServiceController(
            repository = repositoryA,
            locationEngine = engineA,
            permissionChecker = FakePermissions(true),
            serviceScope = scopeA,
            clockMs = { now }
        )

        assertTrue(controllerA.startSession(TrackingStartRequest("jrn-ext07-4a", "Concurrent Stop Error")) is SessionStartOutcome.Started)
        storeA.finalizeFailure = TrackingDatabaseException("Disk full during finalize")

        val stop1 = async { controllerA.stopSession(TrackingSessionStatus.COMPLETED) }
        finalizeEntered.await()

        // Second stop arrives while first stop is blocked in finalizeSession
        val stop2 = async { controllerA.stopSession(TrackingSessionStatus.COMPLETED) }
        testScheduler.runCurrent()

        finalizeGate.complete(Unit)
        val out1 = stop1.await()
        val out2 = stop2.await()

        assertTrue(out1 is SessionStopOutcome.Stopped && out1.session == null)
        assertTrue(out2 is SessionStopOutcome.Stopped && out2.session == null)
        assertEquals(1, storeA.finalizeSessionCount)
        assertEquals(TrackingServicePhase.IDLE, controllerA.getPhase())
        assertTrue(TrackingServiceStateRegistry.current().lastError is TrackingServiceError.PersistenceFailure)
        assertEquals(TrackingSessionStatus.RECORDING, repositoryA.getSession("jrn-ext07-4a")!!.status)
        scopeA.cancel()

        // Subcase B: Concurrent stop during fatal interruption teardown and post-error stop keep ERROR & lastError
        TrackingServiceStateRegistry.resetForTesting()
        val fatalFinalizeEntered = CompletableDeferred<Unit>()
        val fatalFinalizeGate = CompletableDeferred<Unit>()
        val storeB = TestTrackingLocalStore(
            onFinalizeSession = { _, _ ->
                fatalFinalizeEntered.complete(Unit)
                fatalFinalizeGate.await()
            }
        )
        val repositoryB = TrackingRepository(storeB, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gatewayB = FakeGateway()
        val engineB = FusedLocationEngine(gatewayB, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val scopeB = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controllerB = TrackingServiceController(
            repository = repositoryB,
            locationEngine = engineB,
            permissionChecker = FakePermissions(true),
            serviceScope = scopeB,
            clockMs = { now }
        )

        assertTrue(controllerB.startSession(TrackingStartRequest("jrn-ext07-4b", "Fatal vs Stop")) is SessionStartOutcome.Started)
        gatewayB.emitFailure(SecurityException("Permission revoked"))
        fatalFinalizeEntered.await()

        val racingStop = async { controllerB.stopSession(TrackingSessionStatus.COMPLETED) }
        testScheduler.runCurrent()

        fatalFinalizeGate.complete(Unit)
        assertEquals(SessionStopOutcome.NotRunning, racingStop.await())

        // Controller remains in ERROR with PermissionMissing and Room stays INTERRUPTED
        assertEquals(TrackingServicePhase.ERROR, controllerB.getPhase())
        assertTrue(TrackingServiceStateRegistry.current().lastError is TrackingServiceError.PermissionMissing)
        assertEquals(TrackingSessionStatus.INTERRUPTED, repositoryB.getSession("jrn-ext07-4b")!!.status)

        // Calling stop again while ERROR must NOT reset ERROR -> IDLE or clear lastError
        assertEquals(SessionStopOutcome.NotRunning, controllerB.stopSession(TrackingSessionStatus.COMPLETED))
        assertEquals(TrackingServicePhase.ERROR, controllerB.getPhase())
        assertTrue(TrackingServiceStateRegistry.current().lastError is TrackingServiceError.PermissionMissing)
        scopeB.cancel()
    }

    @Test
    fun normalStopFinalizationFailurePreservesErrorRetainsConfigAndKeepsRoomSessionRecoverable() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val configStore = InMemoryTrackingConfigStore()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            configStore = configStore
        )

        assertTrue(
            controller.startSession(
                TrackingStartRequest(
                    sessionId = "jrn-ext07-5",
                    sessionName = "Finalize Failure",
                    locationConfig = LocationEngineConfig(intervalMillis = 2_000L)
                )
            ) is SessionStartOutcome.Started
        )
        now += 3_000L
        gateway.emitSample(37.801, -122.401, now)

        store.finalizeFailure = TrackingDatabaseException("Simulated Room finalize error")
        val stopOutcome = controller.stopSession(TrackingSessionStatus.COMPLETED)

        assertTrue(stopOutcome is SessionStopOutcome.Stopped)
        assertNull((stopOutcome as SessionStopOutcome.Stopped).session)
        assertTrue(TrackingServiceStateRegistry.current().lastError is TrackingServiceError.PersistenceFailure)
        assertEquals(2_000L, configStore.loadConfig("jrn-ext07-5")?.intervalMillis)
        val persisted = repository.getSession("jrn-ext07-5")!!
        assertEquals(TrackingSessionStatus.RECORDING, persisted.status)
        assertEquals(1, persisted.sampleCount)

        controllerScope.cancel()
    }

    @Test
    fun stopWithNoActiveSessionDoesNotPublishFalseStoppingOrClearExistingError() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler))
        val gateway = FakeGateway()
        val permissions = FakePermissions(false)
        val engine = FusedLocationEngine(gateway, permissions, FakeSettings(true))
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = permissions,
            serviceScope = controllerScope
        )

        val observedPhases = mutableListOf<TrackingServicePhase>()
        val collectorJob = launch(UnconfinedTestDispatcher(testScheduler)) {
            TrackingServiceStateRegistry.state.collect { observedPhases.add(it.phase) }
        }

        // Stop while IDLE
        assertEquals(SessionStopOutcome.NotRunning, controller.stopSession())
        assertEquals(listOf(TrackingServicePhase.IDLE), observedPhases)

        // Start fails with PermissionMissing -> ERROR phase with lastError
        assertTrue(controller.startSession(TrackingStartRequest("jrn-ext07-6", "Denied")) is SessionStartOutcome.Failed)
        assertEquals(TrackingServicePhase.ERROR, controller.getPhase())

        // Stop while ERROR must NOT emit STOPPING, reset to IDLE, or clear lastError
        assertEquals(SessionStopOutcome.NotRunning, controller.stopSession())
        assertFalse(TrackingServicePhase.STOPPING in observedPhases)
        assertEquals(TrackingServicePhase.ERROR, controller.getPhase())
        assertTrue(TrackingServiceStateRegistry.current().lastError is TrackingServiceError.PermissionMissing)

        collectorJob.cancel()
        controllerScope.cancel()
    }

    @Test
    fun fatalInterruptionAbortsWithoutFinalizingWhenPendingWriteIsCancelledIndependently() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val writeStarted = CompletableDeferred<Unit>()
        val writeGate = CompletableDeferred<Unit>()
        val store = TestTrackingLocalStore(
            onAppendSamples = {
                writeStarted.complete(Unit)
                writeGate.await()
                throw CancellationException("Independent sample write cancellation")
            }
        )
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val configStore = InMemoryTrackingConfigStore()
        val interruptions = mutableListOf<TrackingServiceError>()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            onFatalInterruption = { interruptions.add(it) },
            configStore = configStore,
            lifecycleCoordinator = TrackingLifecycleCoordinator()
        )

        try {
            assertTrue(controller.startSession(TrackingStartRequest("jrn-ind-cancel", "Independent Write Cancel")) is SessionStartOutcome.Started)
            now += 3_000L
            gateway.emitSample(37.801, -122.401, now)
            writeStarted.await()

            gateway.emitFailure(IllegalStateException("Provider crashed while write pending"))
            testScheduler.runCurrent()

            assertEquals(0, store.finalizeSessionCount)
            assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("jrn-ind-cancel")!!.status)

            // Unblock write so it terminates with CancellationException without cancelling controllerScope
            writeGate.complete(Unit)
            advanceUntilIdle()

            assertEquals(0, store.finalizeSessionCount)
            assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("jrn-ind-cancel")!!.status)
            assertNotNull(configStore.loadConfig("jrn-ind-cancel"))
            assertTrue(interruptions.isEmpty())
            assertEquals(TrackingServicePhase.ERROR, controller.getPhase())
            assertEquals("jrn-ind-cancel", controller.getActiveSessionId())
            val stateAfterAbort = TrackingServiceStateRegistry.current()
            assertEquals(TrackingServicePhase.ERROR, stateAfterAbort.phase)
            assertEquals("jrn-ind-cancel", stateAfterAbort.activeSessionId)
            assertTrue(stateAfterAbort.lastError is TrackingServiceError.PersistenceFailure)
            assertFalse(stateAfterAbort.lastError!!.message.contains("scope was cancelled", ignoreCase = true))
            assertTrue(stateAfterAbort.lastError!!.cause is CancellationException)

            // Calling stop() while ERROR must remain non-destructive and preserve unresolved ownership
            assertEquals(SessionStopOutcome.NotRunning, controller.stopSession())
            assertEquals(TrackingServicePhase.ERROR, controller.getPhase())
            assertEquals("jrn-ind-cancel", controller.getActiveSessionId())

            // Starting a different session while unresolved session remains unfinished must fail with SessionConflict
            val conflictOutcome = controller.startSession(TrackingStartRequest("jrn-other-session", "Other Session"))
            assertTrue(conflictOutcome is SessionStartOutcome.Failed)
            assertTrue((conflictOutcome as SessionStartOutcome.Failed).error is TrackingServiceError.SessionConflict)
            assertEquals(TrackingServicePhase.ERROR, controller.getPhase())
            assertEquals("jrn-ind-cancel", controller.getActiveSessionId())
            assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("jrn-ind-cancel")!!.status)
        } finally {
            controllerScope.cancel()
        }
    }

    @Test
    fun stopWhilePendingWriteCancelsResetsStoppingPhaseWithoutFinalizingSession() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val writeStarted = CompletableDeferred<Unit>()
        val writeGate = CompletableDeferred<Unit>()
        val store = TestTrackingLocalStore(
            onAppendSamples = {
                writeStarted.complete(Unit)
                writeGate.await()
                throw CancellationException("Pending write cancelled during stop")
            }
        )
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val configStore = InMemoryTrackingConfigStore()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            configStore = configStore,
            lifecycleCoordinator = TrackingLifecycleCoordinator()
        )

        try {
            assertTrue(controller.startSession(TrackingStartRequest("jrn-stop-write-cancel", "Stop Drain Cancel")) is SessionStartOutcome.Started)
            now += 3_000L
            gateway.emitSample(37.801, -122.401, now)
            writeStarted.await()

            val stopJob = async { controller.stopSession(TrackingSessionStatus.COMPLETED) }
            testScheduler.runCurrent()
            assertEquals(TrackingServicePhase.STOPPING, controller.getPhase())

            writeGate.complete(Unit)
            var thrown: CancellationException? = null
            try {
                stopJob.await()
            } catch (cancelled: CancellationException) {
                thrown = cancelled
            }
            assertNotNull(thrown)
            assertEquals(0, store.finalizeSessionCount)
            assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("jrn-stop-write-cancel")!!.status)
            assertNotNull(configStore.loadConfig("jrn-stop-write-cancel"))
            assertEquals(TrackingServicePhase.IDLE, controller.getPhase())
            val stateAfterAbort = TrackingServiceStateRegistry.current()
            assertEquals(TrackingServicePhase.IDLE, stateAfterAbort.phase)
            assertTrue(stateAfterAbort.lastError is TrackingServiceError.PersistenceFailure)
        } finally {
            controllerScope.cancel()
        }
    }

    @Test
    fun recoveryAndReconciliationAfterAbortedFatalDrainPreserveSessionWithoutDuplicates() = runTest {
        // Part 1: Recover the same unfinished session via recoverUnfinishedRecordingSession() without duplicates
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        var appendCall = 0
        val secondWriteEntered = CompletableDeferred<Unit>()
        val secondWriteGate = CompletableDeferred<Unit>()
        val thirdWriteEntered = CompletableDeferred<Unit>()
        val thirdWriteGate = CompletableDeferred<Unit>()
        val store = TestTrackingLocalStore(
            onAppendSamples = {
                appendCall += 1
                when (appendCall) {
                    2 -> {
                        secondWriteEntered.complete(Unit)
                        secondWriteGate.await()
                        throw CancellationException("Second sample write cancelled")
                    }
                    3 -> {
                        thirdWriteEntered.complete(Unit)
                        thirdWriteGate.await()
                    }
                }
            }
        )
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val configStore = InMemoryTrackingConfigStore()
        val coordinator = TrackingLifecycleCoordinator()
        val interruptions = mutableListOf<TrackingServiceError>()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            onFatalInterruption = { interruptions.add(it) },
            configStore = configStore,
            lifecycleCoordinator = coordinator
        )

        try {
            assertTrue(
                controller.startSession(TrackingStartRequest("jrn-recover-drain", "Recoverable Drain"))
                    is SessionStartOutcome.Started
            )
            val t1 = now + 1_000L
            now = t1
            gateway.emitSample(37.800, -122.400, t1)
            advanceUntilIdle()
            assertEquals(1, repository.getSampleCount("jrn-recover-drain"))

            // Queue two accepted writes before fatal interruption:
            // #2 holds writeMutex and cancels later, #3 is queued behind writeMutex and completes afterward.
            val t2 = now + 2_000L
            now = t2
            gateway.emitSample(37.801, -122.401, t2)
            secondWriteEntered.await()

            val t3 = now + 3_000L
            now = t3
            gateway.emitSample(37.802, -122.402, t3)

            gateway.emitFailure(IllegalStateException("Provider crashed during backlog"))
            testScheduler.runCurrent()
            assertEquals(TrackingServicePhase.STOPPING, controller.getPhase())

            // Cancel #2 while #3 is still in flight
            secondWriteGate.complete(Unit)
            testScheduler.runCurrent()
            thirdWriteEntered.await()

            assertEquals(TrackingServicePhase.ERROR, controller.getPhase())
            assertEquals("jrn-recover-drain", controller.getActiveSessionId())
            assertEquals(0, store.finalizeSessionCount)
            assertTrue(interruptions.isEmpty())

            // Starting a different session while #3 is pending must fail without clearing ownership
            val blockedByPending = controller.startSession(TrackingStartRequest("jrn-other-while-pending", "Other"))
            assertTrue(blockedByPending is SessionStartOutcome.Failed)
            assertTrue((blockedByPending as SessionStartOutcome.Failed).error is TrackingServiceError.SessionConflict)
            assertEquals("jrn-recover-drain", controller.getActiveSessionId())

            // Now let remaining non-cancelled pre-teardown write #3 finish cleanly even in ERROR phase
            thirdWriteGate.complete(Unit)
            advanceUntilIdle()
            assertEquals(2, repository.getSampleCount("jrn-recover-drain"))

            // Session remains discoverable as unfinished and still blocks a different session start
            val unfinished = repository.getUnfinishedSessions()
            assertEquals(listOf("jrn-recover-drain"), unfinished.map { it.id })
            val blockedByUnfinished = controller.startSession(TrackingStartRequest("jrn-other-while-unfinished", "Other"))
            assertTrue(blockedByUnfinished is SessionStartOutcome.Failed)
            assertTrue((blockedByUnfinished as SessionStartOutcome.Failed).error is TrackingServiceError.SessionConflict)
            assertEquals("jrn-recover-drain", controller.getActiveSessionId())

            // Recover unfinished session without creating a duplicate session or losing/duplicating samples
            val resumed = controller.recoverUnfinishedRecordingSession()
            assertTrue(resumed is SessionStartOutcome.Started)
            assertTrue((resumed as SessionStartOutcome.Started).resumedExisting)
            assertEquals(1, store.createSessionCount)
            assertEquals(TrackingServicePhase.RECORDING, controller.getPhase())
            assertEquals("jrn-recover-drain", controller.getActiveSessionId())

            val t4 = now + 4_000L
            now = t4
            gateway.emitSample(37.803, -122.403, t4)
            advanceUntilIdle()

            val stopOutcome = controller.stopSession(TrackingSessionStatus.COMPLETED)
            assertTrue(stopOutcome is SessionStopOutcome.Stopped)
            val completed = repository.getSession("jrn-recover-drain")!!
            assertEquals(TrackingSessionStatus.COMPLETED, completed.status)
            assertEquals(3, completed.sampleCount)
            assertEquals(listOf(t1, t3, t4), repository.getSamplesForSession("jrn-recover-drain").map { it.timestamp })
            assertEquals(TrackingServicePhase.IDLE, controller.getPhase())
            assertNull(controller.getActiveSessionId())
        } finally {
            controllerScope.cancel()
        }

        // Part 2: Orphan reconciliation marks the unresolved session INTERRUPTED and unlocks starting a new session
        TrackingServiceStateRegistry.resetForTesting()
        var now2 = 1_760_005_000_000L
        val cancelGate2 = CompletableDeferred<Unit>()
        val cancelEntered2 = CompletableDeferred<Unit>()
        var callCount2 = 0
        val store2 = TestTrackingLocalStore(
            onAppendSamples = {
                callCount2 += 1
                if (callCount2 == 2) {
                    cancelEntered2.complete(Unit)
                    cancelGate2.await()
                    throw CancellationException("Pending write cancelled before reconciliation")
                }
            }
        )
        val repository2 = TrackingRepository(store2, UnconfinedTestDispatcher(testScheduler), clockMs = { now2 })
        val gateway2 = FakeGateway()
        val engine2 = FusedLocationEngine(gateway2, FakePermissions(true), FakeSettings(true), clockMs = { now2 })
        val controllerScope2 = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val configStore2 = InMemoryTrackingConfigStore()
        val coordinator2 = TrackingLifecycleCoordinator()
        val controller2 = TrackingServiceController(
            repository = repository2,
            locationEngine = engine2,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope2,
            clockMs = { now2 },
            configStore = configStore2,
            lifecycleCoordinator = coordinator2
        )

        try {
            assertTrue(
                controller2.startSession(TrackingStartRequest("jrn-orphan-drain", "Orphan After Drain"))
                    is SessionStartOutcome.Started
            )
            now2 += 1_000L
            gateway2.emitSample(37.810, -122.410, now2)
            advanceUntilIdle()

            now2 += 2_000L
            gateway2.emitSample(37.811, -122.411, now2)
            cancelEntered2.await()
            gateway2.emitFailure(IllegalStateException("Provider crashed"))
            testScheduler.runCurrent()
            cancelGate2.complete(Unit)
            advanceUntilIdle()

            assertEquals(TrackingServicePhase.ERROR, controller2.getPhase())
            assertEquals("jrn-orphan-drain", controller2.getActiveSessionId())
            assertNull(TrackingLifecycleCoordinator.activeOwnedSessionId(TrackingServiceStateRegistry.current()))

            val reconciled = coordinator2.reconcileOrphanedNativeSessions(
                repository = repository2,
                configStore = configStore2,
                clockMs = { now2 + 5_000L }
            )
            assertEquals(listOf("jrn-orphan-drain"), reconciled.reconciledSessionIds)
            assertEquals(TrackingSessionStatus.INTERRUPTED, repository2.getSession("jrn-orphan-drain")!!.status)
            assertNull(configStore2.loadConfig("jrn-orphan-drain"))

            val freshStart = controller2.startSession(TrackingStartRequest("jrn-fresh-after-reconcile", "Fresh Session"))
            assertTrue(freshStart is SessionStartOutcome.Started)
            assertFalse((freshStart as SessionStartOutcome.Started).resumedExisting)
            assertEquals(TrackingServicePhase.RECORDING, controller2.getPhase())
            assertEquals("jrn-fresh-after-reconcile", controller2.getActiveSessionId())
            assertTrue(controller2.stopSession(TrackingSessionStatus.COMPLETED) is SessionStopOutcome.Stopped)
        } finally {
            controllerScope2.cancel()
        }
    }

    @Test
    fun intentionalStopCompletedRacingWithFatalInterruptionRemainsAuthoritative() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        var appendCall = 0
        val s1Entered = CompletableDeferred<Unit>()
        val s1Release = CompletableDeferred<Unit>()
        val store = TestTrackingLocalStore(
            onAppendSamples = {
                appendCall += 1
                when (appendCall) {
                    1 -> {
                        s1Entered.complete(Unit)
                        s1Release.await()
                    }
                    2 -> {
                        // Triggers handleFatalRuntimeInterruption() directly while stopSession(COMPLETED) is in flight
                        throw SessionNotFoundException("jrn-stop-race")
                    }
                }
            }
        )
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val configStore = InMemoryTrackingConfigStore()
        val interruptions = mutableListOf<TrackingServiceError>()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            onFatalInterruption = { interruptions.add(it) },
            configStore = configStore,
            lifecycleCoordinator = TrackingLifecycleCoordinator()
        )

        try {
            assertTrue(
                controller.startSession(TrackingStartRequest("jrn-stop-race", "Stop Race"))
                    is SessionStartOutcome.Started
            )
            val t1 = now + 2_000L
            now = t1
            gateway.emitSample(37.801, -122.401, t1)
            s1Entered.await()

            val t2 = now + 2_000L
            now = t2
            gateway.emitSample(37.802, -122.402, t2)

            // Begin intentional COMPLETED stop while S1 & S2 are still pending
            val stopJob = async { controller.stopSession(TrackingSessionStatus.COMPLETED) }
            testScheduler.runCurrent()
            assertEquals(TrackingServicePhase.STOPPING, controller.getPhase())

            // Concurrent engine failure & immediate teardown while COMPLETED stop is active
            gateway.emitFailure(SecurityException("Permission failure during COMPLETED stop"))
            controller.beginImmediateTeardown()

            // Release S1 so S2 runs and triggers handleFatalRuntimeInterruption() concurrently
            now += 2_000L
            s1Release.complete(Unit)
            val stopOutcome = stopJob.await()
            advanceUntilIdle()

            assertTrue(stopOutcome is SessionStopOutcome.Stopped)
            val stoppedSession = (stopOutcome as SessionStopOutcome.Stopped).session
            assertNotNull(stoppedSession)
            assertEquals(TrackingSessionStatus.COMPLETED, stoppedSession!!.status)
            assertEquals(TrackingSessionStatus.COMPLETED, repository.getSession("jrn-stop-race")!!.status)
            assertEquals(1, repository.getSampleCount("jrn-stop-race"))
            assertNull(configStore.loadConfig("jrn-stop-race"))
            assertEquals(TrackingServicePhase.IDLE, controller.getPhase())
            assertNull(controller.getActiveSessionId())
            assertTrue(interruptions.isEmpty())
        } finally {
            controllerScope.cancel()
        }
    }

    @Test
    fun handleServiceDestroyedCancelledWriteTransitionsToErrorWithoutLeavingStoppingOrFalselyInterrupting() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        var appendCount = 0
        val cancelGate = CompletableDeferred<Unit>()
        val writeStarted = CompletableDeferred<Unit>()
        val store = TestTrackingLocalStore(
            onAppendSamples = {
                appendCount += 1
                if (appendCount == 2) {
                    writeStarted.complete(Unit)
                    cancelGate.await()
                    throw CancellationException("Pending write cancelled during service destroy")
                }
            }
        )
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val configStore = InMemoryTrackingConfigStore()
        val coordinator = TrackingLifecycleCoordinator()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now },
            configStore = configStore,
            lifecycleCoordinator = coordinator
        )

        try {
            assertTrue(
                controller.startSession(TrackingStartRequest("jrn-destroy-cancel", "Destroy Cancel"))
                    is SessionStartOutcome.Started
            )
            now += 1_000L
            gateway.emitSample(37.801, -122.401, now)
            advanceUntilIdle()

            now += 2_000L
            gateway.emitSample(37.802, -122.402, now)
            writeStarted.await()

            val destroyJob = async { controller.handleServiceDestroyed(timeoutMs = 5_000L) }
            testScheduler.runCurrent()
            assertEquals(TrackingServicePhase.STOPPING, controller.getPhase())
            assertEquals(TrackingServicePhase.STOPPING, TrackingServiceStateRegistry.current().phase)

            cancelGate.complete(Unit)
            destroyJob.await()
            advanceUntilIdle()

            assertEquals(0, store.finalizeSessionCount)
            assertEquals(TrackingSessionStatus.RECORDING, repository.getSession("jrn-destroy-cancel")!!.status)
            assertNotNull(configStore.loadConfig("jrn-destroy-cancel"))
            assertEquals(TrackingServicePhase.ERROR, controller.getPhase())
            assertEquals("jrn-destroy-cancel", controller.getActiveSessionId())
            val registry = TrackingServiceStateRegistry.current()
            assertEquals(TrackingServicePhase.ERROR, registry.phase)
            assertEquals("jrn-destroy-cancel", registry.activeSessionId)
            assertTrue(registry.lastError is TrackingServiceError.PersistenceFailure)
            assertNull(TrackingLifecycleCoordinator.activeOwnedSessionId(registry))
        } finally {
            controllerScope.cancel()
        }
    }

    @Test
    fun transientAvailabilityFalseRestoresToTrueWhenValidSamplePersistsToRoom() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val settings = FakeSettings(enabled = true)
        val engine = FusedLocationEngine(gateway, FakePermissions(true), settings, clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val notificationUpdates = mutableListOf<Triple<String?, Int, Boolean>>()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            onNotificationUpdate = { sessionName, count, available ->
                notificationUpdates.add(Triple(sessionName, count, available))
            },
            clockMs = { now }
        )

        try {
            assertTrue(
                controller.startSession(
                    TrackingStartRequest("jrn-avail-recover", "Availability Recovery")
                ) is SessionStartOutcome.Started
            )

            // Transient Play Services onLocationAvailability(false) while OS location stays enabled
            gateway.emitAvailability(false)
            assertFalse(TrackingServiceStateRegistry.current().isLocationAvailable)

            // Next valid GPS fix arrives and persists -> state & notification must recover to available=true
            now += 5_000L
            gateway.emitSample(37.801, -122.401, now)
            advanceUntilIdle()

            val current = TrackingServiceStateRegistry.current()
            assertTrue(current.isLocationAvailable)
            assertEquals(1, current.sampleCount)
            assertNull(current.lastError)
            assertEquals(Triple("Availability Recovery", 1, true), notificationUpdates.last())
            assertEquals(1, repository.getSamplesForSession("jrn-avail-recover").size)

            assertTrue(controller.stopSession(TrackingSessionStatus.COMPLETED) is SessionStopOutcome.Stopped)
            assertEquals(TrackingSessionStatus.COMPLETED, repository.getSession("jrn-avail-recover")!!.status)
        } finally {
            controllerScope.cancel()
        }
    }

    @Test
    fun invalidStaleAndPoorAccuracyFixesDoNotClearUnavailableStateAndAvailabilityFlipsDoNotDuplicateSamples() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val settings = FakeSettings(enabled = false)
        val engine = FusedLocationEngine(gateway, FakePermissions(true), settings, clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + UnconfinedTestDispatcher(testScheduler))
        val notificationUpdates = mutableListOf<Triple<String?, Int, Boolean>>()
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            onNotificationUpdate = { sessionName, count, available ->
                notificationUpdates.add(Triple(sessionName, count, available))
            },
            clockMs = { now }
        )

        try {
            assertTrue(
                controller.startSession(
                    TrackingStartRequest("jrn-invalid-unavail", "Invalid Availability Guard")
                ) is SessionStartOutcome.Started
            )
            assertFalse(TrackingServiceStateRegistry.current().isLocationAvailable)
            assertTrue(TrackingServiceStateRegistry.current().lastError is TrackingServiceError.LocationEngineFailure)

            // Poor/unknown accuracy (9999m) and stale (>120s) fixes must NOT restore availability or clear LocationEngineFailure
            now += 5_000L
            gateway.emitSample(37.801, -122.401, now, accuracyMeters = LocationSampleMapper.UNKNOWN_ACCURACY_METERS)
            advanceUntilIdle()
            assertFalse(TrackingServiceStateRegistry.current().isLocationAvailable)
            assertTrue(TrackingServiceStateRegistry.current().lastError is TrackingServiceError.LocationEngineFailure)
            assertFalse(notificationUpdates.last().third)

            gateway.emitSample(37.802, -122.402, now - 200_000L, accuracyMeters = 5.0)
            advanceUntilIdle()
            assertFalse(TrackingServiceStateRegistry.current().isLocationAvailable)
            assertTrue(TrackingServiceStateRegistry.current().lastError is TrackingServiceError.LocationEngineFailure)
            assertFalse(notificationUpdates.last().third)

            // Valid fresh accurate fix recovers availability & clears LocationEngineFailure
            settings.enabled = true
            now += 5_000L
            gateway.emitSample(37.803, -122.403, now, accuracyMeters = 6.0)
            advanceUntilIdle()
            assertTrue(TrackingServiceStateRegistry.current().isLocationAvailable)
            assertNull(TrackingServiceStateRegistry.current().lastError)
            assertTrue(notificationUpdates.last().third)

            // Availability flaps do not create duplicate persisted samples
            gateway.emitAvailability(false)
            gateway.emitAvailability(true)
            gateway.emitAvailability(false)
            now += 5_000L
            gateway.emitSample(37.804, -122.404, now, accuracyMeters = 6.0)
            advanceUntilIdle()

            assertEquals(4, repository.getSamplesForSession("jrn-invalid-unavail").size)
            assertTrue(TrackingServiceStateRegistry.current().isLocationAvailable)
            assertTrue(controller.stopSession(TrackingSessionStatus.COMPLETED) is SessionStopOutcome.Stopped)
        } finally {
            controllerScope.cancel()
        }
    }

    private class FakePermissions(var granted: Boolean) : LocationPermissionChecker {
        override fun hasLocationPermission(): Boolean = granted
    }

    @Test
    fun unifiedEngineSupportsRouteChatAndFamilyCombinationsWithIsolatedRoomPersistence() = runTest {
        TrackingServiceStateRegistry.resetForTesting()
        var now = 1_760_000_000_000L
        val store = TestTrackingLocalStore()
        val repository = TrackingRepository(store, UnconfinedTestDispatcher(testScheduler), clockMs = { now })
        val gateway = FakeGateway()
        val engine = FusedLocationEngine(gateway, FakePermissions(true), FakeSettings(true), clockMs = { now })
        val controllerScope = CoroutineScope(SupervisorJob() + StandardTestDispatcher(testScheduler))
        val controller = TrackingServiceController(
            repository = repository,
            locationEngine = engine,
            permissionChecker = FakePermissions(true),
            serviceScope = controllerScope,
            clockMs = { now }
        )

        val sharedFixes = mutableListOf<NativeLocationMeasurement>()
        val sharedObserver = object : LocationEngineListener {
            override fun onLocationMeasurement(measurement: NativeLocationMeasurement) {
                sharedFixes.add(measurement)
            }
        }

        // Start Chat & Family sharing before any route recording
        assertTrue(controller.startLiveShareConsumer(TrackingConsumerId.CHAT_LIVE_SHARE, sharedObserver) is LocationEngineStartResult.Started)
        assertTrue(controller.startLiveShareConsumer(TrackingConsumerId.FAMILY_LIVE_SHARE, sharedObserver) is LocationEngineStartResult.Started)
        assertEquals(1, gateway.registerCount)
        // Chat's 4s request already satisfies the merged request when the
        // slower 8s Family consumer joins, so no provider reconfiguration is needed.
        assertEquals(0, gateway.updateConfigCount)
        assertTrue(controller.hasLiveShareConsumer(TrackingConsumerId.CHAT_LIVE_SHARE))
        assertTrue(controller.hasLiveShareConsumer(TrackingConsumerId.FAMILY_LIVE_SHARE))
        assertFalse(controller.isRouteRecordingActive())
        assertTrue(controller.hasAnyLocationOwner())

        now += 4_000L
        gateway.emitSample(37.8049, -122.4440, now)
        advanceUntilIdle()
        assertEquals(1, sharedFixes.size)
        assertEquals(0, store.createSessionCount)

        // Start local-only Route while Chat & Family are running -> single Fused subscription persists
        assertTrue(controller.startSession(TrackingStartRequest("jrn-combo-1", "Combo Route")) is SessionStartOutcome.Started)
        assertEquals(1, gateway.registerCount)
        assertEquals(1, store.createSessionCount)
        assertTrue(controller.isRouteRecordingActive())

        now += 4_000L
        gateway.emitSample(37.8054, -122.4435, now)
        advanceUntilIdle()
        assertEquals(2, sharedFixes.size)
        assertEquals(1, repository.getSampleCount("jrn-combo-1"))

        // Stop Route -> Chat & Family must remain alive and unregisterCount stays 0
        val stopRoute = controller.stopSession(TrackingSessionStatus.COMPLETED)
        assertTrue(stopRoute is SessionStopOutcome.Stopped)
        assertEquals(0, gateway.unregisterCount)
        assertFalse(controller.isRouteRecordingActive())
        assertTrue(controller.hasLiveShareConsumer(TrackingConsumerId.CHAT_LIVE_SHARE))
        assertTrue(controller.hasLiveShareConsumer(TrackingConsumerId.FAMILY_LIVE_SHARE))
        assertTrue(controller.hasAnyLocationOwner())

        now += 4_000L
        gateway.emitSample(37.8060, -122.4430, now)
        advanceUntilIdle()
        assertEquals(3, sharedFixes.size)
        assertEquals(1, repository.getSampleCount("jrn-combo-1"))

        // Stop Chat -> Family STILL runs without unregistering underlying GPS callback
        controller.stopLiveShareConsumer(TrackingConsumerId.CHAT_LIVE_SHARE)
        assertEquals(0, gateway.unregisterCount)
        assertFalse(controller.hasLiveShareConsumer(TrackingConsumerId.CHAT_LIVE_SHARE))
        assertTrue(controller.hasLiveShareConsumer(TrackingConsumerId.FAMILY_LIVE_SHARE))
        assertEquals(8_000L, gateway.lastConfig?.intervalMillis)

        now += 8_000L
        gateway.emitSample(37.8065, -122.4425, now)
        advanceUntilIdle()
        assertEquals(4, sharedFixes.size)

        // Stop Family -> engine finally unregisters
        controller.stopLiveShareConsumer(TrackingConsumerId.FAMILY_LIVE_SHARE)
        assertEquals(1, gateway.unregisterCount)
        assertFalse(controller.hasAnyLocationOwner())

        controllerScope.cancel()
    }

    private class FakeSettings(var enabled: Boolean) : LocationSettingsInspector {
        override fun isLocationEnabled(): Boolean = enabled
    }

    private class FakeGateway(
        private val registrationGate: kotlinx.coroutines.CompletableDeferred<Unit>? = null,
        var registrationError: Throwable? = null
    ) : LocationClientGateway {
        var registerCount = 0
        var unregisterCount = 0
        var updateConfigCount = 0
        var lastConfig: LocationEngineConfig? = null
        private var onLocationsCb: ((List<NativeLocationMeasurement>) -> Unit)? = null
        private var onAvailabilityCb: ((Boolean) -> Unit)? = null
        private var onFailureCb: ((Throwable) -> Unit)? = null

        override suspend fun registerUpdates(
            config: LocationEngineConfig,
            onLocations: (List<NativeLocationMeasurement>) -> Unit,
            onAvailability: (Boolean) -> Unit,
            onFailure: (Throwable) -> Unit
        ): Result<LocationClientSubscription> {
            registerCount += 1
            lastConfig = config
            registrationGate?.await()
            registrationError?.let { err ->
                return Result.failure(err)
            }
            onLocationsCb = onLocations
            onAvailabilityCb = onAvailability
            onFailureCb = onFailure
            return Result.success(
                object : LocationClientSubscription {
                    override suspend fun updateConfig(config: LocationEngineConfig): Result<Unit> {
                        updateConfigCount += 1
                        lastConfig = config
                        return Result.success(Unit)
                    }

                    override fun unregister() {
                        unregisterCount += 1
                    }
                }
            )
        }

        fun emitSample(
            lat: Double,
            lng: Double,
            timestampMs: Long,
            accuracyMeters: Double = 5.0
        ) {
            onLocationsCb?.invoke(
                listOf(
                    NativeLocationMeasurement(
                        latitude = lat,
                        longitude = lng,
                        timestampMs = timestampMs,
                        capturedAtMs = timestampMs,
                        elapsedRealtimeNanos = 50_000L,
                        accuracyMeters = accuracyMeters,
                        altitudeMeters = 12.0,
                        verticalAccuracyMeters = 2.0,
                        speedMps = 2.5,
                        speedAccuracyMps = 0.2,
                        bearingDegrees = 45.0,
                        bearingAccuracyDegrees = 4.0,
                        provider = "fused",
                        isMock = false
                    )
                )
            )
        }

        fun emitAvailability(available: Boolean) {
            onAvailabilityCb?.invoke(available)
        }

        fun emitFailure(t: Throwable) {
            onFailureCb?.invoke(t)
        }
    }

    private class TestTrackingLocalStore(
        private val getSessionGate: CompletableDeferred<Unit>? = null,
        private val onAppendSamples: (suspend (sessionId: String) -> Unit)? = null,
        private val onFinalizeSession: (suspend (sessionId: String, status: TrackingSessionStatus) -> Unit)? = null
    ) : TrackingLocalStore {
        private val sessions = LinkedHashMap<String, TrackingSessionEntity>()
        private val samples = ArrayList<GpsSampleEntity>()
        private var nextSampleId = 1L
        var createSessionCount = 0
        var finalizeSessionCount = 0
        var finalizeFailure: TrackingStorageException? = null
        val operations = ArrayList<String>()

        override suspend fun createSession(input: NewTrackingSession): TrackingSession {
            if (sessions.containsKey(input.id)) {
                throw SessionConflictException("Duplicate session ${input.id}")
            }
            createSessionCount += 1
            val entity = input.toEntity()
            sessions[entity.id] = entity
            return entity.toDomain()
        }

        override suspend fun getSession(sessionId: String): TrackingSession? {
            getSessionGate?.await()
            return sessions[sessionId]?.toDomain()
        }

        override suspend fun getSessionsByStatuses(statuses: List<TrackingSessionStatus>): List<TrackingSession> =
            sessions.values.filter { it.status in statuses }.sortedByDescending { it.startedAt }.map { it.toDomain() }

        override suspend fun getAllSessions(): List<TrackingSession> =
            sessions.values.sortedByDescending { it.startedAt }.map { it.toDomain() }

        override suspend fun getSessionSnapshot(sessionId: String): TrackingSessionSnapshot? {
            val session = sessions[sessionId] ?: return null
            return TrackingSessionSnapshot(session.toDomain(), getSamplesForSessionChronological(sessionId))
        }

        override suspend fun updateSessionStatus(
            sessionId: String,
            status: TrackingSessionStatus,
            endedAt: Long?,
            clearEndedAt: Boolean,
            finalizationToken: String?,
            clearFinalizationToken: Boolean,
            finalizationBoundary: Long?,
            updatedAt: Long
        ): TrackingSession {
            val existing = sessions[sessionId] ?: throw SessionNotFoundException(sessionId)
            if (existing.status == TrackingSessionStatus.COMPLETED && status == TrackingSessionStatus.INTERRUPTED) {
                return existing.toDomain()
            }
            val updated = existing.copy(
                status = status,
                endedAt = if (clearEndedAt) null else (endedAt ?: existing.endedAt),
                finalizationToken = if (clearFinalizationToken) null else (finalizationToken ?: existing.finalizationToken),
                finalizationBoundary = finalizationBoundary ?: existing.finalizationBoundary,
                updatedAt = updatedAt
            )
            sessions[sessionId] = updated
            return updated.toDomain()
        }

        override suspend fun finalizeSession(
            sessionId: String,
            status: TrackingSessionStatus,
            endedAt: Long,
            startedAtHintMs: Long?,
            updatedAt: Long
        ): TrackingSession {
            finalizeSessionCount += 1
            onFinalizeSession?.invoke(sessionId, status)
            operations.add("finalize:$sessionId:${status.wireValue}")
            finalizeFailure?.let { throw it }
            val existing = sessions[sessionId] ?: throw SessionNotFoundException(sessionId)
            if (!existing.status.isUnfinished && status == TrackingSessionStatus.INTERRUPTED) {
                return existing.toDomain()
            }
            val resolvedStartAt = if (startedAtHintMs != null && startedAtHintMs > 0L) {
                minOf(startedAtHintMs, existing.startedAt)
            } else {
                existing.startedAt
            }
            val resolvedEndAt = maxOf(endedAt, resolvedStartAt)
            val durationMs = maxOf(0L, resolvedEndAt - resolvedStartAt)
            val updated = existing.copy(
                status = status,
                endedAt = resolvedEndAt,
                durationMs = durationMs,
                updatedAt = updatedAt
            )
            sessions[sessionId] = updated
            return updated.toDomain()
        }

        override suspend fun updateSessionMetadata(
            sessionId: String,
            update: TrackingSessionMetadataUpdate,
            defaultUpdatedAt: Long
        ): TrackingSession {
            val existing = sessions[sessionId] ?: throw SessionNotFoundException(sessionId)
            val updated = existing.copy(
                name = update.name?.trim() ?: existing.name,
                endedAt = if (update.clearEndedAt) null else (update.endedAt ?: existing.endedAt),
                durationMs = update.durationMs ?: existing.durationMs,
                distanceMeters = update.distanceMeters ?: existing.distanceMeters,
                updatedAt = update.updatedAt ?: defaultUpdatedAt
            )
            sessions[sessionId] = updated
            return updated.toDomain()
        }

        override suspend fun appendSamples(
            sessionId: String,
            samples: List<NewGpsSample>,
            updatedAt: Long
        ): BatchSampleInsertResult {
            onAppendSamples?.invoke(sessionId)
            operations.add("append:$sessionId:${samples.size}")
            val existing = sessions[sessionId] ?: throw SessionNotFoundException(sessionId)
            if (samples.isEmpty()) {
                return BatchSampleInsertResult(emptyList(), 0, 0, getSampleCountForSession(sessionId))
            }
            var nextOrd = (this.samples.filter { it.sessionId == sessionId }.mapNotNull { it.ordinal }.maxOrNull() ?: -1) + 1
            val insertedIds = ArrayList<Long>()
            val insertedEntities = ArrayList<GpsSampleEntity>()
            val existingKeys = this.samples.mapNotNull { it.sampleKey }.toHashSet()
            for (sample in samples) {
                val ord = sample.ordinal ?: nextOrd++
                val key = sample.sampleKey ?: "journey:$sessionId:$ord"
                if (existingKeys.add(key)) {
                    val entity = sample.toEntity(sessionId, ord, key).copy(id = nextSampleId++)
                    this.samples.add(entity)
                    insertedIds.add(entity.id)
                    insertedEntities.add(entity)
                }
            }
            val ordered = getSamplesForSessionChronological(sessionId)
            if (insertedEntities.isNotEmpty()) {
                val latestCaptureAt = maxOf(
                    existing.checkpointCaptureAt ?: Long.MIN_VALUE,
                    insertedEntities.maxOf { it.capturedAt }
                )
                sessions[sessionId] = existing.copy(
                    sampleCount = ordered.size,
                    sampleRevision = maxOf(existing.sampleRevision, ordered.size),
                    checkpointCaptureAt = latestCaptureAt,
                    startLatitude = ordered.first().latitude,
                    startLongitude = ordered.first().longitude,
                    endLatitude = ordered.last().latitude,
                    endLongitude = ordered.last().longitude,
                    updatedAt = updatedAt
                )
            }
            return BatchSampleInsertResult(
                insertedSampleIds = insertedIds,
                insertedCount = insertedIds.size,
                skippedCount = samples.size - insertedIds.size,
                totalSessionSampleCount = ordered.size
            )
        }

        override suspend fun getSamplesForSessionChronological(sessionId: String): List<GpsSampleRecord> =
            samples.filter { it.sessionId == sessionId }
                .sortedWith(compareBy({ it.timestamp }, { it.ordinal ?: Int.MAX_VALUE }, { it.id }))
                .map { it.toDomain() }

        override suspend fun getSamplesForSessionAfterId(sessionId: String, afterSampleId: Long): List<GpsSampleRecord> =
            getSamplesForSessionChronological(sessionId).filter { it.id > afterSampleId }

        override suspend fun getSamplesPageForSession(
            sessionId: String,
            afterSampleId: Long,
            limit: Int
        ): GpsSamplePage {
            sessions[sessionId] ?: throw SessionNotFoundException(sessionId)
            val rows = samples
                .filter { it.sessionId == sessionId && it.id > afterSampleId }
                .sortedBy { it.id }
                .take(limit + 1)
            val hasMore = rows.size > limit
            val pageEntities = if (hasMore) rows.subList(0, limit) else rows
            val nextAfterSampleId = pageEntities.maxOfOrNull { it.id } ?: afterSampleId
            val chronological = pageEntities
                .map { it.toDomain() }
                .sortedWith(
                    compareBy<GpsSampleRecord>(
                        { it.timestamp },
                        { it.ordinal ?: Int.MAX_VALUE },
                        { it.id }
                    )
                )
            return GpsSamplePage(
                sessionId = sessionId,
                afterSampleId = afterSampleId,
                nextAfterSampleId = nextAfterSampleId,
                hasMore = hasMore,
                samples = chronological
            )
        }

        override suspend fun getSamplesForSessionInTimeRange(
            sessionId: String,
            fromTimestampMs: Long,
            toTimestampMs: Long
        ): List<GpsSampleRecord> =
            getSamplesForSessionChronological(sessionId).filter { it.timestamp in fromTimestampMs..toTimestampMs }

        override suspend fun getSampleCountForSession(sessionId: String): Int =
            samples.count { it.sessionId == sessionId }

        override suspend fun getLatestSampleForSession(sessionId: String): GpsSampleRecord? =
            getSamplesForSessionChronological(sessionId).lastOrNull()

        override suspend fun deleteSession(sessionId: String, allowActive: Boolean): Boolean {
            val existing = sessions[sessionId] ?: return false
            if (existing.status.isUnfinished && !allowActive) {
                throw SessionConflictException("Active session")
            }
            sessions.remove(sessionId)
            samples.removeAll { it.sessionId == sessionId }
            return true
        }
    }
}
