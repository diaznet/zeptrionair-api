# Changelog

All notable changes are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- `ZeptrionDevice(fallback_hosts=...)`: further addresses of the same device, e.g. its IP address first and its mDNS name second. If the address in use cannot be connected to, a request goes to the next one right away (nothing was sent, so this is safe for every command); the WebSocket switches on its next attempt. `host`, `hosts`, `use_other_host()` and `drop_host()` (stop using an address that now reaches another device).
- Event stream: all channels are read once more shortly after a pushed change (`resync_after_change`, default 1.5 s, `None` to turn off), and values that no frame reported are emitted.
- `const.REPEATABLE_COMMANDS`; a command in it is sent once more if the connection dropped before any answer.
- Debug log of every key frame (`eid2`).
- `ChannelUpdate.pushed`: `False` for values read with `chscan` (after connecting, resync), not part of comparisons.
- Event stream: `backoff_min`, `backoff_max`.
- Smartbutton programming also under `/zapi/smartfront/prgm|prgn|prgs` (the API document names both paths); the first one that answers is used.
- Event stream: a WebSocket that stays open but stops sending frames is detected and reconnected. All channels are read shortly after a command sent through the same `ZeptrionDevice` (`check_after_command`, default 2 s, `None` to turn off) and while idle (every `liveness_interval`); a value that changed without a frame is emitted. After a command the WebSocket is reconnected right away; a difference found while idle is read again 3 s later first, so the end frame of a run that is just finishing is not mistaken for silence. `ZeptrionDevice.add_command_listener()` / `remove_command_listener()`.
- Fake device: `drop_next`, `skip_change_frames`, `request_headers`.

### Changed
- Every request asks for `Connection: close`: the zApp drops idle connections without notice, and a command over such a connection was lost.
- The liveness check counts an HTTP 500 from `/zrap/rssi` as alive (some zApps answer 500 there while working normally). On the WebSocket, the idle check now reads all channels instead (see above); `/zrap/rssi` remains the check for the `chnotify` fallback.
- `docs/protocol.md`: idle connections, repeatable commands, scene recall while moving, missing `eid1`/`eid2`, double presses, key reports while programming; covers on button faces without Smartfront (firmware 01.08.26) also send only `eid1`, without direction.

## [0.2.1]

### Added
- Test fixtures from four more devices: two 3340-4-B (2× dimmer, 3× on/off light) and a 3340-2-B dimmer, all with older button faces without Smartfront, and a 3340-2-B with Smartfront `920-3304.36.ZS`. WebSocket captures of a button face without Smartfront and of a short and a long Smartbutton press.

### Changed
- `docs/protocol.md`: dimmer reporting confirmed on hardware; full dim time measured at about 5.5 s (was reported as 3.4 s); unused channels report `val` `-1` on the 3340-4-B; button faces without Smartfront send no `eid2`; one `eid2` frame per press and release, also for long presses.
- Dev dependencies and the `setup-uv` action updated.

Thanks to [polar-gith](https://github.com/polar-gith) for the captures and measurements.

## [0.2.0]

### Added
- **Smartbutton programming:** `ZeptrionDevice.program_smartbutton()` (blink, wait for the press, store, switch programming mode off), `supports_smartbutton_programming()`, and the `zeptrionair_api.smartbutton` helpers (`channel_request`, merging commands per zApp, compaction, the 730-byte size check made before anything blinks). CLI: `zeptrion smartbutton`.
- `ZeptrionNotSupportedError`, `SmartbuttonProgramTooLongError`.
- `request(..., raw_json=...)`: sends a prepared JSON body with minimal headers.
- `testing.FakeZeptrionDevice`:
  - Feller scene semantics for covers (end stop + net time; a recall from elsewhere runs to that end stop, pauses 0.5 s, runs back) and commands towards the end stop the blind is at being ignored, both observed on real devices;
  - slats (`FakeChannel.tilt_time`);
  - hold-to-move wall keys (`hold_to_move=True`);
  - Smartbutton programming endpoints with the size limit;
  - LED background colours kept.
- `docs/protocol.md`: cover behaviour measured on a real shade (travel times, timed commands, scene replay), Smartbutton programming sequence.

### Fixed
- `FakeZeptrionDevice.stop()` waits for its simulation tasks to end.

## [0.1.1]

### Changed
- `testing.FakeZeptrionDevice`: dimmers now behave as real dimmers are reported to: the API reports `100` while lit (whatever the brightness) and `0` when off. The actual level is in `FakeChannel.level`; `dimmer_reports_level=True` restores the old behaviour.
- `docs/protocol.md`: dimmer reporting and full dim time (marked [UNVERIFIED]); Smartbutton programming paths verified (only `/zapi/smartbt` works).

### Added
- `FakeZeptrionDevice.set_level()` and `reported_value()`.

## [0.1.0]

### Added
- `ZeptrionDevice`: async client for one zApp device:
  - identification, channels, states, RSSI and MAC;
  - Smartfront key layout, sensors and LEDs;
  - capability probing;
  - channel commands (single and multi-channel), with validation;
  - channel descriptor updates;
  - LED background colours.
- Event stream:
  - WebSocket `/zrap/ws`, with `chnotify` long-poll fallback;
  - automatic reconnection with backoff;
  - HTTP liveness checks (the device doesn't answer WebSocket pings);
  - decoded key events.
- Lenient XML/JSON parsing that tolerates the quirks in the official documentation.
- mDNS discovery (`_zapp._tcp`, plus `_http._tcp` filtered to `zapp-*`).
- `zeptrion` CLI: `discover`, `info`, `channels`, `state`, `on`/`off`/`toggle`, `open`/`close`/`stop`, `move`, `dim`, `scene`, `send`, `rename`, `watch`, `dump`.
- Anonymised fixture capture (`zeptrion dump`, `python -m zeptrionair_api.capture`).
- Simulated device for tests (`zeptrionair_api.testing.FakeZeptrionDevice`).
- Protocol reference `docs/protocol.md`.

[Unreleased]: https://github.com/diaznet/zeptrionair-api/compare/v0.2.1...HEAD
[0.2.1]: https://github.com/diaznet/zeptrionair-api/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/diaznet/zeptrionair-api/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/diaznet/zeptrionair-api/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/diaznet/zeptrionair-api/releases/tag/v0.1.0
