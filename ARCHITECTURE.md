# YellBack Core — Architecture

This document is the architectural reference for `yellback-core`. It covers *why* the code is shaped the way it is. The CLAUDE.md file covers *what* to do; this one covers why.

## The Signal/Event Duality

This is the most important concept in the codebase. Every detector emits two kinds of output:

**Discrete `TriggerEvent`s** — fire when the detector crosses its threshold. Have a type (scream / rage_type / desk_bang), a timestamp, and an intensity (0.0–1.0). The audio engine subscribes to these and plays sound clips in response. Cooldowns apply between events of the same type.

**Continuous `IntensitySignal`s** — emitted at each detector's sample rate regardless of whether a threshold was crossed. A 0.0–1.0 value representing the "how much is happening right now" signal for that detector. In v1, nothing consumes these. In v2, a planned multimodal fusion module will consume them to compute a unified frustration score.

Both outputs are live in v1. The `onIntensity` callback on `YellBackEngine` is a public API contract even though v1's consumers (the CLI and the Mac app) don't use it. This is deliberate forward-compat — removing it to "simplify" would force a painful v2 refactor.

## Why Three Independent Detectors

The mic, keyboard, and accelerometer detectors run as independent components, each with its own threshold, cooldown, and intensity calculation. They do not share state directly. Cross-trigger behaviour (the priming state) is mediated by the engine, not by direct detector-to-detector communication.

This matters because:
1. Detectors can be individually tested with synthetic input
2. Users can disable triggers independently via config
3. Porting to v2 (Rust/Tauri) can happen one detector at a time
4. A detector that crashes or stalls doesn't take down the others

## The Priming State

When any trigger fires, the engine enters "primed" state for a configurable window (default 5 seconds). While primed, the *other* triggers' thresholds are multiplied by a configurable factor (default 0.75), making them easier to fire. The trigger that caused the priming is NOT itself easier to fire — this prevents auto-retrigger loops.

The effect: once the user is in the zone (yelling, raging), the other sensors get more sensitive to whatever they're picking up. A small desk tap that wouldn't normally fire anything will fire during an active scream session. Once the user calms down (5 seconds of no triggers), thresholds reset.

The priming state is the one piece of "intelligence" in v1. It's a hand-tuned state machine, not ML. It makes the three detectors feel like a coherent system instead of three independent sensors reporting independently.

**Implementation:** `PrimingState` is owned by `YellBackEngine`. Detectors consult it before firing — they ask "given my current reading and the priming state, should I fire?" rather than applying thresholds independently.

**The expiry timer (`YellBackEngine.scheduleExpiryTimer`).** A one-shot timer ends the primed window. When it fires, `PrimingState` goes to idle and every detector gets its multiplier back to 1.0 (`handleExpiryTick`), so later readings are judged at the base threshold. A new trigger cancels the pending timer and arms another: window resets are common, and they replace the window rather than extend it.

## Why No UI Frameworks

`yellback-core` does not import AppKit, SwiftUI, or UIKit. This is a hard rule, enforced in CI.

The reason is forward-compat. v2's planned Windows/Linux implementation is a rewrite in Rust + Tauri, not a port of Swift code. But the *architecture* — detectors, signals, events, priming state, pack format, config schema — must survive that rewrite unchanged. If the core couples itself to Swift UI frameworks, the v2 architecture would have to be re-derived from scratch; keeping it UI-free means v2 is a translation exercise, not a re-design exercise.

Foundation, AVFoundation, CoreMotion, and CoreGraphics (for CGEventTap) are acceptable dependencies — they're OS-level APIs that Rust equivalents exist for on Windows/Linux. Yams (YAML parsing) is acceptable because Rust has serde_yaml.

## Public API Surface

The complete public API of `yellback-core` is:

```swift
public final class YellBackEngine {
    public init(config: EngineConfig)
    public func start() throws
    public func stop()
    public func setPack(id: String) throws
    public func loadPack(from url: URL) throws

    public var onTrigger: ((TriggerEvent) -> Void)?
    public var onIntensity: ((Trigger, IntensitySignal) -> Void)?
    public var onPermissionStateChange: ((PermissionState) -> Void)?
}

public enum Trigger {
    case scream, rageType, deskBang
}

public struct TriggerEvent {
    public let trigger: Trigger
    public let timestamp: Date
    public let intensity: Double  // 0.0 - 1.0
    public let wasPrimed: Bool    // Did priming state affect this firing?
}

public struct IntensitySignal {
    public let value: Double      // 0.0 - 1.0
    public let timestamp: Date
}

public struct PermissionState {
    public let microphone: PermissionStatus
    public let accessibility: PermissionStatus
}
```

Additions to the public API require a minor version bump. Breaking changes require a major version bump. The paid app pins an exact version of the core; additions are safe, removals are not.

## Config-First Design

Every tunable parameter has a config entry. Nothing is hardcoded to a magic number in the detectors. This matters because:
- Users can tune the app without recompiling
- Tests can load synthetic configs to exercise edge cases
- The paid app can ship preset configs ("office mode," "studio mode") without a forked codebase

The canonical config schema lives in `CONFIG_SCHEMA.md` and `config.example.yaml`. These two must stay in sync — if you change the schema, update both.

## Audio Engine Notes

`SoundEngine` wraps `AVAudioEngine`. Key decisions:

- **Clips are preloaded as `AVAudioPCMBuffer`** at pack-switch time, never at trigger time. Disk I/O during a trigger would blow the 100ms latency budget.
- **A pool of 8 `AVAudioPlayerNode`s** handles concurrent playback. When a trigger fires, grab an idle node, play the buffer, return to pool on completion. This handles the case where two triggers fire within 50ms of each other.
- **Master volume follows system volume** unless the consumer overrides. Respect mute. (An app that yells at you when your system is muted is a bug.)
- **Clips are `.caf`** (Core Audio Format). Lower decode latency than mp3 or wav.
- **No-repeat rule:** track recently-played clips per session, avoid repeats until the tier's pool is exhausted. Without this, users would hear the same scream twice in ten seconds and the illusion breaks.

## Engine Notes (`YellBackEngine.swift`)

- **Partial start (`start()`).** When a part fails to come up (a detector, the sound engine, the pack) and the engine still starts, the reasons are kept in `startupWarnings` for the consumer to show. The CLI reads it after `start()` and prints each line to stderr; the paid app shows them in its activity panel.
- **`onTrigger` is not gated by cooldown (`handleTriggerEvent`).** Cooldown decides only whether a sound plays. A suppressed event still reaches `onTrigger`, so consumers see all events. The call is made off the engine queue.
- **`onIntensity` is a pure forward (`handleIntensitySignal`).** It changes no state and must not take the engine queue: signals arrive often (the microphone sends one per audio buffer, about 43 a second with 1024-frame buffers at 44.1 kHz; the accelerometer one per HID report, and a report every 1000 microseconds is asked for), so the forwarding closure has to stay cheap. Thread safety on the receiving side is the consumer's job.

## Command-Line Tool (`yellback-cli/main.swift`)

With `--listen` the CLI ends in `RunLoop.main.run()`. Audio tap callbacks of `AVAudioEngine` arrive on their own thread, but `IOHIDManager` callbacks (desk-bang) arrive on the main run loop, where `AccelerometerDetector` schedules them. Without a running main loop no IOKit event is delivered.

## Detector Notes

### Microphone (`Detectors/MicDetector.swift`)

**Own audio engine.** `MicDetector` owns an `AVAudioEngine` for input, separate from the one in `SoundEngine` (which came later, in session 4 of the build). Apple's documentation is fine with two engines per process, and it keeps the detectors independent (see "Why Three Independent Detectors").

**Permission (`start()`, `requestMicrophoneAccess`).** The permission is asked for, with a 2 s limit, before the audio engine is started. The cases:

| State when asked | What happens |
|---|---|
| already granted | the callback answers at once, true |
| already denied | the callback answers at once, false |
| not determined, interactive Terminal | the macOS (TCC) dialog appears; the callback answers when the user does |
| not determined, non-interactive (CI, launchd, agent contexts) | no dialog can appear, and the callback may never fire |

Without a limit, the last case would hang. The 2 s were chosen as comfortably longer than any real prompt-and-grant round trip, yet short enough that a stuck non-interactive context shows up quickly. Nothing has measured the first half of that: the same limit cuts off a person who takes more than 2 s to answer the dialog, and `start()` then throws.

**Where the loud stretch is counted from (`sustainStartSample`).** It is the sample index of the first buffer of the current loud stretch. It is `nil` while the level is below the threshold, and it is reset after each event. In continuous loud audio the next loud buffer sets it again, without the level having dropped and risen.

**Why it is reset after an event (`evaluateTrigger`).** Without the reset every later buffer above the threshold would fire another event, at the audio tap's rate (about 43 per second with 1024-frame buffers at 44.1 kHz; the input's own rate applies). With it, continuous loud audio fires about once every `sustainSeconds`. Cooldown filtering is the engine's job, on top of this.

**`wasPrimed`.** True when the buffer that completed the sustain time was below the base threshold and at or above the primed one. Only that last buffer is looked at: earlier buffers of the stretch may have needed priming while the last one did not.

### Accelerometer (`Detectors/AccelerometerDetector.swift`)

**Waking the sensor (`start()`, `wakeSPUDriver`).** The SPU sensor of M2/M3/M4 Macs ships idle (`PowerState=0`, `ReportingState=0`). Until three IORegistry properties are set (`spuWakeProperties`), the HID device matches and opens cleanly but never delivers a report. On M1 Pro a system service of the OS (lid angle) wakes the sensor implicitly, so the step was not needed there. Base M1 laptops have no accessible sensor. The history is in `PROGRESS.md`, session 3+7 final.

**Schedule before open (`start()`).** The `IOHIDManager` is scheduled on the main run loop before it is opened. The working reverse-engineered references, OpenSlap and `olvvier`, all do it in this order; opening first has been observed to lose the first reports to a race.

**The callback's context (`start()`, `CallbackBox`).** IOKit callbacks are C function pointers, not Swift closures, so they capture nothing. `start()` hands IOKit a stable pointer to a heap box that holds a weak reference to `self`, and the C callback reaches the detector through it.

## Testing Strategy

Each detector has a unit test file that:
1. Loads a synthetic input fixture (recorded audio sample, keystroke trace, motion trace)
2. Instantiates the detector with a test config
3. Asserts that triggers fire (or don't fire) at expected timestamps
4. Asserts intensity values fall in expected ranges

Synthetic fixtures live in `Tests/YellBackCoreTests/Fixtures/`. When tuning a detector changes its behaviour, the test fixture's expectations must be updated in the same commit. Never loosen a test to make it pass without understanding why it broke.

Integration tests are deferred: they'd require a real mic, accelerometer, and keyboard, which is hard in CI. The CLI's smoke-test mode (`yellback --self-test`) covers that territory manually.

**Test seam (`YellBackEngine.playbackRecorder`).** A test-only override that receives each `play(intensity:)` call, so a test needs no real `SoundEngine`. When it is set, `soundEngine` is bypassed for playback; production code leaves it `nil`.

## What's NOT in This Architecture

To be explicit about things that might seem like good ideas but aren't:

- **No ML.** No on-device sentiment model. No speaker identification. The brand promise is "you scream, it yells back" — injecting intelligence that might suppress a trigger breaks the causal loop users expect.
- **No cloud.** Zero network calls from this package. (Pack downloads happen in the paid app, not in the core.)
- **No user data collection.** Ever. The core has no analytics SDK, no crash reporter, no telemetry. If a user wants to report a bug, they copy-paste from `--log-level debug`.
- **No account system.** The core has no concept of a user.
