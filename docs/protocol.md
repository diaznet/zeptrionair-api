# zeptrionAir local protocol

This document describes the local HTTP and WebSocket interface of Feller zeptrionAir WLAN devices ("zApp"). It combines:

- **[PDF]** Feller's official "zApp API" document `10.ZEPAPI-E.1612` (Version 1.0), in this folder as `10ZEPAPIE1612.pdf`;
- **[OBS]** behaviour observed on real devices (3340-2-B, firmware 01.08.28, captured 2026-11-02), with fixtures in `tests/fixtures/`;
- **[HEUR]** inferences drawn from those observations. These may not hold on other hardware.
- **[UNVERIFIED]** behaviour reported for hardware we couldn't test ourselves. Confirmations or corrections are welcome.

The WebSocket endpoint and its message format are **not documented by Feller** at all; everything about them is [OBS].

> Feller has discontinued zeptrion/zeptrionAIR. No newer official API document is known.

---

## 1. Devices

| Product | Type | Channels | Notes |
|---|---|---|---|
| WLAN-Nebenstelle 4K | 3340-4-A / 3340-4-B (V2) | 4 | untested |
| WLAN-Zwischenmodul 2K | 3340-2-A / 3340-2-B (V2) | 2 | 3340-2-B tested |

[PDF] A Smartfront (front plate with keys, RGB LEDs and optional sensors) can be fitted on the 3340-2-B.

## 2. Transport

- HTTP on port 80, **no authentication**, no TLS.
- Base paths: `/zrap/…` (XML) and `/zapi/…` (JSON).
- **Reads:** `GET`, response `text/xml`. [OBS] The whole document is on a single line, with an XML declaration of `encoding="US-ASCII"` or `"UTF-8"`. [PDF] Special characters are escaped as XML entities (`&amp;`, `&lt;`, …).
- **Writes:** `POST` with an `application/x-www-form-urlencoded` body, percent-encoded UTF-8 (`name=K%C3%BCche`). [PDF] Success is **HTTP 302**; clients must not follow the redirect.
- **Errors:** [PDF] HTTP status ≥ 400. [OBS] An unknown path returns 404 with a small HTML page.
- [OBS] The device closes idle keep-alive connections without notice; a command sent over such a connection is lost (the client sees the server disconnect, the command never runs). Ask for `Connection: close` on every request so that no idle connection is reused.
- [OBS] Responses take about 30–330 ms. The device is a small embedded server, so keep concurrent requests low (≤ 2 per device recommended).
- [PDF] The examples in the PDF contain malformed XML (`</hnotify>`, `<chdes>` used as a closing tag). [OBS] Real responses were well-formed, but parsers should still be lenient.

## 3. Discovery

- **mDNS:** [PDF] firmware ≥ 01.08.00 registers `_zapp._tcp`, and for backward compatibility also `_http._tcp`. Older firmware registers `_http._tcp` only.
  - Instance and host name: `zapp-<serial>` (`zapp-YYWWNNNN.local`, where YY = production year, WW = production week, NNNN = sequence number).
  - [OBS] TXT records: `type=3340-2-B`, `sw=01.08.28`, and an empty `path`.
  - [OBS] **Unreliable:** one of 8 devices never answered an mDNS browse within 30 s, although it answered HTTP. Always provide manual host entry.
- [PDF] The hostname equals the factory SSID (`zApp-<serial>`), but case-insensitive.
- [PDF] In access-point mode (factory default) the device is at `192.168.0.1`.

## 4. Endpoints

### 4.1 `GET /zrap/id`: device identification
```xml
<id><hw>01.05.02</hw><sn>99990001</sn><sys>ZEPTRION</sys><type>3340-2-B</type><oen>zApp</oen>
<sw>01.08.28 (Jun  1 2018 09:13:39)</sw><boot>01.04.02 (Apr 13 2018 10:08:29)</boot></id>
```
- `sn` is the serial number, unique per device, and matches the hostname.
- Version format: `MM.mm.bb<other text>`, each part 2 digits; higher numbers are newer. A single attribute can be read with `/zrap/id/<attr>`.

### 4.2 `GET|POST /zrap/chdes[/chN[/attr]]`: channel descriptors
```xml
<chdes><ch1><name>Light 1</name><group>Room A</group><icon>1492</icon><type>00</type><cat>1</cat></ch1>…</chdes>
```
| Attribute | Max bytes (UTF-8) | Meaning |
|---|---|---|
| `name` | 32 | channel name |
| `group` | 32 | room / group |
| `icon` | 24 | icon ID used by the Feller app |
| `type` | 4 | free use |
| `cat` | 4 | **channel category**, see below |

- [PDF] These are free-form fields for client apps.
- [OBS] The Feller app stores its channel configuration in them, and `cat` is the field that reliably identifies what is connected:

| `cat` | Meaning | Source |
|---|---|---|
| `1` | on/off light | OBS |
| `3` | dimmer | OBS (3340-2-B and 3340-4-B, 01.08.28) |
| `5` | blind / shade / shutter | OBS |
| `6` | awning (Markise) | HEUR (from other projects, untested) |
| `00`, `-1` | unused channel | OBS; the name defaults to `zApp-<serial> (<n>)`. In `chscan` an unused channel reports `val` `-1` on the 3340-4-B and `0` on the 3340-2-B |

To write: `POST /zrap/chdes/ch1` with body `name=Kitchen&group=First+floor`.

### 4.3 `GET /zrap/chscan[/chN]`: channel state
```xml
<chscan><ch1><val>0</val></ch1><ch2><val>100</val></ch2></chscan>
```
- Lights: 0 = off, 100 = on.
- Dimmers [OBS] (3340-2-B and 3340-4-B, 01.08.28): **100 whenever lit, whatever the brightness**, and 0 when off, so the brightness can't be read back. Clients have to track it themselves (optimistically).
- Dim time [OBS]: holding the wall key, a dimmer goes from 100 % to its minimum in about **5.5 s** (measured with a stopwatch, several times, on both models). Holding the key longer keeps it at the minimum; it does not reverse. Switching on (100 %) and then sending `dim_down_<t>` reaches the minimum with *t* ≈ 5500 ms; with 3400 ms it stayed visibly brighter. Dimming up was not timed (100 % is hard to see). These times depend on the installation: how far a dimmer goes down depends on the dimmer and the lamp, and blind travel and slat tilt times depend on the blind and its slats. Treat the values here as examples from one installation, and let clients configure or learn them per channel.
- [PDF] says "-1 for blinds". [OBS] On 01.08.28, covers report **0 = motor stopped, 100 = motor running**. See section 5.

### 4.4 `GET /zrap/chnotify`: long poll
- [PDF] Same format as `chscan` (root element `<chnotify>`).
- The request is held open until a channel changes, or for at most 30 s; then the client re-requests.
- Use it as a fallback push channel when the WebSocket isn't available.
- [OBS] It works on 01.08.28 alongside the WebSocket; a change arrived about 140 ms after the command.

### 4.5 `POST /zrap/chctrl/chN` and `POST /zrap/chctrl`: control
Single channel: `POST /zrap/chctrl/ch1` with `cmd=on`.
Several channels in one request: `POST /zrap/chctrl` with `cmd1=on&cmd2=off`.

| `cmd` | Effect |
|---|---|
| `on`, `off`, `toggle` | light on (100 %), off, or toggle |
| `dim_up`, `dim_down` | start dimming (`stop` to hold) |
| `open`, `close` | move the cover fully open / closed |
| `move_open`, `move_close` | start moving the cover (`stop` to hold) |
| `stop` | stop dimming or moving |
| `recall_s1` … `recall_s4` | recall scene 1–4 |
| `store_s1` … `store_s4` | store the current state as scene 1–4 |
| `delete_s1` … `delete_s4` | delete scene 1–4 |
| `dim_up_<t>`, `dim_down_<t>`, `dim_<t>` | dim for *t* ms, then stop (t = 100–32000) |
| `move_open_<t>`, `move_close_<t>` | move for *t* ms, then stop (t = 100–32000) |

[OBS] A `recall_sN` sent while the cover is still moving is ignored. `toggle`, the timed commands and `dim_*` act again if sent twice; `on`, `off`, `open`, `close`, `stop` and the scene commands do no harm when they arrive twice, so only these may be resent after a dropped connection.

### 4.6 `GET /zrap/rssi`: Wi-Fi signal
`<rssi><dbm>-64</dbm></rssi>`. [PDF] Below −75 dBm the connection is unreliable. [OBS] Once, on a 3340-4-B at −60 dBm, a request returned 500 with an empty body during a burst of sequential requests; the next one returned 200. Treat a single failure as transient. [OBS] Some 3340-2-B with firmware from 2018 answer `/zrap/rssi` with 500 for long stretches while everything else works; an answer at all shows the device is there.

### 4.7 `GET /zrap/net/mac`: MAC address
`<mac>02:00:00:00:00:01</mac>`

> ⚠️ **Never request `/zrap/net` as a whole.** [PDF] It includes the Wi-Fi password `pw` while the device is in access-point mode. Read only `/zrap/net/mac`.

### 4.8 Smartfront: `/zapi/smartfront/*` (JSON)
Present only when a Smartfront is fitted; otherwise the endpoints return 404.

[OBS] Without a Smartfront (older button faces, seen on 3340-2-B and 3340-4-B): every `/zapi/*` path tested returns 404, including `/zapi/smartbt/prgm`. Wall keys still work, but the WebSocket only sends `eid1` when a channel value changes. There is no `eid2`, and nothing at all while a key is held to dim, so a client can't see key presses or hold times on these devices.

[OBS] The same holds for covers and for older firmware: on a 3340-2-B with two covers and firmware 01.08.26 (capture by heldchen, 2026-11-22), down, stop and up with the wall keys on both channels produced only `eid1` frames, `val` 100 when a run started and 0 when it stopped, and no `eid2`. Nothing in these frames says which key was pressed or which direction the cover is moving; a client can only see that a channel started or stopped.

**`GET /zapi/smartfront/id`**
```json
{"btfu":"0,0,1000,1000,8501,8602,4501,4602","sw":"01.01.08","hw":"01.00.00","sys":"ZEPTRION","sid":"1","type":"920-3302.36.ZU"}
```
`btfu` describes the key functions; see section 6.

**`GET /zapi/smartfront/sensors`**: [OBS] the path is **plural**. The PDF's `/zapi/smartfront/sensor` returns 404.
```json
{"temp":"35.44C","lux":"none","hum":"none"}
```
- Values are strings with units; `"none"` means the sensor isn't present.
- [OBS] Every front tested reports `temp`. [PDF] The temperature is affected by how the device is installed. [OBS] Readings around 35 °C suggest it measures the module's own heat.

**`GET|POST /zapi/smartfront/led`**
```json
[{"id":1,"on":false,"rgb":"#000000","effect":"#fffff","bg":"#000020"}, …]
```
- [OBS] The field is named `effect`; the PDF says `effects`.
- [PDF] Only `bg` (background colour) may be changed. `on`, `rgb` and `effect` are managed by the device itself.
- Set: `POST` a JSON array, e.g. `[{"id":2,"bg":"#220000"}]`.
- [OBS] `bg` accepts any `#rrggbb` value, set per LED. The Feller app offers far less: nine colours, four brightness levels, and only one colour for all Smartbuttons and one for all keys of a front. A client can therefore set every LED individually, in any colour and brightness.

**Smartbutton programming** (`/zapi/smartbt/prgm|prgn|prgs`): [PDF] programs a key to send HTTP requests. [OBS] `GET /zapi/smartbt/prgm` returns `{"on":false,"ntm":60}` on most fronts, but **404 on front type `920-3305.36.ZZ`**, so probe before use. The PDF also writes the path once as `zapi/smartfront/prgn`; [OBS] `/zapi/smartfront/prgm` is 404 on both front types tested (2026-11-20), so `/zapi/smartbt` is the path that works.

Programming sequence [PDF]: `POST prgm` `{"on":true,"ntm":<s>}` (the Smartbuttons blink) → `GET prgn` answers `{"prg":true}` once one is pressed (`false` after `ntm` s) → `POST prgs` with a JSON array of requests (`req`, `loc`, `pth`, `bdy`, optional `typ`, `hdr`, `prt`) → `POST prgm` `{"on":false}`. The whole `prgs` request, **HTTP header included, must not exceed 730 bytes**, so a client should send minimal headers. An attribute equal to the previous element's may be left out and is then inherited. Not yet verified on our hardware (it overwrites a Smartbutton's programme).

### 4.9 Other endpoints (not used by this library)
| Endpoint | Purpose |
|---|---|
| `/zrap/sys` | `POST cmd=reboot` / `factory-default` / `network-default`. **Destructive.** |
| `/zrap/net`, `/zrap/netscan` | Wi-Fi provisioning (see the warning in 4.7) |
| `/zrap/loc` | free-form location string |
| `/zrap/date`, `/zrap/ntp` | clock |
| `/zrap/scheduler` | on-device timers |

## 5. WebSocket `ws://<host>/zrap/ws` [OBS]

**Undocumented by Feller.**
- No sub-protocol and no authentication. The server sends JSON text frames; no client messages are needed.
- Several clients can be connected at the same time, and each receives every frame. Two parallel connections were tested.
- No frames were seen while idle for 150 s, so a client can't use silence to detect a dead connection.
- **The device does not answer WebSocket pings.** A client heartbeat (e.g. aiohttp `heartbeat=`) makes the client close the connection after the first unanswered ping. Check liveness with a cheap HTTP request instead (`/zrap/rssi`). A WebSocket can also stay open while the device stops sending frames; reading all channels after a command and while idle reveals it (a value changed, no frame arrived).
- Latency observed: a `chctrl` POST takes about 30 ms, and the matching `eid1` arrives 30–50 ms after the POST returns. The same change via `chnotify` arrives after about 140 ms.

### 5.1 `eid1`: channel value changed
```json
{"eid1":{"ch":1,"val":100}}
```
- Lights: 0 / 100. Dimmers [OBS]: 100 at any lit level (see 4.3); no frames while a dimmer is being dimmed.
- **Covers: 100 = motor started, 0 = motor stopped.** This happens when a command arrives, when a wall key is pressed, and when the motor stops by itself at its end position.
- The direction is **not** included. It has to come from the command sent or from the key that was pressed (section 6).
- [OBS] On the 3340-4-B a change now and then arrives without its `eid1` frame. Reading `chscan` once shortly after the last pushed change (about 1.5 s) finds it.

### 5.2 `eid2`: key state
```json
{"eid2":{"bta":"......P.."}}
```
- 9 characters: `P` = pressed, `.` = not pressed.
- When the key is released, a frame with all dots follows.
- [OBS] Exactly one frame on press and one on release, also for a long press: a Smartbutton held for 3.5 s sent nothing in between. The hold time is the gap between the two frames.
- Position *i* (0-based) is key *i+1*. The meaning of position 9 is unknown.
- [OBS] Now and then a press arrives without its `eid2` frames, more often for the first press after a longer pause, although the key did act (its `eid1` arrives).
- [OBS] A second press that follows the first very quickly is not reported at all; the presses of a double press that are reported lie up to about 0.9 s apart (release to next press).
- [OBS] While Smartbutton programming is on (`prgm`), the pressed Smartbutton is still reported by `eid2`, so a client learns which key it programmed.

### 5.3 Typical sequence for a wall press
```
eid2 bta ".......P."   press key 8
eid2 bta "........."   release (~0.1–0.3 s later)
eid1 ch1 val 100        resulting state change
```
A Smartbutton press produces `eid2` on the device that was pressed, and `eid1` on whatever device its programmed request targets, which may be a different device.

### 5.4 Covers in practice [OBS]

Measured on one shade (3340-2-B, 01.08.28), 2026-11-20:

- **Full travel:** 35.8 s down, 36.7 s up (from the command until `val` 0). The motor runs about 1 s longer than the distance needs: from 8 s below the top, `open` took 9.3 s.
- **At an end stop, a command towards it is ignored:** `open` on a fully open blind sends no `eid1` at all.
- **Timed commands are exact:** `move_close_8000` gave `val` 100 → 0 after 8.0 s.
- **Scenes** store the end stop the blind came from plus the net motor time from there. A recall:
  - **from that end stop:** one run for the net time (stored after 8.0 s down from the top → a recall from the top ran 8.0 s down). The motor started about 0.7 s after the command;
  - **from anywhere else:** a running motor is stopped first (`val` 0). Then it runs to the stored end stop (`val` 100 … `val` 0), and **about 0.5 s later** runs back for the net time (`val` 100 … `val` 0). That's two separate runs.

## 6. Key functions (`btfu`) [HEUR]

`btfu` from `/zapi/smartfront/id` is a list of 8 comma-separated codes, one for each key 1–8 (key *k* = `bta` position *k−1*).

| Code | Meaning |
|---|---|
| `0` | key unused |
| `1000` | Smartbutton: sends its programmed HTTP request(s) |
| `XYZZ` | local channel function. **X** = channel bitmask (8 = ch1, 4 = ch2; presumably 2 = ch3, 1 = ch4). **Y** = direction: 5 = up/on, 6 = down/off. **ZZ** = unknown (01 for up/on, 02 for down/off in all samples). |

Observed layouts:

| Device | `btfu` | Keys |
|---|---|---|
| 2× light | `0,0,1000,1000,8501,8602,4501,4602` | 3–4 Smartbutton, 5/6 ch1 on/off, 7/8 ch2 on/off |
| 1× cover | `0,0,1000,1000,0,0,8501,8602` | 3–4 Smartbutton, 7/8 ch1 up/down |
| 2× cover | `0,0,1000,1000,8501,8602,4501,4602` | 3–4 Smartbutton, 5/6 ch1 up/down, 7/8 ch2 up/down |

Behaviour observed on covers: pressing the opposite direction while the motor runs **stops** it, and pressing the same direction again starts moving.

Treat unknown codes as raw key events. Without a Smartfront, wall-key direction is unknown.

## 7. Security notes

- The local API has no authentication: anyone on the network can control the devices and rename channels.
- Never fetch `/zrap/net` (it can contain the Wi-Fi password); never call `/zrap/sys`.
