🇬🇧 **English**  ·  [🇺🇦 Українською](Engineer-Networking-UA)

# Networking (engineer)

> **For:** Engineer (admin) · **Where:** Settings › Network (Мережа) and Settings › WireGuard

The Network panel shows how the laptop reaches the vehicle: MAVLink connections, cameras and hosts on the network, the laptop's own adapters, and the WireGuard tunnel. In admin mode you can add connections, sweep for cameras, change adapter addressing, and tune the link watchdog and fleet reporting.

![Network overview, admin view](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-networking-overview.png)

## Tabs

The Network panel has seven tabs. Tabs with a lock icon are admin only and are hidden for operators; if admin mode ends while you are on one, the panel returns to **Overview**.

| Tab | Who | Purpose |
|---|---|---|
| **Overview (Огляд)** | Everyone | Health summary and alerts |
| **Connections (З'єднання)** | Everyone; editing is admin | MAVLink connection cards |
| **Devices (Пристрої)** | Everyone; actions are admin | Cameras and hosts found on the network |
| **Adapters (Адаптери)** | Admin | Laptop Ethernet and Wi-Fi addressing |
| **Discovery (Виявлення)** | Admin | What gets scanned and when |
| **Link watchdog (Вотчдог зв'язку)** | Admin | MAVLink degrade and disconnect thresholds |
| **Fleet monitor (Монітор парку)** | Admin | Reporting to an external fleet monitor |

## Overview tab

- **Needs attention (Потребує уваги)** lists problems, for example an unreachable camera that a stream uses, or a stream whose host does not answer. Entries clear by themselves when the device answers.
- If Windows Firewall rules are missing or blocked, an alert offers **Repair (Виправити)**. Repair asks for Windows administrator approval.
- Tiles: **Devices found**, **MAVLink**, **WireGuard** and **Starlink**. Clicking a tile opens the matching tab or rail entry.
- **MAVLink connections**, **Network adapters** (with each adapter's discovery state) and **Last scan** (time, kind, duration, results).

## Connections tab

![MAVLink connections](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-networking-connections.png)

The top strip shows the MAVLink bridge state and endpoint and "N of M running".

| Control | What it does | Default / range |
|---|---|---|
| **+ Add connection (+ Додати з'єднання)** | Adds a stopped UDP connection on the first free port from 5555 upward. | |
| **Automatic USB / serial link (Автоматичне USB / serial з'єднання)** | Opens the serial port and connects to the flight controller when no other connection is running. State shows **Scanning…**, **Connected · <port>**, or **Standby · other link active**. | On |
| Trash button | Removes the connection. | |

Each card shows **Name (Назва)**, **Protocol (Протокол)** and its address fields. Fields are editable only while the connection is stopped.

| Field | Applies to | What it does |
|---|---|---|
| **Protocol** | UDP / TCP | Segmented UDP / TCP choice on a stopped network connection. |
| **Port (Порт)** | UDP, TCP | Local or remote port. |
| **IP / host (IP / хост)** | UDP, TCP | Remote host. Empty means listen. |
| **Port / COM (Порт / COM)** | Serial | COM port. Empty means auto. |
| **Baud (Швидкість)** | Serial | Serial baud rate. |
| **Autoconnect (Автопідключення)** | All | Starts the connection automatically. |
| **Start (Запустити)** / **Stop (Зупинити)** | All | Starts or stops the connection. |

## Devices tab

![Devices list](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-networking-devices.png)

The list shows every host the app has found: name and model, address and the adapter or subnet it was found through, kind (**ONVIF camera**, **RTSP**, **Host**, Starlink dish), open ports and state ("Seen … ago" or "Unreachable …"). Filter with **All / Cameras / Unreachable** and the search box. A device used by a stream shows "In use · <stream> ›", which opens Streaming settings.

### Scan for devices

| Button | What it does |
|---|---|
| **Rediscover (Виявити знову)** | Quick ONVIF discovery: listens for replies on the adapters where discovery is on. Uses UDP 3702 multicast, which does not cross WireGuard. |
| **Sweep (Сканувати)** | Full TCP sweep of the adapter networks and the admin subnets, checking the configured ports on every host. Finds cameras behind WireGuard and routers. |
| **Clear list (Очистити список)** | Empties the device list. A later scan can find the devices again. |

![Sweep in progress](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-networking-devices-sweeping.png)

Scans pause while no adapter is up. Hosts that answer but are not yet identified are re-asked over ONVIF once a minute. A host answering on port 9200 is identified as a Starlink dish (gRPC).

### Device actions

Expand a row to see **Found via**, **ONVIF port**, **RTSP**, **Other open** ports and **Used by**, plus the actions:

![Expanded device row](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-networking-devices-expanded.png)

| Action | What it does |
|---|---|
| **Add as stream (Додати як стрім)** | ONVIF cameras only. Enter **Camera user** and **Password**, click **Find streams**, then **Create stream**. The stream is created disabled with the camera's Main and Sub profiles; turn it on in Streaming settings. Disabled when a stream already uses the camera. |
| **Copy control URL (Копіювати URL керування)** | Copies the camera's control URL for a stream card's **CAMERA CONTROL URL**. |
| **Find RTSP port (Знайти порт RTSP)** | Scans all 65 535 ports on the host for an RTSP server and reports the port found. |
| **Remove from list (Прибрати зі списку)** | Drops this device from the list. |

Find streams reports "Wrong login", "No video profiles" or "ONVIF not answering" (no reply on the ONVIF port within 5 s) when it fails.

## Adapters tab

![Adapters](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-networking-adapters.png)

Sets the laptop's own address on each Ethernet and Wi-Fi adapter. WireGuard is configured on its own panel.

1. Choose **DHCP (automatic) (DHCP (автоматично))** or **Static address (Статична адреса)**.
2. For a static address fill **IPv4 address (Адреса IPv4)**, **Prefix (Префікс)**, and optionally **Gateway (optional) (Шлюз (необов'язково))** and **DNS (optional) (DNS (необов'язково))**. **Presets (Пресети)** fill in known setups: UGV bench (Стенд НРК) `192.168.10.201/24`, Fleet relay (Релей парку) `192.168.50.201/24`, Relay Pi direct (Релей Pi напряму) `10.10.0.2/30`.
3. Click **Apply (Застосувати)** and confirm the Windows administrator prompt. **Discard (Відкинути)** drops the draft.
4. When the link comes back, **Keep these settings? (Залишити ці налаштування?)** counts down 15 s. Click **Keep (Залишити)** to keep the change. **Revert now (Повернути зараз)** or letting the countdown run out restores the previous settings, so a wrong address cannot lock you out.

Applying drops that adapter for a few seconds. Leave the gateway empty on a camera LAN: a gateway there can take the default route away from Starlink or Wi-Fi.

## Discovery tab

![Discovery settings](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-networking-discovery.png)

| Setting | What it does | Default / range |
|---|---|---|
| **Admin subnets (Адмін-підмережі)** | Extra networks reached only through a tunnel or router, for example `10.10.0.0/24`. Swept by TCP only. The selected WireGuard tunnel's AllowedIPs are listed automatically and swept while the tunnel is up. | None |
| **Ports checked on every host (Порти, що перевіряються на кожному хосту)** | Add custom RTSP ports, for example `10554`. Ports used by stream URLs are also checked. | 80, 443, 554, 8554 and 9200 always |
| **Adapters (Адаптери)** | Per-adapter switch for ONVIF discovery and sweeps. WireGuard cannot be switched on: multicast does not cross the tunnel. | Ethernet on, Wi-Fi off |
| **Check known devices every (Перевіряти відомі пристрої кожні)** | Background re-check of known devices. | 15 s; 5–300 s |
| **Rediscover on app start (Повторне виявлення під час запуску)** | Quick discovery at start. | On |
| **Sweep automatically (Сканувати автоматично)** | Full sweep at start and whenever WireGuard or a camera adapter comes up. Takes up to about 30 s. | On |
| **Clear the device list before each sweep (Очищати список пристроїв перед кожним скануванням)** | Drops devices left from another setup. Devices used by streams stay. | Off |

**Sweep limits:** a sweep covers at most a /22 (1 022 hosts) per adapter or subnet. A /24 takes about 4–8 s, a /22 up to about 30 s. Wider adapter networks are cut to the /22 around the laptop's address; wider admin subnets and tunnel networks are listed but not swept.

## Link watchdog tab

![Link watchdog](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-networking-watchdog.png)

How long without MAVLink before the link shows as degraded, then disconnected. Changes apply live.

| Setting | What it does | Default / range |
|---|---|---|
| **Degrade after (Погіршення через)** | Silence before the link shows as degraded. | 2.5 s; 1–10 s |
| **Disconnect after (Відключення через)** | Silence before the link shows as disconnected. Must be at least degrade + 1 s. | 10 s; 3–60 s |

## Fleet monitor tab

![Fleet monitor](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-networking-fleet.png)

Sends position, battery and last-seen time to an external fleet monitor. Off by default; changes apply live.

| Setting | What it does | Default / range |
|---|---|---|
| **Report to monitor server (Звітувати на сервер моніторингу)** | Enables reporting. | Off |
| **Send without MAVLink (Надсилати без MAVLink)** | Keeps reporting while there is no MAVLink link. | Off |
| **Server URL (URL сервера)** | Monitor server address. | Empty |
| **API key (Ключ API)** | Masked. **Copy (Копіювати)** copies it; **Replace (Замінити)** enters a new key. | Empty |
| **Interval (Інтервал)** | Reporting period. | 2 s; 1–600 s |

## WireGuard

Open **WireGuard** in the rail. The top card shows the **Tunnel (Тунель)** picker, state, **Activate (Активувати)** / **Deactivate (Деактивувати)**, traffic counters, uptime, latency and "Last data received". Turn the tunnel off before changing the selection. Operators see only the **Parameters (Параметри)** tab.

![WireGuard tunnel active](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-wireguard.png)

### Parameters

Read-only tunnel summary: interface address, DNS, endpoint, keepalive, server public key, your public key, and **Allowed networks (Дозволені мережі)**.

**Advanced · config text (Розширене · текст конфігу)** is the fallback for editing `[Interface]` and `[Peer]` directly. Turn the tunnel off to edit, then **Save config (Зберегти конфіг)**; the config is validated and "There are errors — not saved" blocks a bad one. **Show private key (Показати приватний ключ)** unmasks the key; collapsing the card masks it again.

![WireGuard config text](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-wireguard-config.png)

### Automation (admin)

| Setting | What it does | Default / range |
|---|---|---|
| **Reconnect after silence (Перепідключати після тиші)** | Silence on the in-tunnel ping that triggers a reconnect. Set it before turning auto-restart on; it is locked while auto-restart is on. | 10–600 s |
| **Turn on auto-restart (Увімкнути автоперезапуск)** | Reconnects the tunnel after that much continuous silence. | |
| **Resolve IP on server (Визначати IP на сервері)** | The server resolves its own address instead of cloud DNS. For PARK laptops only; the card appears only on installs linked to a fleet server. | |

### Tunnel profiles (admin)

![Tunnel profiles](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-wireguard-profiles.png)

- The list shows each tunnel with its endpoint and address. **Select (Вибір)** makes it the selected tunnel; the trash button deletes its config and keys after confirmation. Turn the tunnel off first.
- **New tunnel (Новий тунель):** enter a **Tunnel name (Назва тунелю)** (lowercase letters, digits, `-` and `_`, up to 32 characters) and click **Create (Створити)**. Keys are generated automatically; give the public key to the server administrator and fill in `[Peer]` in the config text.
- **Import from file (Імпорт з файлу):** drop a `.conf` file or use **Choose file… (Обрати файл…)**.

The first activation can show a one-time Windows administrator prompt to install the tunnel service.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| Cameras behind WireGuard never appear | Discovery multicast does not cross the tunnel. | Run **Sweep**, keep **Sweep automatically** on, and make sure the subnet is in the tunnel's AllowedIPs or in **Admin subnets**. |
| A subnet is listed as "wider than /22: not swept" | Sweeps are limited to /22. | Add the narrower camera subnet as an admin subnet. |
| "No discovery replies: UDP 3702 may be blocked" | Windows Firewall blocks WS-Discovery. | Use **Repair** on Overview and approve the prompt. |
| Camera RTSP port not found | It uses a non-standard port. | Add it under **Ports checked on every host**, or use **Find RTSP port**. |
| Adapter change reverted by itself | **Keep** was not clicked within 15 s, or the administrator prompt was declined. | Apply again and click **Keep**. |
| Internet or WireGuard lost after setting a static address | A gateway on the camera adapter took the default route. | Clear **Gateway** on the camera adapter. |
| Wi-Fi cameras not discovered | Wi-Fi discovery is off by default. | Switch the Wi-Fi adapter on in **Discovery › Adapters**. |
| Tunnel "Active · no response" | Server unreachable or DNS failing. | Check the endpoint; turn on auto-restart; on PARK laptops try **Resolve IP on server**. |
| Cannot edit connection fields | The connection is running. | **Stop** it, edit, then **Start**. |

See also [Operator-Network](Operator-Network) and [Engineer-Troubleshooting](Engineer-Troubleshooting).
