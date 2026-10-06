🇬🇧 **English**  ·  [🇺🇦 Українською](Operator-Video-UA)

# Video

> **For:** Operator · **Where:** stream windows on the HUD; **Settings › Streaming (Налаштування › Стрімінг)**

The vehicle's cameras play in stream windows on the HUD: one main window that fills the screen, plus smaller
substream windows. Each window has a state badge and a few buttons. Which cameras exist is set up by an
engineer; you turn them on and off and switch quality.

![HUD with a stream](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/hud.png)

## Read the stream badge

The pill at the top of a stream window is the stream state badge. Collapsed it shows:

- a dot: green when the stream is online, red when it has a problem, grey when it is off;
- the camera name and its number chip;
- while online: the **transport** (**RTSP**, **WebRTC**, **SRT** or **UDP**) and the ping in ms, coloured
  green / amber / red by network health;
- while not online: a short tag instead of the ping (see the table below).

Click the badge to expand it. The expanded view adds the state word, a trend arrow (improving, stable,
degrading) and the frame rate, which turns orange when frames are dropping. Click again to collapse.

The rim colour of the badge summarises everything: green/amber/red when online (by network quality), yellow
while connecting, red for a problem, grey when you turned it off.

| State word (expanded) | Tag (collapsed) | What it means | What to do |
|---|---|---|---|
| **Online (Онлайн)** | transport + ms | Video is flowing | – |
| **Starting… (Запуск…)**, **Connecting… (Підключення…)**, **Reconnecting… (Перепідключення…)** | **CONNECTING (ПІДКЛЮЧЕННЯ)** | The app is (re)connecting by itself | Wait a few seconds |
| **Unreachable (Недоступний)** | **NO LINK (НЕМАЄ ЗВ'ЯЗКУ)** | The camera does not answer | Check the link. The app restarts the stream by itself as soon as the camera answers again |
| **Failed — Click Restart (Збій — натисніть «Перезапустити»)**, or a specific reason | **CHECK DETAILS (ДИВ. ДЕТАЛІ)** | The stream stopped with an error | Expand the badge to read the reason, then press restart |
| **Idle (Очікування)** | **IDLE** | Enabled but not started yet | – |
| **Stopped (Зупинено)** | **OFF (ВИМК)** | Turned off, hidden or detached | Turn it on in Settings › Streaming |

WebRTC streams can carry sound (Opus). SRT streams are video only.

## Stream window buttons

The buttons sit on the right edge of the window. Some only appear when the camera supports them or when an
engineer has granted them for that camera.

| Button | What it does | When it is there |
|---|---|---|
| **HD / SD** | Switches between the main (HD) and the backup (SD) stream of the camera. The label shows the one you are on. After a click it is briefly locked to avoid double switches. | Only when both URLs are set up |
| Restart (circular arrow) | Restarts this stream. | Hidden while the camera is **Unreachable**: the app restarts it by itself when the camera returns |
| Silhouette | Draws the vehicle outline over this camera; green when on. Per camera. | Always |
| Sound | Turns this stream's sound on or off. Always starts muted. | Granted by an engineer |
| Microphone (talkback) | Talks through the camera's speaker. Depending on setup you press once to start and again to stop, or hold while talking. Dimmed while the camera link for talkback is not ready. | Granted by an engineer |
| **Max Quality (Макс. якість)** / **Standart quality (Стандартна якість)** | Switches the camera between its high and standard encoder preset. The label shows the preset that is active now. | Granted by an engineer |
| Day / Night | Locks the camera to colour (day) or black & white (night). The highlighted button is what the camera reports. | Granted by an engineer |
| Camera reboot | Reboots the camera. Video drops for about 30 s. Locked for a while after a press. | Granted by an engineer |

Day/Night and camera reboot are disabled while the camera is unreachable. HD/SD and restart stay available, so
you can still try to get the picture back.

## Main window and substreams

- The main stream fills the screen. Clicking the mini map maximizes the map instead; click it again to bring
  the stream back. See [Map](Operator-Map).
- The switches in the HUD right panel show or hide the small substream windows, one switch per camera.
  **Substreams shown (Показано сабстрімів): N/M** tells you how many are open; when it says the limit is
  reached, hide one before showing another. The limit is set by an engineer.

## Turn streams on or off

![Settings, Streaming](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-streaming.png)

**Settings › Streaming (Стрімінг)** lists every camera the engineer set up: "Streams are set up by an admin. You
can turn each one on or off."

| Control | What it does |
|---|---|
| Summary pill | "N streams · N on" (**стрімів · увімк**). |
| **On (Увімк)** switch on each card | Turns that stream on or off. |
| **Disable all (Вимкнути всі)** | Turns off every stream that is on. Shows the count, e.g. **Disable all (2)**. |
| Card header | Number chip, name, a protocol · codec badge (e.g. **TCP · H265**) and a health badge (ping, **NO DATA (НЕМАЄ ДАНИХ)** or **OFF (ВИМК)**). |
| Click the card header | Opens or folds the card. |

![Stream card, operator view](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-streaming-card.png)

An open card shows the **SOURCE (ДЖЕРЕЛО)** section: **Stream name (Назва стріму)**, **Protocol (Протокол)**,
**Codec (Кодек)**, the main URL and the backup URL used by **SD**. Leave these as they are unless your engineer
asks you to change them. Transport tuning, buffers, health monitor, quality presets and the per-camera grants
(sound, talkback, quality switch, day/night, reboot) are admin-only; see [Streams (engineer)](Engineer-Streams).

![No streams set up](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-streaming-empty.png)

If no camera is set up yet you see **No streams set up (Стрімів не налаштовано)**. Cameras are added by an
admin. **See cameras on the network › (Переглянути камери в мережі ›)** opens the Network page so you can check
whether the cameras are reachable ([Network](Operator-Network)).

## Record

The record block in the HUD top bar records through the built-in recorder (OBS).

| Label | Meaning |
|---|---|
| **READY (ГОТОВО)** | Click to start recording. |
| **REC (ЗАПИС)** | Recording. Click to stop. |
| **BUSY (ЗАЙНЯТО)** | Starting or stopping; clicks are ignored until it finishes. |
| **DISCONNECTED** | The recorder is not running; the button does nothing. |

Recordings go to the folder shown in **Settings › General › Video recording (Відеозапис)**; **Open folder
(Відкрити теку)** opens it ([General](Operator-General)). A recording that is still running is stopped when
you exit the app.

## Common problems

| Symptom | What to do |
|---|---|
| Badge shows **CONNECTING** for a long time | Check the LINK block on the HUD and [Network](Operator-Network). Try **HD/SD** to switch to the lighter stream. |
| **NO LINK** / Unreachable | The camera does not answer. Check the link; the stream restarts by itself when the camera is back. Do not keep pressing buttons. |
| **CHECK DETAILS** / Failed | Expand the badge, read the reason, press restart. Tell your engineer if it repeats. |
| Picture freezes, fps turns orange | Frames are dropping. Switch to **SD**. |
| Ping is amber or red | The network is degraded. Switch to **SD** or reduce the number of open substreams. |
| No HD/SD button | The camera has only one stream set up. |
| No sound | Press the sound button; it always starts muted. Only WebRTC streams carry sound. No sound button means it was not granted for this camera. |
| A stream is missing on the HUD | Turn it on in **Settings › Streaming**, or switch its substream on in the HUD right panel. |
| Record button does nothing | It shows **DISCONNECTED**: check **Settings › General** connection health. |
