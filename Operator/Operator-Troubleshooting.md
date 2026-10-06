🇬🇧 **English**  ·  [🇺🇦 Українською](Operator-Troubleshooting-UA)

# Troubleshooting (operator)

> **For:** Operator · **Where:** the HUD status log (top-left **CLICK** button) and **Settings › General** (Налаштування › Загальне)

Start here when something does not work. Find the symptom, try the steps in order, and only then call an
admin. Two tools help with almost everything: the **status log** and **Fix app state**.

![HUD with the status log open](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/hud-logs.png)

## The status log

The small button at the top left of the HUD (labelled **CLICK / To see Logs** in the screenshot) opens the
**STATUS LOG** (ЖУРНАЛ СТАНУ). When a serious message arrives (Error or worse) the button highlights it; if more
arrive before you look, it shows a counter such as **(+2)**. Clicking it opens the full log and clears the
highlight.

| Control | What it does |
|---|---|
| Severity filter (**All**, **INFO+**, **NOTICE+**, **WARNING+**, **ERROR+**, …) | Shows only messages of that level and more severe. |
| **BRIDGE** (МІСТ) | Also show the MAVLink bridge process log lines. Off by default; turn it on only when asked to. Lines are collected only from the moment you turn it on. |
| **CLEAR** (ОЧИСТИТИ) | Empties the log. |
| **×** | Closes the log. |

Each line has a time, a severity and the text. Messages come from the vehicle's flight controller, from the
app itself and (with BRIDGE on) from the bridge. Severities, most urgent first:

| Severity | Meaning for you |
|---|---|
| **EMERGENCY**, **ALERT**, **CRITICAL** | Stop and deal with it now; tell the admin. |
| **ERROR** | Something failed. Note the time and text. |
| **WARNING** | Something is not right but may recover by itself (for example a stream reconnecting). |
| **NOTICE**, **INFO** | Normal events. |
| **DEBUG** | Developer detail; hidden unless the filter is **All**. |

When you report a problem, give the time and the exact text of the message.

## Fix app state

![General settings, Connection health](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-general.png)

**Settings › General › Connection health** (Стан з’єднань) shows the app's helper services. **Fix app state**
(Відновити стан застосунку) restarts all of them and reconnects; streams pause for a few seconds. It is safe to
use and is the first step for frozen video, telemetry, talkback or recording. See [General](Operator-General).

## No video, or the stream is stuck connecting

Each video window has a status badge with the stream name:

| Badge | Meaning | What to do |
|---|---|---|
| **CONNECTING** (ПІДКЛЮЧЕННЯ) | The app is starting or reconnecting the stream. | Wait a few seconds. |
| **NO LINK** (НЕМАЄ ЗВ'ЯЗКУ) | The camera does not answer. The app restarts the stream by itself as soon as the camera answers again, so the restart button is hidden. | Check the network (below). |
| **CHECK DETAILS** (ДИВ. ДЕТАЛІ) | The stream failed. | Click the badge to expand it, then press the window's restart button. |
| **OFF** | The stream is disabled or hidden. | Turn it on (see [Video](Operator-Video)). |

If it stays on CONNECTING or NO LINK:

1. Open **Settings › WireGuard** and check the tunnel is **Active** with a recent **Last data received**.
2. Open **Settings › Starlink** and check the link is not **Offline**.
3. Open **Settings › Network › Devices** and look at the camera: **Seen … ago** means it answers,
   **Unreachable** means it does not. See [Network](Operator-Network).
4. Press **Fix app state**.

## Video but no sound

1. Check the audio button on the video window: green is on, red is off. Click it to switch.
2. **Enable audio** in General is only for the app's warning tones, not for camera sound.
3. If the button is on and there is still no sound, the stream's audio may be turned off in its stream settings
   (admin section). Ask an admin.

## Joystick not responding, or "Needs calibration"

- On **Settings › Input** (Керування) the controller card shows **Needs calibration** (Потребує калібрування)
  and "The sticks aren’t calibrated yet — the vehicle won’t respond to them until you do." Press
  **Recalibrate** (Перекалібрувати) and follow the steps. See [Driving](Operator-Driving).
- If the joystick works only while the app window is in front: whether input keeps working in the background
  (**Input active in background**) is an admin setting.
- If nothing reaches the UGV while a settings page is open, turn on **Input active in menu** in General.
- Check the HUD **LINK** block: with the link down the controls are locked.

## Flight controller not connected (LINK)

The HUD **LINK** block shows the link to the flight controller:

| LINK | Meaning |
|---|---|
| **CONNECTED** (ПІД'ЄДНАНО) | Telemetry is arriving. |
| **DEGRADED** (НЕ ВІДПОВІДАЄ), with a countdown | Short loss; you are still driving but the link is unstable. |
| **DISCONNECTED** (ВІДКЛЮЧЕНО) | No link. The controls are locked and ARM shows that a link is required. |

What to do:

1. **Settings › Network › Connections**: the connection to the vehicle should be **Running**. **Waiting** means
   it is open but nothing arrives; **Stopped** means press **Start**.
2. Check the WireGuard tunnel and Starlink as for video.
3. **Settings › General › Connection health**: the **Flight controller (MAVLink)** row should be **Connected**.
   If not, press **Fix app state**.

## Map not loading, or GPS shows SPOOFED

- Grey map or **Loading map**: new map tiles need internet; areas you viewed before load from the tile cache.
- **No GPS data** under the map: no fix from the selected source. Try another source with the map's GPS source
  button (**BEST** / **UGV** / **STARLINK**).
- **SPOOFED** (ПІДРОБЛЕНО) in the HUD GPS block: one GPS source jumps impossibly fast or disagrees with the
  other. Keep the map on **BEST** (it prefers Starlink and ignores suspect jumps) and compare **UGV** and
  **STARLINK** to see which one is wrong. Tell the admin.

See [Map](Operator-Map).

## Cameras not found in Devices

1. Cameras on the UGV side are reached through the tunnel. If the WireGuard tunnel is **Off**, open
   **Settings › WireGuard** and press **Activate**.
2. Wait. When the tunnel comes up the app searches the network again by itself (if **Sweep automatically** is
   on, which is the default): allow about 15 s plus the sweep time. The line under the filters shows the last
   run.
3. Still nothing: an admin can run a manual sweep.

## "Firewall repair declined" at start

At start the app checks the Windows Firewall rules it needs ("Checking Windows Firewall permissions…") and, if
some are missing, Windows asks for administrator approval. If the request is declined, the start screen shows
**Firewall repair declined — some network features may be unavailable.** (Відновлення брандмауера відхилено —
деякі мережеві функції можуть бути недоступні.) and **Settings › Network › Overview** lists it under **Needs
attention**. Camera discovery and other network features may then fail.

Restart the app and approve the Windows prompt, or ask an admin to press **Repair** (Виправити) on the
Overview.

## App slow to start or close

Turn on **Short intro** (Скорочена заставка) in **Settings › General** to skip the start and exit animations.
The setting is saved on this computer.

## Common problems

| Symptom | What to do |
|---|---|
| Any helper stuck (video, telemetry, talkback, recording) | **Fix app state** in General. |
| Stream on **NO LINK** | Tunnel, Starlink, then Devices; the stream restarts by itself when the camera answers. |
| Stream on **CHECK DETAILS** | Restart the stream from its window. |
| No camera sound | Window audio button green; otherwise ask an admin. |
| UGV ignores the sticks | Recalibrate on **Settings › Input**; check **LINK**. |
| **LINK: DISCONNECTED** | Connections tab, tunnel, Starlink, then **Fix app state**. |
| **SPOOFED** | Map on **BEST**; compare UGV and STARLINK. |
| No cameras in Devices | Activate the tunnel and wait for the automatic sweep. |
| Firewall warning at start | Restart and approve the Windows prompt. |
| Need to report a problem | Open the status log and note time, severity and text. |
