🇬🇧 **English**  ·  [🇺🇦 Українською](Operator-Network-UA)

# Network, tunnel and Starlink

> **For:** Operator · **Where:** **Settings › Network** (Налаштування › Мережа), **Settings › WireGuard**, **Settings › Starlink**

These three pages tell you whether the console can reach the UGV: whether cameras and the flight controller
answer, whether the WireGuard tunnel is up, and how good the Starlink link is. As an operator you mostly read
them; the only things you switch are the tunnel and the MAVLink connections.

![Network overview](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-networking-overview.png)

## Network

The Network page has three tabs for operators: **Overview** (Огляд), **Connections** (З'єднання) and
**Devices** (Пристрої). Other tabs are admin-only and hidden (see [Engineer-Networking](Engineer-Networking)).

### Overview

| Part | What it tells you |
|---|---|
| **Needs attention** (Потребує уваги) | Problems right now: an unreachable camera or device, a stream whose device does not answer, no network adapter up, or missing firewall rules. **Caution** (Увага, amber) turns into **Warning** (Попередження, red) after a device has been unreachable for 60 s. Click a device row to open it in Devices. Rows clear by themselves when the device answers again. When all is well you see **Nothing needs attention** (Нічого не потребує уваги). |
| **Devices found** (Знайдено пристроїв) tile | Number of devices, cameras and how many are unreachable. Click to open Devices. |
| **MAVLink** tile | How many MAVLink connections are running out of the total. Click to open Connections. |
| **WireGuard** tile | **Connected** (Під'єднано) with the tunnel address, or **Disconnected**. Click to open the WireGuard page. |
| **Starlink** tile | Opens the Starlink page. |
| **MAVLink connections** (З'єднання MAVLink) | The MAVLink bridge state and every connection with its state. |
| **Network adapters** (Мережеві адаптери) | Adapters that are up, with their address. |
| **Last scan** (Останнє сканування) | When the last device search ran, whether it was a **Full sweep** (Повне сканування) or **Quick discovery** (Швидкий пошук), how long it took and how many results. |

### Connections

![MAVLink connections](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-networking-connections.png)

Each card is one MAVLink link to the flight controller or relay.

| State | Meaning |
|---|---|
| **Running** (Працює), green | Data is arriving. The card shows the source address. |
| **Waiting** (Очікування), amber | The connection is open but nothing has arrived yet ("waiting for data…"). |
| **Stopped** (Зупинено), grey | The connection is off. |

| Control | What it does |
|---|---|
| **Start** (Запустити) / **Stop** (Зупинити) | Opens or closes this connection. |
| **Autoconnect** (Автопідключення) | Shown for information; only an admin can change it, and only an admin can edit fields, add or delete connections. |

### Devices

![Devices list](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-networking-devices.png)

Devices lists everything found on the network: ONVIF cameras, hosts that answer RTSP, other hosts, and the
Starlink dish (shown as "Starlink"). Devices used by a configured stream are always watched, even if the
search never found them; they show **Known from a stream, not discovered** (Відомий зі стріму, не виявлений).

| Column / control | What it means |
|---|---|
| Dot | **Green**: the device answers. **Amber**: unreachable for less than 60 s. **Red**: unreachable for 60 s or more (the row is tinted too). |
| **State** (Стан) | **Seen 13 s ago** (На зв'язку … тому) for a device that answers; **Unreachable 2 min** (Недоступний …) for one that stopped answering. |
| **Kind** (Тип) | **ONVIF camera** (Камера ONVIF), **RTSP**, **Host** (Хост) or **Starlink**. |
| **In use · Front cam ›** (Використовується · …) | The device feeds that stream. |
| **All / Cameras / Unreachable** (Все / Камери / Недоступний) | Filters the list. |
| Search box | Filters by name, model or IP. |
| Click a row | Shows details: how it was found, ports, which streams use it. Adding streams and port scans need admin. |

**How cameras appear by themselves.** With **Sweep automatically** turned on (an admin setting, on by default)
the app searches the network at start and again whenever the WireGuard tunnel or a camera adapter comes up.
Cameras behind the tunnel therefore appear on their own shortly after you activate the tunnel: allow about 15 s
plus the time of the sweep. Watch the line under the filters, for example
`Last run 14:02:11 · Full sweep · 18.4 s · 7 results`. Cameras that are reachable but not yet identified are
asked again every minute.

Only an admin can start a sweep by hand (**Sweep**, **Rediscover**, **Clear list**).

## WireGuard tunnel

![WireGuard tunnel active](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-wireguard.png)

Open **Settings › WireGuard**. The top card is the tunnel status:

| State | Meaning |
|---|---|
| **Active** (Активний), green | The tunnel is up. Below it: server address. |
| **Active · no response** (Активний · немає відповіді), amber | The tunnel is up but nothing has come back through it for 3 minutes. A warning explains it. |
| **Connecting…** (Підключення…) | Starting. |
| **Not connected** (Не під'єднано), red | Starting failed. The error is shown below. |
| **Off** (Вимк), grey | The tunnel is off. |

| Control | What it does |
|---|---|
| **Tunnel** (Тунель) picker | Chooses which tunnel to use. Locked while the tunnel is on: **Turn the tunnel off to change it** (Вимкніть тунель, щоб змінити його). |
| **Activate** (Активувати) | Turns the selected tunnel on. |
| **Deactivate** (Деактивувати) | Turns it off. |
| **Try again** (Спробувати ще раз) | After an error, tries to connect again. |

The metrics row shows **Received** (Отримано), **Sent** (Надіслано), **Uptime** (Час роботи) and **Latency**
(Затримка). Latency is green under 40 ms, amber under 90 ms and red above. **Last data received:** (Останні дані
отримано:) says how long ago anything came back through the tunnel; this is the best sign that the tunnel really
works.

![WireGuard tunnel off](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-wireguard-off.png)

**Tunnel parameters** (Параметри тунелю) are read-only: interface address, DNS, endpoint, keepalive, the public
keys (with **Copy**) and **Allowed networks** (Дозволені мережі), the networks reached through the tunnel.
**Advanced · config text** (Розширене · текст конфігу) is a fallback for editing the raw config; use it only when
told to. Importing tunnels and automation settings are admin-only (see [Engineer-Networking](Engineer-Networking)).

![WireGuard tunnel error](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-wireguard-error.png)

## Starlink

![Starlink link healthy](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/starlink.png)

Open **Settings › Starlink**. The pill next to the title and the big headline give the link state:

| Pill / headline | Meaning |
|---|---|
| **Connected** (Під'єднано) / **Link healthy** (Канал у нормі) | No outage and no obstruction right now. |
| **Degraded** (Погіршено) / **Sky blocked** (Небо перекрито) | The link is up but a blocked part of the sky causes short dropouts. Expect latency spikes and stale video frames. You can still drive out of it. |
| **Offline** (Офлайн) / **Link lost** (Канал втрачено) | No satellite lock. Commands will not reach the UGV over Starlink. |
| **Waiting for the dish** (Очікування антени) | No reading from the Starlink relay yet. |

![Starlink degraded](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/starlink-degraded.png)

**Link state** (Стан каналу) tiles:

| Tile | How to read it |
|---|---|
| **Obstructed now** (Зараз перекрито) | **Yes** / **No** right now. |
| **Ping drop** (Втрати пінгу) | Share of lost pings over the last 15 s. Amber above 0 %, red above 50 %. |
| **Latency to PoP** (Затримка до PoP) | Dish-to-ground-station latency; **Elevated** (Підвищено) above 120 ms. |
| **Signal / noise** (Сигнал / шум) | **Above** (Вище) the noise floor is normal; **Below** (Нижче) is red. |
| **Downlink** / **Uplink** (Вхідний / Вихідний канал) | Current throughput to the vehicle and from it (video and telemetry). |
| **Drop rate · last 60 s** | Chart of dropouts in the last minute, with the peak and number of events. |
| **Alerts** (Попередження) | Alerts reported by the dish itself, for example an obstructed view. |

**Obstruction map** (Карта перешкод) shows the sky as seen by the dish: green where satellites were seen,
orange where the sky is blocked *or not observed yet*, and the dish aim as a crosshair. The axes are the
vehicle's Fwd / Aft / Port / Stbd (Ніс / Корма / Порт / Прав). The percentage of sky obstructed is the reliable
number; on a young survey the map shows a notice that orange mostly means "not observed yet". The map is
survey history, not the live state. With the **Auto · 5 s** (Авто · 5 с) switch on it refreshes every 5 s while
the page is open; **Refresh** (Оновити) asks for a new one now.

![Starlink link lost](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/starlink-lost.png)

A healthy dish does **not** mean you control the UGV: check WireGuard, the relay and the flight controller in
[General › Connection health](Operator-General).

## Common problems

| Symptom | What to do |
|---|---|
| Camera shows **Unreachable** in Devices | Check that the tunnel is **Active** and **Last data received** is recent. If the camera is on the UGV side, wait for the link; the row clears by itself. |
| Cameras behind the tunnel are not listed | Activate the tunnel, then wait about 15 s plus a sweep. If nothing appears, ask an admin to run a sweep. |
| **Firewall rules not repaired: administrator approval declined** in Needs attention | Approval was declined at start. Restart the app and accept the Windows prompt, or ask an admin to use **Repair**. See [Troubleshooting](Operator-Troubleshooting). |
| MAVLink connection stays **Waiting** | Nothing arrives from the vehicle. Check the tunnel and Starlink, then **Stop** and **Start** the connection. |
| Tunnel **Not connected** | Read the error, press **Try again**. If it repeats, contact an administrator. |
| Tunnel **Active · no response** | The server is not answering through the tunnel. Check Starlink; try **Deactivate** then **Activate**. |
| Tunnel picker cannot be changed | Deactivate the tunnel first. |
| Starlink **Degraded** | Move the vehicle toward open sky; check the obstruction map for the blocked direction. |
| Starlink **Offline** | No satellites; the UGV cannot be commanded over Starlink until the lock returns. |
