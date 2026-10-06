🇬🇧 **English**  ·  [🇺🇦 Українською](Engineer-Map-Starlink-UA)

# Map and Starlink (engineer)

> **For:** Engineer (admin) · **Where:** Settings › Map (Налаштування › Мапа) and Settings › Starlink

This page covers the admin part of the Map settings, the tile cache, how the map chooses between the vehicle's GPS and the Starlink dish position, and the Starlink relay and panel. For the operator view of the map, see [Operator-Map](Operator-Map).

![Map settings in admin mode](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-map.png)

## Map settings

The Map panel has four cards. **Breadcrumb trail (Слід руху)** and **Tile cache (Кеш тайлів)** are visible to everyone. **Zoom (Зум)** and **Movement smoothing (Згладжування руху)** are admin-only and carry a lock icon; operators don't see them. Values apply live, except the pre-GPS overview, which applies on the next app start. An invalid number turns red and is not applied, and the last valid value stays in effect. A dot next to a label marks a value changed from its default.

**Zoom (Зум)** sets where the map starts, before and after the first GPS fix.

| Setting | What it does | Default / range |
|---|---|---|
| **First-fix zoom (Зум першої фіксації)** | Zoom the map jumps to when GPS first arrives. | 15 · 3–22 |
| **Overview before any fix (Огляд до будь-якої фіксації)**: **Latitude (Широта)** | Map centre before any fix. Applies on next start. | 50 · -85–85 |
| **Longitude (Довгота)** | Map centre before any fix. Applies on next start. | 15 · -180–180 |
| **Zoom (Зум)** | Zoom before any fix. Applies on next start. | 4 · 3–22 |

When you change an overview value, a banner says it applies on the next start and offers **Restart**.

**Movement smoothing (Згладжування руху)** sets how gently the vehicle marker glides to new GPS fixes. Higher values are smoother but lag more.

| Setting | What it does | Default / range |
|---|---|---|
| **Position smoothing (Згладжування позиції)** | Time constant for the marker position. | 0.35 s · 0.01–2 |
| **Heading smoothing (Згладжування курсу)** | Time constant for the marker rotation. | 0.25 s · 0.01–2 |
| **Snap distance (Дистанція стрибка)** | A jump bigger than this teleports the marker instead of gliding. | 2 tiles · 0.5–10 |

**Breadcrumb trail (Слід руху)**: trail width (1–10 px, default 3) and colour. The trail is shown, hidden and cleared on the map itself.

## Map data and tile cache

Map tiles are cached on disk, so areas you have viewed stay available offline. The **Tile cache (Кеш тайлів)** card shows the **Size on disk (Розмір на диску)**, the number of **Tiles (Тайли)** and the **Folder (Папка)**. The folder is `%USERPROFILE%\AppData\LocalLow\MopeDron\DronController\MapCache`. **Open folder (Відкрити теку)** opens it in Explorer. **Copy path (Копіювати шлях)** copies the path. The card re-scans the cache each time the Map panel is shown.

To prepare a laptop for a site without internet, pan and zoom over the area while online, so the tiles land in the cache.

## GPS sources on the map

The map marker can follow two independent positions: the vehicle's own GNSS (reported by the FC over MAVLink) and the Starlink dish position (from the Starlink relay). The source button on the map cycles **BEST → UGV → STARLINK**. The label next to it (`GPS: …`) shows which source is driving the marker right now.

| Mode | Behaviour |
|---|---|
| **BEST** (automatic) | A fresh, valid Starlink fix wins, because the dish position comes from the satellite link and can't be spoofed. The vehicle GNSS is the fallback when Starlink is absent, stale or jump-rejected. Anti-spoof checks affect selection only in this mode. |
| **UGV** | Always the vehicle GNSS. Only invalid (NaN, out of range, 0/0) and stale fixes are filtered. |
| **STARLINK** | Always the dish position, with the same filters. |

Anti-spoof checks run in every mode. They look for an implausible jump on one source, and for persistent disagreement between the two sources. When they fire, the HUD GPS tile can show **SPOOFED**, and the status log shows warnings like `UGV and Starlink GPS disagree by … m — possible UGV …`. Use the UGV and STARLINK modes to compare the two sources side by side.

In BEST mode, a fix that does not continue the source's recent track is only put on the map after several consistent samples over a few seconds. This applies to the first fix of a session, recovery after a gap, a large jump, and a takeover from the other source. Until then, the marker keeps its last position. A real relocation (for example, switching to a vehicle far away) is accepted once the new position stays consistent.

## Starlink relay

The app never talks to the dish directly. A helper process, `StarlinkRelay.exe`, polls the dish and forwards the data to the app:

- It polls the dish gRPC API at `192.168.100.1` (the standard Starlink dish address): position about 5 times a second, status and attitude about 10 times a second.
- It sends one JSON datagram per tick to the app on local UDP port 9002. The port can move at start-up if Windows reserves it; the actual port is shown in General › Connection health.
- When the WireGuard tunnel is up and its AllowedIPs cover `192.168.100.1`, the route to that address (and so the dish being read) can switch from a local dish to the vehicle's dish.

The relay appears in General › Connection health as **Starlink relay**:

| Column | Meaning |
|---|---|
| Link | The relay process is running. |
| Data | **Receiving**, or **No data (Немає даних)** when nothing arrived recently. No data means the dish is not answering the relay. It is not a relay fault. |

The health loop restarts the relay only if its process dies, not when it has no data. **Fix app state** restarts it together with the other helpers. See [Engineer-Troubleshooting](Engineer-Troubleshooting).

## Starlink panel

![Starlink panel, connected](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/starlink.png)

The panel shows what the relay reports about the dish. A healthy dish does **not** mean control of the UGV: WireGuard, the relay and the flight controller are reported in General › Connection health.

**Header.** The state pill shows **Connected (Під'єднано)**, **Degraded (Погіршено)** or **Offline (Офлайн)**. **Updated … ago** shows when the last reading arrived. **Auto · 5 s** streams the obstruction map while the panel is open. **Refresh (Оновити)** requests one map now. Each map refresh is about a 60 KB fetch across the vehicle link, so streaming stops when you close the panel.

**Link state (Стан каналу)**: dish ↔ satellite only.

| Element | What it shows |
|---|---|
| Hero | **Link healthy (Канал у нормі)**, **Sky blocked (Небо перекрито)** or **Link lost (Канал втрачено)**, with uptime or drop count. |
| **Obstructed now (Зараз перекрито)** | Whether the current sample is obstructed. |
| **Ping drop (Втрати пінгу)** | Drop rate, rolling 15 s. |
| **Latency to PoP (Затримка до PoP)** | Round trip to the Starlink point of presence. |
| **Signal / noise (Сигнал / шум)** | Above or below the noise floor. |
| **Downlink / Uplink** | Throughput to the vehicle, and from it (video + telemetry). |
| Drop rate · last 60 s | One bar per second, each holding the peak drop for that second. |
| **Alerts (Попередження)** | Alerts the dish reports, e.g. obstructed view. |

![Starlink degraded](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/starlink-degraded.png)

**Degraded** means short dropouts from a blocked sector while the link stays up. Expect latency spikes and stale video frames, and move the vehicle into open sky if you can.

![Starlink link lost](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/starlink-lost.png)

**Offline / Link lost** means the dish declared an outage, for example no satellite lock. Commands will not reach the UGV over Starlink. Offline is also shown when there is no usable reading at all. That is evidence of neither a clear sky nor a blocked one; it means the relay is not getting an answer.

**Obstruction map (Карта перешкод)**: survey history, not the live state. It shows the percentage of sky obstructed and the survey age and size. Green cells: clear, satellites seen. Orange/red cells: blocked **or not observed yet**. The firmware can't tell those apart, so trust the percentage. A survey younger than 30 minutes shows a "still filling in" warning.

**Angles (Кути)**: **Dish aim (boresight)** is where the dish points, not the vehicle. **Vehicle attitude (dish IMU)** feeds the attitude widget in Starlink mode. **Device (Пристрій)**: terminal ID, hardware, software and uptime.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| Starlink relay row shows **No data** | Dish not reachable at `192.168.100.1` from the laptop | Check the route: a local dish on the laptop's network, or a tunnel whose AllowedIPs include the dish address. |
| Starlink relay row process down | Relay exe crashed or failed to start | Wait for the health loop, or click **Fix app state**. Check the log (Starlink channel). |
| Panel shows **Offline** with the dish physically fine | No reading from the relay | Same as No data: the relay gets no answer. This says nothing about the sky. |
| Obstruction map is mostly orange on a new site | Survey still filling in | Trust the percentage. The map fills in over about 30 minutes. |
| Marker sits still while GPS arrives | New fix not yet confirmed (first fix, jump or source takeover) | Wait a few seconds. If it persists, compare **UGV** and **STARLINK** modes. |
| HUD shows **SPOOFED** / log says the sources disagree | The two GPS sources disagree, or one jumped | In BEST mode the map prefers Starlink. Check the vehicle GNSS. |
| Map starts in the wrong place | Overview latitude/longitude | Set **Overview before any fix** and restart the app. |
| Marker lags behind the vehicle | Smoothing too high | Lower **Position smoothing** / **Heading smoothing**. |
| Map blank offline | Area never cached | Pre-load tiles over the area while online. |
