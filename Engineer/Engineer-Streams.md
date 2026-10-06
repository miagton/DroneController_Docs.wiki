🇬🇧 **English**  ·  [🇺🇦 Українською](Engineer-Streams-UA)

# Streams and transports

> **For:** Engineer (admin) · **Where:** Settings › Streaming (Стрімінг)

The Streaming panel is where you add cameras, pick how each one reaches the laptop, decide which controls the operator gets on each video window, and tune buffering and recovery. The app works with any RTSP, SRT, WebRTC (WHEP) or HTTP source; it does not require a particular relay.

![Streaming panel, admin view](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-streaming.png)

## Panel layout

| Control | What it does | Default / range |
|---|---|---|
| Stream counter | Shows how many streams exist and how many are on, or "· all off". | |
| **Global tuning (Глобальний тюнінг)** | Shows the global tuning card (see [Tune recovery for all streams](#tune-recovery-for-all-streams)). | Off |
| **Max substreams (Максимум саб стрімів)** | Maximum number of secondary video windows. | 3 |
| **Disable all (Вимкнути всі)** | Turns every stream off. | |
| **+ Add stream (+ Додати стрім)** | Adds an empty stream card. | |

Each stream is a collapsible card. The header shows the index chip (**IDX n (ІНД n)**), a state dot, the name, a **protocol · codec** badge, a health badge, the **On (Увімк)** toggle and the red remove button.

## Add a camera stream

You can add a stream in two ways.

**By URL.** Click **+ Add stream (+ Додати стрім)**, expand the new card and fill in the **SOURCE (ДЖЕРЕЛО)** zone (see [Stream card fields](#stream-card-fields)). Turn **On (Увімк)** when ready.

**From a discovered camera.** When no streams exist the panel says "No streams set up" and offers **Find cameras in Networking › (Знайти камери в розділі «Мережа» ›)**.

![Streaming panel with no streams](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-streaming-empty.png)

1. Open **Network › Devices (Мережа › Пристрої)** and expand an ONVIF camera row.
2. Click **Add as stream (Додати як стрім)**, enter **Camera user (Користувач камери)** and **Password (Пароль)**, then **Find streams (Знайти стріми)**.
3. The app reads the camera's media profiles (Main and Sub). Enter a **Stream name (Назва стріму)** and click **Create stream (Створити стрім)**.
4. The stream is created **disabled**. Open it in Streaming settings and turn it on.

The camera login is written only into the new stream's URLs. See [Engineer-Networking](Engineer-Networking#devices-tab) for the Devices tab.

## Stream card fields

![Expanded stream card](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-streaming-card.png)

### SOURCE (ДЖЕРЕЛО)

This zone is visible to everyone.

| Setting | What it does | Default / range |
|---|---|---|
| **STREAM NAME (НАЗВА СТРІМУ)** | Name shown on the card and the video window. | |
| **PROTOCOL (ПРОТОКОЛ)** | RTSP transport: TCP or UDP. Applies only to `rtsp://` URLs. | TCP / UDP |
| **CODEC (КОДЕК)** | Video codec the pipeline is built for (see [Codecs](#codecs)). | Default, H264, H265, H264_Software, H265_Software, MPEG4, MPEG2, MJPEG |
| **URL** | Main stream address. Its form decides the transport (see [Choose a transport](#choose-a-transport)). | |
| **SECONDARY URL (ДРУГИЙ URL) — fallback (запасний)** | Second address, usually the camera's sub (SD) stream. The **HD / SD** button on the video window switches between the two URLs. Empty means no second stream. | Empty |

### GRANT TO OPERATOR (ДОЗВОЛИТИ ОПЕРАТОРУ)

Admin only. Each checkbox decides whether a control exists on this stream's video window.

| Grant | Window control |
|---|---|
| **Sound (Звук)** | Speaker (camera audio) button. |
| **Microphone (Мікрофон)** | Talkback (push-to-talk) button. Off by default. |
| **Day / Night (День / Ніч)** | Day/night switch for the camera. |
| **Restart (Перезапуск)** | Camera reboot button (two taps to confirm). Separate from day/night because a reboot drops the video. |

### TRANSPORT & BUFFERS (ТРАНСПОРТ І БУФЕРИ)

Admin only. Every numeric field shows the value in effect; leaving it at the shown default means "no override".

| Setting | What it does | Default / range |
|---|---|---|
| **PROFILE (ПРОФІЛЬ)** | Pipeline build pinned for this camera. `Default (active)` uses the app's current build (v14). `v16 (jump-to-live)` drops the backlog after a stall and jumps to live. `v17 (hybrid drop)` behaves like v14 and jumps to live only after a detected post-stall backlog. Profiles apply to RTSP over TCP; UDP, SRT, WebRTC and MPEG-family codecs use their own builders. | Default (active), v11, v12, v13, v14, v16, v17 |
| **Auto-jitter (Авто-джитер)** | Native code resizes the jitter buffer live. While on, **Jitter buffer (ms)** is locked. | Off |
| **Tracking (Трекінг)** | Object-tracking overlay on this feed. | Off |
| **go2rtc** | Routes the video through the local go2rtc relay instead of connecting to the camera directly, so one camera session feeds all consumers. | |
| **Jitter buffer (ms) (Буфер джитера (мс))** | Jitter buffer latency override. For SRT this sets the receiver latency. | Recommended value for the URL |
| **Shock absorb (MiB) (Амортизація (МіБ))** | Pre-decode queue size. | 64 |
| **TCP timeout (s)** | RTSP control-channel timeout. | 20 |
| **UDP timeout (s) (Тайм-аут UDP (с))** | UDP data timeout. | 5 |
| **Post-decode buf (Буфер після декодування)** | Post-decode queue depth in frames. | 2 |
| **Post-decode max (ms)** | Post-decode queue time cap. | 100 |
| **Appsink buffer (Буфер appsink)** | Frames held at the hand-off to the app. | 1 |

### STATE MONITOR (МОНІТОР СТАНУ)

| Control | What it does |
|---|---|
| Sparkline | Live RTT. Bar colour is the health level; the white tick is the playout buffer. |
| **TALKBACK SOURCE OVERRIDE (ПЕРЕВИЗНАЧЕННЯ ДЖЕРЕЛА ЗВОРОТНОГО ЗВ'ЯЗКУ)** | go2rtc talkback source used verbatim (for example `isapi://`, `onvif://`, or `rtsp://` with `#backchannel`). Empty: candidates are derived from the video URL. |
| **CAMERA CONTROL URL (URL КЕРУВАННЯ КАМЕРОЮ)** | Where camera control goes, in the form `http://user:pass@camera-ip[:port]` (the camera, not the relay). Empty: derived from the stream URL. Set it whenever the video comes through a relay. |
| **RELAY API (SRTGW) (API РЕЛЕЯ (SRTGW))** | Optional. See [Relay API (optional)](#relay-api-optional). |
| **Sync (Синхр.)** | Asks the relay which camera is behind this stream and fills the camera control URL (and an empty talkback source). Needs **RELAY API**. |
| **RECOVERY (ВІДНОВЛЕННЯ)** › **Reboot (Перезавантажити)** | Reboots the camera. Tap twice to confirm ("Tap Reboot again to confirm"). |
| **Info (Інфо)** | Queries ONVIF device information (model, firmware, serial). |
| **Debug (Налагодження)** | Records a 10 s per-frame latency capture to `latency_<stream>_<stamp>.csv` next to `Player.log`. |
| **DAY / NIGHT (ДЕНЬ / НІЧ)** › **Day / Night / Auto (День / Ніч / Авто)** | Forces day (IR-cut on), night (IR-cut off), or hands control back to the camera. |

Camera control speaks ONVIF, Dahua CGI and Uniview LAPI.

### QUALITY PRESETS (ПРЕСЕТИ ЯКОСТІ)

High and Mid presets, each a Main and Sub encoder setting (resolution, codec, rate control VBR/CBR, bitrate, FPS, GOV, quality). The option lists come from a live ONVIF query of the camera. **Preset switching (Перемикання пресетів)** lets the operator switch the camera between High and Mid at runtime. **CAPTURE MODE (РЕЖИМ ЗАХОПЛЕННЯ)** appears for Uniview cameras only.

A preset rewrites the camera's own encoder settings, so every other client of that camera (including any RTSP viewer) gets the change too.

## Choose a transport

There is no transport selector: the URL decides. The video window badge shows the transport in use.

| Transport | URL form | Audio | Notes |
|---|---|---|---|
| RTSP over TCP (badge `RTSP`) | `rtsp://user:pass@host:port/path`, **PROTOCOL** = TCP | Yes | Uses the pinned **PROFILE**. On a lossy link TCP can stall while it replays the backlog. |
| RTSP over UDP (badge `RTSP/UDP`) | `rtsp://…`, **PROTOCOL** = UDP | Yes | Simple UDP pipeline; lost packets are dropped and the picture recovers at the next keyframe. **PROFILE** is ignored. |
| SRT (badge `SRT`) | `srt://host:port`, with `streamid` and `passphrase` in the URL query | No (video only) | MPEG-TS carrying H.264 or H.265. The configured codec must match the sender: a wrong codec shows as connecting with no frames, not as an error. Adaptive SRT latency is on by default. The effective latency is the larger of the sender's and the receiver's. |
| WebRTC (badge `WebRTC`) | `http(s)://host:port/<path>/whep` | Opus only | WHEP client. The offer is pinned to the configured codec (H.264 or H.265), so a mismatch fails at signalling. The server must offer Opus audio; G.711 is not accepted, and a relay serving G.711 must transcode it. With audio off the audio track is discarded. |
| HTTP (badge `HTTP`) | Any other `http(s)://` URL (MJPEG, MP4, TS, HLS) | No (video only in the app) | Played through playbin with software decoding. |
| UDP (badge `UDP`) | A bare port number, for example `5600` | No | Raw RTP H.264/H.265 pushed to that port on the laptop. |

## Codecs

| Codec | Use |
|---|---|
| **Default**, **H264**, **H265** | Hardware decoding when the GPU provides it, software otherwise. |
| **H264_Software**, **H265_Software** | Forces software decoding. Use it when the hardware decoder exists but produces corrupted frames. |
| **MPEG4**, **MPEG2**, **MJPEG** | Software decode only. Over SRT these fall back to the HTTP-style player. |

For RTSP, if the camera advertises a different codec than configured, recovery switches the stream to the advertised codec automatically. SRT has no such detection, so set the codec correctly.

## Tune recovery for all streams

Turn on **Global tuning (Глобальний тюнінг)** to show **Global stream tuning (Глобальний тюнінг стрімів)**. Values apply to every stream immediately. An empty field means the default; an out-of-range value is not applied and the last valid value stays in force. The header counts how many values differ from defaults, and **Reset to defaults (Скинути до типових)** restores them all.

![Global stream tuning](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-streaming-tuning.png)

| Setting | What it does | Default / range |
|---|---|---|
| Watchdog stall | Time without frames before a stream counts as stalled. | 3.5 s; 1.5–8 s |
| Recovery / first frame | Time allowed for the first frame after a (re)start. | 8 s; 4–25 s |
| Auto-retry failed after | Delay before a failed stream is retried automatically. | 15 s; 5–120 s |
| RTT impaired | RTT above which health shows as impaired. | 200 ms; 150–800 ms |
| Late packets impaired | Late packets per window that mark the stream impaired. | 3; 1–20 |
| Orphan-state sweep | Interval for clearing stale stream state. | 20 s; 5–60 s |
| Auto-restart cooldown | Minimum gap between automatic restarts. | 6 s; 2–30 s |
| Sustained online reset | Healthy time after which the restart counters reset. | 10 s; 3–30 s |
| Talkback idle-hold | How long an idle talkback session is kept open. | 300 s; 30–3600 s |

## Relay API (optional)

**RELAY API (SRTGW)** is only for an srtgw relay console, for example `http://relay-ip` or `http://admin:PASSWORD@relay-ip`. Leave it empty for any other source: with it empty the app makes no relay calls at all. When set, the app:

- tells the relay which camera is the main one, so the relay can give it the shared uplink budget (re-sent every 60 s);
- sends loss and RTT feedback to the relay;
- checks relay readiness for faster reconnects;
- answers **Sync (Синхр.)** by filling the camera control URL from the relay.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| SRT stream stays "connecting" with no frames | The configured codec does not match the sender, or the listener is down (the SRT source keeps redialling without an error). | Set **CODEC** to what the sender encodes; check the sender is listening. |
| WebRTC stream fails at connect | Codec mismatch ("codecs not supported by client"), or the server offers G.711 audio. | Match **CODEC**; make the server offer Opus, or turn **Sound** off. |
| No sound on an SRT, HTTP or UDP stream | These transports are video only in the app. | Use RTSP or WebRTC (Opus) when audio is needed. |
| RTSP stream lags further and further behind on a bad link | RTSP over TCP replays the backlog after a stall. | Try **PROTOCOL** = UDP, or **PROFILE** `v16 (jump-to-live)` or `v17 (hybrid drop)`. |
| Corrupted or green picture | Hardware decoder misbehaving. | Pick **H264_Software** or **H265_Software**. |
| Day/night, reboot or presets do nothing on a relayed stream | Camera control is derived from the stream URL, which points at the relay. | Fill **CAMERA CONTROL URL** with the camera's own address, or use **Sync** if the relay is srtgw. |
| Stream shows "Unsupported codec" and stops recovering | The camera streams a codec the app has no pipeline for. | Change the camera's encoder to H.264 or H.265. |
| Status card says "No camera host in stream URL" | The URL has no host to derive camera control from (for example a bare port). | Fill **CAMERA CONTROL URL**. |

See also [Operator-Video](Operator-Video) and [Engineer-Troubleshooting](Engineer-Troubleshooting).
