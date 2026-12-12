package com.wayline.gps.tracking.service

import com.wayline.gps.tracking.location.LocationSampleMapper
import com.wayline.gps.tracking.location.NativeLocationMeasurement
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.cancel
import kotlinx.coroutines.test.StandardTestDispatcher
import kotlinx.coroutines.test.advanceTimeBy
import kotlinx.coroutines.test.advanceUntilIdle
import kotlinx.coroutines.test.runTest
import org.junit.Assert.assertEquals
import org.junit.Assert.assertNull
import org.junit.Assert.assertTrue
import org.junit.Test

@OptIn(ExperimentalCoroutinesApi::class)
class NativeLiveLocationPublisherTest {

    @Test
    fun publishesValidatedFixTimestampToChatAndFamilyIndependentlyAndIsolatesFamilyErrors() = runTest {
        val dispatcher = StandardTestDispatcher(testScheduler)
        val scope = CoroutineScope(SupervisorJob() + dispatcher)
        var nowWallMs = 1_760_000_100_000L
        var nowElapsedNanos = 500_000_000_000L
        val transport = FakeLiveLocationTransport()
        transport.familyResponses.add(LiveLocationPublishOutcome(httpStatus = 403, errorMessage = "Paused by organizer"))
        val statuses = mutableListOf<LiveShareStatusSnapshot>()

        val publisher = NativeLiveLocationPublisher(
            supabaseUrl = "https://example.supabase.co",
            publishableKey = "sb_publishable_test",
            accessToken = "acc-1",
            refreshToken = "ref-1",
            initialChatSessionIds = setOf("chat-1"),
            initialFamilyEnabled = true,
            scope = scope,
            ioDispatcher = dispatcher,
            clockMs = { nowWallMs },
            elapsedNanosClock = { nowElapsedNanos },
            transport = transport,
            logger = { _, _ -> },
            onStatusChanged = { statuses.add(it) }
        )

        // Initial status reflects waiting_for_gps instead of premature success
        assertEquals(LiveShareStatusSnapshot.GPS_STAGE_ACQUIRING, statuses.first().gpsStage)
        assertEquals(LiveShareStatusSnapshot.PUBLISH_STAGE_WAITING_FOR_GPS, statuses.first().chatPublishStage)
        assertEquals(LiveShareStatusSnapshot.PUBLISH_STAGE_WAITING_FOR_GPS, statuses.first().familyPublishStage)

        val fixTimestampMs = nowWallMs - 1_500L
        // capturedAtMs deliberately differs from fixTimestampMs to verify validated fix timestamp is published!
        publisher.onLocationMeasurement(
            measurement(
                lat = 37.8049,
                lng = -122.4440,
                timestampMs = fixTimestampMs,
                capturedAtMs = nowWallMs,
                elapsedRealtimeNanos = nowElapsedNanos
            )
        )
        advanceUntilIdle()

        assertEquals(1, transport.chatCalls.size)
        assertEquals("chat-1", transport.chatCalls.single().sessionId)
        assertEquals(LiveLocationSampleValidator.formatIsoTimestamp(fixTimestampMs), transport.chatCalls.single().payload.capturedAtIso)
        assertEquals(1, transport.familyCalls.size)

        val latestStatus = publisher.currentStatus()
        assertEquals(LiveShareStatusSnapshot.GPS_STAGE_ACTIVE, latestStatus.gpsStage)
        assertEquals(LiveShareStatusSnapshot.PUBLISH_STAGE_SUCCEEDED, latestStatus.chatPublishStage)
        assertNull(latestStatus.chatError)
        // Family 403 isolated to Family status only
        assertEquals(LiveShareStatusSnapshot.PUBLISH_STAGE_FAILED, latestStatus.familyPublishStage)
        assertEquals("Paused by organizer", latestStatus.familyError)

        publisher.close()
        scope.cancel()
    }

    @Test
    fun rapidGpsFixesDuringPassNeverStarveSecondChatSessionOrFamilyAndEnforceCadence() = runTest {
        val dispatcher = StandardTestDispatcher(testScheduler)
        val scope = CoroutineScope(SupervisorJob() + dispatcher)
        val initialWallMs = 1_760_000_200_000L
        val initialElapsedNanos = 600_000_000_000L
        // Keep the injected clocks synchronized with virtual time while retaining
        // deliberate mid-pass and cadence offsets from newly received GPS fixes.
        var manualClockOffsetMs = 0L
        val transport = FakeLiveLocationTransport()

        lateinit var publisher: NativeLiveLocationPublisher
        transport.onChatCall = { callIndex ->
            if (callIndex == 0) {
                // Inject a newer GPS fix right in the middle of publishing session 1!
                manualClockOffsetMs += 4_000L
                publisher.onLocationMeasurement(
                    measurement(
                        lat = 37.8055,
                        lng = -122.4435,
                        timestampMs = initialWallMs + manualClockOffsetMs,
                        elapsedRealtimeNanos = initialElapsedNanos + manualClockOffsetMs * 1_000_000L
                    )
                )
            }
        }

        publisher = NativeLiveLocationPublisher(
            supabaseUrl = "https://example.supabase.co",
            publishableKey = "sb_publishable_test",
            accessToken = "acc-1",
            refreshToken = "ref-1",
            initialChatSessionIds = setOf("chat-1", "chat-2"),
            initialFamilyEnabled = true,
            scope = scope,
            ioDispatcher = dispatcher,
            clockMs = { initialWallMs + manualClockOffsetMs + testScheduler.currentTime },
            elapsedNanosClock = { initialElapsedNanos + (manualClockOffsetMs + testScheduler.currentTime) * 1_000_000L },
            transport = transport,
            logger = { _, _ -> },
            onStatusChanged = {}
        )

        publisher.onLocationMeasurement(
            measurement(
                lat = 37.8049,
                lng = -122.4440,
                timestampMs = initialWallMs,
                elapsedRealtimeNanos = initialElapsedNanos
            )
        )
        // Drain work scheduled for the current instant only. advanceUntilIdle() would
        // also run chat-1's legitimate 5s cadence retry and distort this test phase.
        testScheduler.runCurrent()

        // Both chat sessions and Family were published cleanly; chat-2 received the fresher mid-pass fix!
        assertTrue(transport.chatCalls.any { it.sessionId == "chat-1" })
        assertTrue(transport.chatCalls.any { it.sessionId == "chat-2" })
        assertTrue(transport.familyCalls.isNotEmpty())
        assertEquals(37.8055, transport.chatCalls.first { it.sessionId == "chat-2" }.payload.latitude, 0.00001)

        // Advance only 3s (below 5s Chat and 8s Family cadence) -> no additional RPCs fire yet
        val chatCountBefore = transport.chatCalls.size
        val familyCountBefore = transport.familyCalls.size
        manualClockOffsetMs += 3_000L
        publisher.onLocationMeasurement(
            measurement(
                lat = 37.8060,
                lng = -122.4430,
                timestampMs = initialWallMs + manualClockOffsetMs + testScheduler.currentTime,
                elapsedRealtimeNanos = initialElapsedNanos + (manualClockOffsetMs + testScheduler.currentTime) * 1_000_000L
            )
        )
        testScheduler.runCurrent()
        assertEquals(chatCountBefore, transport.chatCalls.size)
        assertEquals(familyCountBefore, transport.familyCalls.size)

        publisher.close()
        scope.cancel()
    }

    @Test
    fun synchronizesSingle401TokenRefreshAcrossChatAndFamilyTargetsAndEmitsRotation() = runTest {
        val dispatcher = StandardTestDispatcher(testScheduler)
        val scope = CoroutineScope(SupervisorJob() + dispatcher)
        var nowWallMs = 1_760_000_300_000L
        var nowElapsedNanos = 700_000_000_000L
        val transport = FakeLiveLocationTransport()
        // Reject expired acc-old cleanly and accept acc-new
        transport.requireAccessToken = "acc-new"
        transport.nextRefreshOutcome = TokenRefreshOutcome.Success("acc-new", "ref-new")
        val rotatedEvents = mutableListOf<Pair<String, String>>()

        val publisher = NativeLiveLocationPublisher(
            supabaseUrl = "https://example.supabase.co",
            publishableKey = "sb_publishable_test",
            accessToken = "acc-old",
            refreshToken = "ref-old",
            initialChatSessionIds = setOf("chat-a", "chat-b"),
            initialFamilyEnabled = true,
            scope = scope,
            ioDispatcher = dispatcher,
            clockMs = { nowWallMs },
            elapsedNanosClock = { nowElapsedNanos },
            transport = transport,
            logger = { _, _ -> },
            onStatusChanged = {},
            onTokensRotated = { access, refresh -> rotatedEvents.add(access to refresh) }
        )

        publisher.onLocationMeasurement(
            measurement(
                lat = 37.8049,
                lng = -122.4440,
                timestampMs = nowWallMs,
                elapsedRealtimeNanos = nowElapsedNanos
            )
        )
        advanceUntilIdle()

        // Refresh called strictly once despite 2 Chat targets + 1 Family target
        assertEquals(1, transport.refreshCalls.size)
        assertEquals("ref-old", transport.refreshCalls.single())
        assertEquals(listOf("acc-new" to "ref-new"), rotatedEvents)
        assertEquals(LiveShareStatusSnapshot.PUBLISH_STAGE_SUCCEEDED, publisher.currentStatus().chatPublishStage)
        assertEquals(LiveShareStatusSnapshot.PUBLISH_STAGE_SUCCEEDED, publisher.currentStatus().familyPublishStage)

        publisher.close()
        scope.cancel()
    }

    @Test
    fun offlineFailuresBackoffWithoutBacklogAndPublishOnlyNewestFixWhenNetworkRecovers() = runTest {
        val dispatcher = StandardTestDispatcher(testScheduler)
        val scope = CoroutineScope(SupervisorJob() + dispatcher)
        var nowWallMs = 1_760_000_400_000L
        var nowElapsedNanos = 800_000_000_000L
        val transport = FakeLiveLocationTransport()
        transport.chatResponses.add(LiveLocationPublishOutcome(httpStatus = 0, failureKind = "UnknownHostException"))

        val publisher = NativeLiveLocationPublisher(
            supabaseUrl = "https://example.supabase.co",
            publishableKey = "sb_publishable_test",
            accessToken = "acc-1",
            refreshToken = "ref-1",
            initialChatSessionIds = setOf("chat-1"),
            initialFamilyEnabled = false,
            scope = scope,
            ioDispatcher = dispatcher,
            clockMs = { nowWallMs },
            elapsedNanosClock = { nowElapsedNanos },
            transport = transport,
            logger = { _, _ -> },
            onStatusChanged = {}
        )

        publisher.onLocationMeasurement(
            measurement(lat = 37.8010, lng = -122.4410, timestampMs = nowWallMs, elapsedRealtimeNanos = nowElapsedNanos)
        )
        testScheduler.runCurrent()
        assertEquals(1, transport.chatCalls.size)
        assertEquals(LiveShareStatusSnapshot.PUBLISH_STAGE_FAILED, publisher.currentStatus().chatPublishStage)

        // Newer GPS fix arrives during offline window -> backoff still blocks immediate send
        nowWallMs += 500L
        nowElapsedNanos += 500L * 1_000_000L
        publisher.onLocationMeasurement(
            measurement(lat = 37.8099, lng = -122.4499, timestampMs = nowWallMs, elapsedRealtimeNanos = nowElapsedNanos)
        )
        testScheduler.runCurrent()
        assertEquals(1, transport.chatCalls.size)

        // Network returns after backoff window (1500ms) -> scheduled retry sends ONLY latest 37.8099 fix, zero backlog
        nowWallMs += 1_500L
        nowElapsedNanos += 1_500L * 1_000_000L
        advanceTimeBy(1_500L)
        advanceUntilIdle()

        assertEquals(2, transport.chatCalls.size)
        assertEquals(37.8099, transport.chatCalls.last().payload.latitude, 0.00001)
        assertEquals(LiveShareStatusSnapshot.PUBLISH_STAGE_SUCCEEDED, publisher.currentStatus().chatPublishStage)

        publisher.close()
        assertEquals(LiveShareStatusSnapshot.GPS_STAGE_IDLE, publisher.currentStatus().gpsStage)
        scope.cancel()
    }

    @Test
    fun rejectsUnknownAccuracyMeasurementsWithoutCallingTransport() = runTest {
        val dispatcher = StandardTestDispatcher(testScheduler)
        val scope = CoroutineScope(SupervisorJob() + dispatcher)
        val nowWallMs = 1_760_000_500_000L
        val nowElapsedNanos = 900_000_000_000L
        val transport = FakeLiveLocationTransport()

        val publisher = NativeLiveLocationPublisher(
            supabaseUrl = "https://example.supabase.co",
            publishableKey = "sb_publishable_test",
            accessToken = "acc-1",
            refreshToken = "ref-1",
            initialChatSessionIds = setOf("chat-1"),
            initialFamilyEnabled = true,
            scope = scope,
            ioDispatcher = dispatcher,
            clockMs = { nowWallMs },
            elapsedNanosClock = { nowElapsedNanos },
            transport = transport,
            logger = { _, _ -> },
            onStatusChanged = {}
        )

        publisher.onLocationMeasurement(
            measurement(
                lat = 37.8049,
                lng = -122.4440,
                timestampMs = nowWallMs,
                elapsedRealtimeNanos = nowElapsedNanos,
                accuracyMeters = LocationSampleMapper.UNKNOWN_ACCURACY_METERS
            )
        )
        advanceUntilIdle()

        assertEquals(0, transport.chatCalls.size)
        assertEquals(0, transport.familyCalls.size)
        assertEquals(LiveShareStatusSnapshot.GPS_STAGE_SIGNAL_UNAVAILABLE, publisher.currentStatus().gpsStage)

        publisher.close()
        scope.cancel()
    }

    @Test
    fun dropsExpiredBufferedFixOnRetryInsteadOfPublishingStaleCoordinates() = runTest {
        val dispatcher = StandardTestDispatcher(testScheduler)
        val scope = CoroutineScope(SupervisorJob() + dispatcher)
        var nowWallMs = 1_760_000_600_000L
        var nowElapsedNanos = 950_000_000_000L
        val transport = FakeLiveLocationTransport()
        transport.chatResponses.add(LiveLocationPublishOutcome(httpStatus = 0, failureKind = "SocketTimeoutException"))

        val publisher = NativeLiveLocationPublisher(
            supabaseUrl = "https://example.supabase.co",
            publishableKey = "sb_publishable_test",
            accessToken = "acc-1",
            refreshToken = "ref-1",
            initialChatSessionIds = setOf("chat-1"),
            initialFamilyEnabled = false,
            scope = scope,
            ioDispatcher = dispatcher,
            clockMs = { nowWallMs },
            elapsedNanosClock = { nowElapsedNanos },
            transport = transport,
            logger = { _, _ -> },
            onStatusChanged = {}
        )

        publisher.onLocationMeasurement(
            measurement(lat = 37.8010, lng = -122.4410, timestampMs = nowWallMs, elapsedRealtimeNanos = nowElapsedNanos)
        )
        testScheduler.runCurrent()
        assertEquals(1, transport.chatCalls.size)

        // Advance past MAX_SAMPLE_AGE_MS (120s) without a new GPS fix before backoff retry wakes
        nowWallMs += 125_000L
        nowElapsedNanos += 125_000L * 1_000_000L
        advanceTimeBy(2_000L)
        advanceUntilIdle()

        // Retry must drop the expired fix instead of publishing stale coordinates
        assertEquals(1, transport.chatCalls.size)
        assertEquals(LiveShareStatusSnapshot.GPS_STAGE_SIGNAL_UNAVAILABLE, publisher.currentStatus().gpsStage)
        assertEquals(LiveShareStatusSnapshot.PUBLISH_STAGE_WAITING_FOR_GPS, publisher.currentStatus().chatPublishStage)

        // Subsequent fresh GPS fix recovers immediately
        publisher.onLocationMeasurement(
            measurement(lat = 37.8020, lng = -122.4420, timestampMs = nowWallMs, elapsedRealtimeNanos = nowElapsedNanos)
        )
        advanceUntilIdle()
        assertEquals(2, transport.chatCalls.size)
        assertEquals(LiveShareStatusSnapshot.PUBLISH_STAGE_SUCCEEDED, publisher.currentStatus().chatPublishStage)

        publisher.close()
        scope.cancel()
    }

    @Test
    fun midPassUpdateTargetsAddsNewSessionAndPublishesImmediatelyWithoutNewFix() = runTest {
        val dispatcher = StandardTestDispatcher(testScheduler)
        val scope = CoroutineScope(SupervisorJob() + dispatcher)
        val nowWallMs = 1_760_000_700_000L
        val nowElapsedNanos = 1_000_000_000_000L
        val transport = FakeLiveLocationTransport()

        lateinit var publisher: NativeLiveLocationPublisher
        transport.onChatCall = { callIndex ->
            if (callIndex == 0) {
                publisher.updateTargets(chatSessionIds = setOf("chat-1", "chat-2"), familyEnabled = true)
            }
        }

        publisher = NativeLiveLocationPublisher(
            supabaseUrl = "https://example.supabase.co",
            publishableKey = "sb_publishable_test",
            accessToken = "acc-1",
            refreshToken = "ref-1",
            initialChatSessionIds = setOf("chat-1"),
            initialFamilyEnabled = false,
            scope = scope,
            ioDispatcher = dispatcher,
            clockMs = { nowWallMs },
            elapsedNanosClock = { nowElapsedNanos },
            transport = transport,
            logger = { _, _ -> },
            onStatusChanged = {}
        )

        publisher.onLocationMeasurement(
            measurement(lat = 37.8049, lng = -122.4440, timestampMs = nowWallMs, elapsedRealtimeNanos = nowElapsedNanos)
        )
        advanceUntilIdle()

        assertTrue(transport.chatCalls.any { it.sessionId == "chat-1" })
        assertTrue(transport.chatCalls.any { it.sessionId == "chat-2" })
        assertEquals(1, transport.familyCalls.size)

        publisher.close()
        scope.cancel()
    }

    @Test
    fun terminalRevocationsTriggerCallbacksWhileNonTerminalCapturedBeforeDoesNotRevoke() = runTest {
        val dispatcher = StandardTestDispatcher(testScheduler)
        val scope = CoroutineScope(SupervisorJob() + dispatcher)
        val initialWallMs = 1_760_000_800_000L
        val initialElapsedNanos = 1_100_000_000_000L
        val transport = FakeLiveLocationTransport()
        val revokedChats = mutableListOf<String>()
        var familyRevokedCount = 0
        var sessionAuthRevokedCount = 0

        // chat-1 fails with 404 P0002 (revoked), chat-2 succeeds, chat-3 fails 403 "captured before" (not revoked), family gets 403 (revoked)
        transport.chatResponses.add(LiveLocationPublishOutcome(httpStatus = 404, errorCode = "P0002", errorMessage = "Session ended"))
        transport.chatResponses.add(LiveLocationPublishOutcome(httpStatus = 200))
        transport.chatResponses.add(
            LiveLocationPublishOutcome(
                httpStatus = 403,
                errorCode = "42501",
                errorMessage = "Cannot publish coordinates captured before the location-sharing session was accepted."
            )
        )
        transport.familyResponses.add(LiveLocationPublishOutcome(httpStatus = 403, errorCode = "42501", errorMessage = "Removed from Family"))

        val publisher = NativeLiveLocationPublisher(
            supabaseUrl = "https://example.supabase.co",
            publishableKey = "sb_publishable_test",
            accessToken = "acc-1",
            refreshToken = "ref-1",
            initialChatSessionIds = setOf("chat-1", "chat-2", "chat-3"),
            initialFamilyEnabled = true,
            scope = scope,
            ioDispatcher = dispatcher,
            // Derive both injected clocks from virtual scheduler time. A fixed fake
            // clock would keep the retry deadline stationary while advanceUntilIdle()
            // continues executing delayed retries forever.
            clockMs = { initialWallMs + testScheduler.currentTime },
            elapsedNanosClock = { initialElapsedNanos + testScheduler.currentTime * 1_000_000L },
            transport = transport,
            logger = { _, _ -> },
            onStatusChanged = {},
            onChatSessionRevoked = { revokedChats.add(it) },
            onFamilyAuthorizationRevoked = { familyRevokedCount += 1 },
            onSessionAuthRevoked = { sessionAuthRevokedCount += 1 }
        )

        publisher.onLocationMeasurement(
            measurement(
                lat = 37.8049,
                lng = -122.4440,
                timestampMs = initialWallMs,
                elapsedRealtimeNanos = initialElapsedNanos
            )
        )
        // The non-terminal 403 is retried once; the fake transport then succeeds.
        // Scheduler-derived clocks advance with each retry delay.
        advanceUntilIdle()

        assertEquals(listOf("chat-1"), revokedChats)
        assertEquals(1, familyRevokedCount)
        assertEquals(0, sessionAuthRevokedCount)

        // Now force 401 + InvalidGrant refresh -> onSessionAuthRevoked fires strictly once
        transport.requireAccessToken = "never-matches"
        transport.nextRefreshOutcome = TokenRefreshOutcome.InvalidGrant(400, "Invalid Refresh Token")
        val nextWallMs = initialWallMs + testScheduler.currentTime + 1_000L
        val nextElapsedNanos = initialElapsedNanos + (testScheduler.currentTime + 1_000L) * 1_000_000L
        publisher.onLocationMeasurement(
            measurement(
                lat = 37.8050,
                lng = -122.4441,
                timestampMs = nextWallMs,
                elapsedRealtimeNanos = nextElapsedNanos
            )
        )
        advanceUntilIdle()
        assertEquals(1, sessionAuthRevokedCount)

        publisher.close()
        scope.cancel()
    }

    @Test
    fun updateAuthRejectsOlderJwtForSameSubjectAndAcceptsNewerJwt() = runTest {
        val dispatcher = StandardTestDispatcher(testScheduler)
        val scope = CoroutineScope(SupervisorJob() + dispatcher)
        var nowWallMs = 1_760_000_900_000L
        var nowElapsedNanos = 1_200_000_000_000L
        val transport = FakeLiveLocationTransport()

        val jwtMid = fakeJwt(sub = "user-1", expSec = 2_000L, iatSec = 1_000L)
        val jwtOlder = fakeJwt(sub = "user-1", expSec = 1_500L, iatSec = 900L)
        val jwtNewer = fakeJwt(sub = "user-1", expSec = 3_000L, iatSec = 1_500L)

        val publisher = NativeLiveLocationPublisher(
            supabaseUrl = "https://example.supabase.co",
            publishableKey = "sb_publishable_test",
            accessToken = jwtMid,
            refreshToken = "ref-mid",
            initialChatSessionIds = setOf("chat-1"),
            initialFamilyEnabled = false,
            scope = scope,
            ioDispatcher = dispatcher,
            clockMs = { nowWallMs },
            elapsedNanosClock = { nowElapsedNanos },
            transport = transport,
            logger = { _, _ -> },
            onStatusChanged = {}
        )

        publisher.updateAuth(accessToken = jwtOlder, refreshToken = "ref-old")
        publisher.onLocationMeasurement(
            measurement(lat = 37.8049, lng = -122.4440, timestampMs = nowWallMs, elapsedRealtimeNanos = nowElapsedNanos)
        )
        advanceUntilIdle()
        assertEquals(jwtMid, transport.chatCalls.last().accessToken)

        publisher.updateAuth(accessToken = jwtNewer, refreshToken = "ref-new")
        nowWallMs += 6_000L
        nowElapsedNanos += 6_000L * 1_000_000L
        publisher.onLocationMeasurement(
            measurement(lat = 37.8055, lng = -122.4445, timestampMs = nowWallMs, elapsedRealtimeNanos = nowElapsedNanos)
        )
        advanceUntilIdle()
        assertEquals(jwtNewer, transport.chatCalls.last().accessToken)

        publisher.close()
        scope.cancel()
    }

    @Test
    fun updateAuthWithDifferentSubjectClearsTargetsStopsPublishingAndRejectsPreviousSubjectReturn() = runTest {
        val dispatcher = StandardTestDispatcher(testScheduler)
        val scope = CoroutineScope(SupervisorJob() + dispatcher)
        var nowWallMs = 1_760_001_000_000L
        var nowElapsedNanos = 1_300_000_000_000L
        val transport = FakeLiveLocationTransport()

        val jwtUserA = fakeJwt(sub = "user-a", expSec = 2_000L, iatSec = 1_000L)
        val jwtUserB = fakeJwt(sub = "user-b", expSec = 2_500L, iatSec = 1_200L)

        val publisher = NativeLiveLocationPublisher(
            supabaseUrl = "https://example.supabase.co",
            publishableKey = "sb_publishable_test",
            accessToken = jwtUserA,
            refreshToken = "ref-a",
            initialChatSessionIds = setOf("chat-user-a"),
            initialFamilyEnabled = true,
            scope = scope,
            ioDispatcher = dispatcher,
            clockMs = { nowWallMs },
            elapsedNanosClock = { nowElapsedNanos },
            transport = transport,
            logger = { _, _ -> },
            onStatusChanged = {}
        )

        publisher.onLocationMeasurement(
            measurement(lat = 37.8049, lng = -122.4440, timestampMs = nowWallMs, elapsedRealtimeNanos = nowElapsedNanos)
        )
        advanceUntilIdle()
        assertEquals(1, transport.chatCalls.size)
        assertEquals(1, transport.familyCalls.size)

        // Identity changes to user-b -> immediately purge user-a targets & stop publishing.
        publisher.updateAuth(accessToken = jwtUserB, refreshToken = "ref-b")
        val afterSwitchStatus = publisher.currentStatus()
        assertEquals(0, afterSwitchStatus.chatSessionCount)
        assertEquals(false, afterSwitchStatus.familyEnabled)
        assertEquals(LiveShareStatusSnapshot.GPS_STAGE_IDLE, afterSwitchStatus.gpsStage)
        assertEquals(LiveShareStatusSnapshot.PUBLISH_STAGE_IDLE, afterSwitchStatus.chatPublishStage)
        assertEquals(LiveShareStatusSnapshot.PUBLISH_STAGE_IDLE, afterSwitchStatus.familyPublishStage)

        // Subsequent GPS fixes must NOT publish under user-b to user-a's old targets.
        nowWallMs += 10_000L
        nowElapsedNanos += 10_000L * 1_000_000L
        publisher.onLocationMeasurement(
            measurement(lat = 37.8060, lng = -122.4450, timestampMs = nowWallMs, elapsedRealtimeNanos = nowElapsedNanos)
        )
        advanceUntilIdle()
        assertEquals(1, transport.chatCalls.size)
        assertEquals(1, transport.familyCalls.size)

        publisher.close()
        scope.cancel()
    }

    private fun fakeJwt(sub: String, expSec: Long, iatSec: Long): String {
        val header = encodeBase64Url("""{"alg":"HS256","typ":"JWT"}""")
        val payload = encodeBase64Url("""{"sub":"$sub","exp":$expSec,"iat":$iatSec}""")
        return "$header.$payload.sig"
    }

    private fun encodeBase64Url(text: String): String {
        val alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_"
        val bytes = text.toByteArray(Charsets.UTF_8)
        val out = StringBuilder(((bytes.size + 2) / 3) * 4)
        var i = 0
        while (i < bytes.size) {
            val b0 = bytes[i].toInt() and 0xFF
            val b1 = if (i + 1 < bytes.size) bytes[i + 1].toInt() and 0xFF else 0
            val b2 = if (i + 2 < bytes.size) bytes[i + 2].toInt() and 0xFF else 0
            out.append(alphabet[(b0 ushr 2) and 0x3F])
            out.append(alphabet[((b0 shl 4) or (b1 ushr 4)) and 0x3F])
            if (i + 1 < bytes.size) out.append(alphabet[((b1 shl 2) or (b2 ushr 6)) and 0x3F])
            if (i + 2 < bytes.size) out.append(alphabet[b2 and 0x3F])
            i += 3
        }
        return out.toString()
    }

    private data class RecordedChatCall(
        val sessionId: String,
        val accessToken: String,
        val payload: LiveSharePayload
    )

    private data class RecordedFamilyCall(
        val accessToken: String,
        val payload: LiveSharePayload
    )

    private class FakeLiveLocationTransport : LiveLocationTransport {
        val chatCalls = mutableListOf<RecordedChatCall>()
        val familyCalls = mutableListOf<RecordedFamilyCall>()
        val refreshCalls = mutableListOf<String>()
        val chatResponses = ArrayDeque<LiveLocationPublishOutcome>()
        val familyResponses = ArrayDeque<LiveLocationPublishOutcome>()
        var requireAccessToken: String? = null
        var nextRefreshOutcome: TokenRefreshOutcome = TokenRefreshOutcome.TransientError(0)
        var onChatCall: ((Int) -> Unit)? = null

        override fun publishChatLocation(
            supabaseUrl: String,
            publishableKey: String,
            accessToken: String,
            sessionId: String,
            payload: LiveSharePayload
        ): LiveLocationPublishOutcome {
            val idx = chatCalls.size
            chatCalls.add(RecordedChatCall(sessionId, accessToken, payload))
            onChatCall?.invoke(idx)
            if (requireAccessToken != null && accessToken != requireAccessToken) {
                return LiveLocationPublishOutcome(httpStatus = 401, errorMessage = "JWT expired")
            }
            return if (chatResponses.isNotEmpty()) {
                chatResponses.removeFirst()
            } else {
                LiveLocationPublishOutcome(httpStatus = 200)
            }
        }

        override fun publishFamilyLocation(
            supabaseUrl: String,
            publishableKey: String,
            accessToken: String,
            payload: LiveSharePayload
        ): LiveLocationPublishOutcome {
            familyCalls.add(RecordedFamilyCall(accessToken, payload))
            if (requireAccessToken != null && accessToken != requireAccessToken) {
                return LiveLocationPublishOutcome(httpStatus = 401, errorMessage = "JWT expired")
            }
            return if (familyResponses.isNotEmpty()) {
                familyResponses.removeFirst()
            } else {
                LiveLocationPublishOutcome(httpStatus = 200)
            }
        }

        override fun refreshSessionTokens(
            supabaseUrl: String,
            publishableKey: String,
            refreshToken: String
        ): TokenRefreshOutcome {
            refreshCalls.add(refreshToken)
            val outcome = nextRefreshOutcome
            if (outcome is TokenRefreshOutcome.Success) {
                requireAccessToken = outcome.accessToken
            }
            return outcome
        }
    }

    private fun measurement(
        lat: Double,
        lng: Double,
        timestampMs: Long,
        capturedAtMs: Long = timestampMs,
        elapsedRealtimeNanos: Long? = 100_000_000_000L,
        accuracyMeters: Double = 8.0
    ) = NativeLocationMeasurement(
        latitude = lat,
        longitude = lng,
        timestampMs = timestampMs,
        capturedAtMs = capturedAtMs,
        elapsedRealtimeNanos = elapsedRealtimeNanos,
        accuracyMeters = accuracyMeters,
        altitudeMeters = 10.0,
        verticalAccuracyMeters = null,
        speedMps = 2.0,
        speedAccuracyMps = null,
        bearingDegrees = 180.0,
        bearingAccuracyDegrees = null,
        provider = "fused",
        isMock = false
    )
}
