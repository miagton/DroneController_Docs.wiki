🇬🇧 **English**  ·  [🇺🇦 Українською](Engineer-Troubleshooting-UA)

# Troubleshooting (engineer)

> **For:** Engineer (admin) · **Where:** Settings › General › Connection health (Загальне › Стан з’єднань), Settings › Admin (Адмін), and the HUD status log

Use this page when something stops working in the field. It covers the health table and **Fix app state**, what happens at start-up, where the logs are, and the failures seen most often. For the operator checklist, see [Operator-Troubleshooting](Operator-Troubleshooting).

![General settings with Connection health](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-general.png)

## Connection health and Fix app state

The **Connection health (Стан з’єднань)** card in General lists the helper processes the app depends on. The header shows `N ok · N need attention`. Columns: **Service (Служба)**, **Link (Зв’язок)**, **Data (Дані)**, **Process (Процес)**.

| Row | Endpoint | What "linked" means |
|---|---|---|
| **Flight controller (MAVLink)** | Local UDP pair between the app and the MAVLink bridge (default `9000 → 9001`) | The bridge process finished its handshake with the app (Data: **Ready**). This shows the bridge is up; it does not prove the FC is talking. |
| **Starlink relay** | Local UDP (default `9002`) | The relay process is running. Data shows **Receiving** or **No data (Немає даних)**. No data means the dish isn't answering. |
| **Talkback (go2rtc) (Зворотний зв’язок (go2rtc))** | Loopback API port | The app can reach the go2rtc API (Data: **Runtime up**). |
| **Recording (OBS) (Запис (OBS))** | TCP WebSocket port | The app is connected to OBS (Data: Connected / Recording / Busy). |
| **WireGuard tunnel (Тунель WireGuard)** | — | Status only. Shows "no tunnel selected" when none is chosen. |

**Automatic healing.** Each of the four helper processes has its own heal loop, and the loops run in parallel. While a helper is starting, its loop relaunches it quickly if it is dead, and gives it a per-module start-up budget if it is still connecting. Once the helper has linked, the loop watches it and relaunches it after a short debounce if the link drops. The debounce absorbs brief flaps. The Starlink relay is relaunched only if its process dies, never just because no data flows.

**Fix app state (Відновити стан застосунку)** force-recovers every helper, even one that reports connected, because a connected-looking helper can still be wedged. Each recovery kills the process, re-checks its ports, reconfigures it, relaunches it and waits for the link. Streams pause for a few seconds. The button reads **Fixing… (Виправлення…)** while it runs. WireGuard is never touched: manage tunnels in the WireGuard panel.

## Start-up: firewall and port preflight

Every start runs a fixed sequence of stages. Each stage's duration is written to the log as `Stage '<name>' took N ms.`. A stage that takes 500 ms or more is logged as a warning ("main thread was blocked this long"), which pinpoints a slow cold start on a weak laptop. If a stage fails, the start-up overlay shows the error and the app continues in a degraded mode.

**Windows Firewall preflight.** If you press Cancel on the Windows "Security Alert" for one of the app's helpers, Windows writes a permanent Block rule for it. That silently kills the feature, often all FC communication. At each start the app first audits the firewall rule store, which needs no elevation. If rules are missing or blocked, it asks once for UAC to run a repair script. The script deletes every inbound rule for each managed exe and recreates a clean Allow rule.

- If you decline UAC, the start-up overlay shows "Firewall repair declined — some network features may be unavailable."
- Network › **Overview (Огляд)** then shows "Windows Firewall rules are missing or blocked" or "Firewall rules not repaired: administrator approval declined". In admin mode, a **Repair (Виправити)** button re-runs the repair. See [Engineer-Networking](Engineer-Networking).
- In the Unity editor the preflight is skipped.

**UDP port preflight.** The app's local UDP ports (Unity ↔ MAVLink bridge send and receive, and the Starlink relay port) are checked before use. If Windows has reserved a port (excluded port ranges) or another process holds it, the app picks a free port for this session. It logs the remap and the final ports as `UDP ports resolved: Unity->bridge=…, bridge->Unity=…, Starlink=…`. The health table shows the ports actually in use. You cannot edit them.

## Logs

![HUD status log](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/hud-logs.png)

**HUD status log.** Click the log pill at the top left of the HUD to open the **STATUS LOG** panel. The pill highlights the latest warning or worse. The panel contains:

- the flight controller's STATUSTEXT messages, and app warnings from the app itself and GStreamer;
- a severity filter: **All**, or a level and everything more severe (e.g. `NOTICE+`, `WARNING+`, `ERROR+`);
- a **BRIDGE** toggle that adds the MAVLink bridge's own output lines. It is off by default, because these lines are debugging noise;
- **CLEAR**, which empties the list.

**Player.log.** The full log is Unity's `Player.log` in `%USERPROFILE%\AppData\LocalLow\MopeDron\DronController\`. Each line has the form `HH:mm:ss.fff [Tag] message`. Credentials in URLs are removed before they are written.

![Admin settings, Diagnostics logging](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-admin-settings.png)

**Diagnostics logging (Діагностичне журналювання)** in Settings › Admin controls what reaches Player.log and the crash and fleet logs uploaded to the server. Changes apply immediately.

| Setting | What it does | Default / range |
|---|---|---|
| **Default level (Рівень за замовчуванням)** | Minimum level written. Warnings and errors are always written at Info. Debug adds subprocess output and per-frame detail. Errors always reach Player.log. | Debug / Info / Warn / Error |
| **Collapse repeated lines (Згортати повторювані рядки)** | Folds repeats into "(N repeats suppressed …)" lines. | Toggle |
| Per-channel override | Level for one channel, or Default. Channels: Core, Settings, Ui, Input, Connection, Ugv, Streaming, Gst, Talkback, Network, Map, Starlink, Subprocess, Audio, Diagnostics. | Default |

To capture a field problem, set the relevant channel (e.g. Streaming or Connection) to Debug, reproduce the problem, then set it back.

**Crash evidence.** The app leaves a session marker on disk while it runs, and marks it closed on a clean exit. If the app was killed, crashed in native code or lost power, the launcher finds the open marker on the next start and uploads it. So a crash report arrives one launch late.

## Common field failures

![General settings, lower part](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-general-more.png)

| Symptom | Cause | Fix |
|---|---|---|
| HUD link stays disconnected; FC row not **Ready** | MAVLink bridge not running or not linked | Wait for the heal loop, or click **Fix app state**. Check the FC row's Process column. |
| FC row **Ready**, but no telemetry and the UGV panel says "Not connected" | The bridge is up but no vehicle answers | Check the FC connection settings and the WireGuard tunnel (see [Engineer-Networking](Engineer-Networking)). On the vehicle, check that the serial port carries MAVLink (see [Engineer-UGV](Engineer-UGV)). |
| No FC link right after a fresh install; firewall notice at start | Firewall repair declined or failed | Network › Overview › **Repair** and accept UAC. |
| A helper fails to start; log shows port remaps | Port held or reserved by Windows | Normally healed automatically at start-up. If not, close the program holding the port and restart the app. |
| Cameras behind the tunnel show unreachable or are never found | Multicast discovery (ONVIF) can't cross WireGuard | Add the camera subnet under Network › Discovery › **Admin subnets (Адмін-підмережі)** (swept by TCP), and turn on **Sweep automatically (Сканувати автоматично)**, or run a sweep. See [Engineer-Networking](Engineer-Networking). |
| WebRTC (WHEP) stream fails; the server reports "codecs not supported by client" | The server offers G.711 audio. The app's WHEP client can't negotiate G.711, and one unmatched track makes the server reject the whole session. | Have the relay transcode the camera audio to Opus, or publish the path without the G.711 track. See [Engineer-Streams](Engineer-Streams). |
| SRT stream plays video but no audio | The app's SRT pipeline is video-only | Use RTSP or WebRTC for that stream if audio is needed. |
| SRT stream stays "connecting" with no frames and no error | Configured codec doesn't match the sender (SRT can't detect it), or the listener is down (`srtsrc` redials silently) | Set the stream's codec to what the sender sends. Check the sender is listening. |
| Stream freezes; log shows `[Watchdog] Stream '…' stalled …` | No frames arrived for a while | The app probes the camera. If the camera answers, it restarts the pipeline automatically. Wait a few seconds. |
| Log shows "Watchdog fired for …, but TCP probe failed (VPN down?)"; stream shows unreachable | Camera host not reachable, often because the tunnel is down | The stream is parked and re-probed in the background. Fix the tunnel or link. It resumes when the camera answers. |
| Log shows "… streams unsupported codec …. Halting auto-recovery." | Camera sends a codec the app can't decode | Change the camera's codec, or the stream's codec setting. |
| Starlink relay **No data** | Dish not answering at `192.168.100.1` | See [Engineer-Map-Starlink](Engineer-Map-Starlink). |
| Talkback or recording dead | go2rtc or OBS wedged | **Fix app state**. OBS start-up can take up to about 16 s. |
| Slow or frozen start-up on a weak laptop | A start-up stage blocks | Find `Stage '…' took N ms` warnings in Player.log. |
