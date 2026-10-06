🇬🇧 **English**  ·  [🇺🇦 Українською](Operator-HUD-UA)

# HUD (main driving screen)

> **For:** Operator · **Where:** the main screen; it is always behind the settings window

The HUD is where you drive: the camera image fills the screen, the top bar shows the vehicle and link state,
the right panel holds the driving controls and the mini map sits in the bottom-right corner.

![HUD](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/hud.png)

## Top bar, left to right

| Block | What it shows | Click it to |
|---|---|---|
| Status pill | The latest important message (warnings, errors) | Open the **STATUS LOG (ЖУРНАЛ СТАНУ)** |
| **TIME (ЧАС)** | Date and local time | – |
| **BATTERY (БАТАРЕЯ)** | Voltage, current and percentage; a letter shows the source: **B** = BATTERY_STATUS, **S** = SYS_STATUS, **E** = ESC telemetry | Switch between B and S. If the chosen source has no data the app falls back to the other one, then to ESC; the letter always shows what is really displayed |
| Second battery | Appears only when the vehicle reports a second pack with real data | – |
| **GPS** | Satellite count, fix (NO GPS, NO FIX, 2D, 3D, DGPS, RTK) and HDOP/VDOP | – |
| **HDG (КУРС)** | Heading in degrees and its source (**UGV** or **Starlink**) | – (the source follows the map's GPS source, see below) |
| **LINK** | **CONNECTED (ПІД'ЄДНАНО)**, **DEGRADED (НЕ ВІДПОВІДАЄ)** or **DISCONNECTED (ВІДКЛЮЧЕНО)**, the tunnel or configuration name, ping and a 5-bar quality meter | Open the link details popup |
| **ARMING (Армінг)** | **ARMED** (red), **DISARMED** (green), **-** (amber, state unverified) | – |
| **MODE (РЕЖИМ)** | Flight mode: MANUAL (green), HOLD (amber) | – |
| **JOYSTICK (ДЖОЙСТИК)** | Whether a hardware controller is plugged in (crossed-out red icon = none) | – |
| Record | **READY (ГОТОВО)**, **REC (ЗАПИС)**, **BUSY (ЗАЙНЯТО)** or **DISCONNECTED** | Start or stop recording |
| **MOTORS (МОТОРИ)** | Turns amber when any ESC reports a warning | Open the **ESC / WHEELS** panel |
| **SETUP (ОПЦІЇ)** | – | Open Settings |

The bar never changes shape when the link drops: values dim and show placeholders such as **NO DATA (НЕМАЄ
ДАНИХ)**, **NO LINK (НЕМАЄ ЗВ'ЯЗКУ)** or **UNKNOWN (НЕВІДОМО)** instead of frozen numbers. A dimmed block
means the number is stale, not live.

### GPS warnings

- **SPOOFED (ПІДРОБЛЕНО)** in red: the app suspects the vehicle's GPS fix is spoofed. Do not trust the UGV
  position or the speed taken from it; the speed readout stops using the flight controller's speed and shows
  the GPS estimate (**Speed (GPS)**) instead.
- **EST (ОЦІНКА)** in amber: there is no usable raw fix and the map is following an estimated position.
- **NO GPS (ВІДСУТНІЙ)** means the flight controller reports no GPS receiver at all; **NO LINK** means the
  app cannot ask.

## Check the link

![Link details popup](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/hud-link.png)

The LINK block turns green, amber or red with the link. Green **CONNECTED** can also be amber or red when the
measured link quality is Fair or Poor. **DEGRADED · Ns** counts down the seconds before the app treats the
link as lost; while degraded you can still drive.

Click the LINK block to open **CONNECTION HEALTH (СТАН З'ЄДНАННЯ)**: **LINK QUALITY (ЯКІСТЬ ЗВ'ЯЗКУ)** with a
bar meter, **RTT**, **LOSS (ВТРАТИ)**, **JITTER (ДЖИТЕР)**, the **TUNNEL (ТУНЕЛЬ)** name and **AVG RTT (СЕР.
RTT)**. Click the block again or the × to close it. **STALE (ЗАСТАРІЛО)** means no fresh ping for over 5 s.

When the link is **DISCONNECTED** the ARM, control-mode and gear sections disappear from the right panel; this
is on purpose, they cannot work without a link.

## Read the status log

![Status log](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/hud-logs.png)

Click the status pill at the far left. The log lists messages with time, level and source. Use the level
filter (default **NOTICE+**; **All (Все)** shows everything), **CLEAR (ОЧИСТИТИ)** to empty the list and × to
close. The **BRIDGE (МІСТ)** checkbox adds the flight-controller bridge's own log lines; leave it off unless an
engineer asks for them.

## Right control panel

![Right control panel](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/hud-panels.png)

Open it with the arrow at the right end of the top bar.

| Control | What it does |
|---|---|
| **ARM / DISARM** | Arms or disarms the vehicle. A confirmation panel opens: slide (or hold, depending on setup) to confirm. ARM is red, DISARM green. Only one of the two is shown, matching the current state. |
| **CONTROL MODE (РЕЖИМ КЕРУВАННЯ)** | **MANUAL** or **HOLD**. Operators get only these two modes. |
| **GEAR (ПЕРЕДАЧА)** | Slider with one notch per gear; the label (e.g. **3/3**) goes green to red as the gear rises. The number of gears comes from the unit's configuration. |
| **CONTROL TYPE (ТИП КЕРУВАННЯ)** | (admin) How commands are sent (Manual control / RC channel override). Hidden in operator mode. |
| **MAP (МАПА)** | Shows or hides the mini map. |
| **JOYSTICKS (ДЖОЙСТИКИ)** | Shows or hides the on-screen sticks. |
| **HORIZON (ГОРИЗОНТ)** | Shows or hides the artificial horizon. It always starts hidden. |
| **Invert Control (Інверсія керування)** | Reverses all four stick axes, for example while you drive on the rear camera. |
| Substream switches | One switch per camera; **Substreams shown (Показано сабстрімів): N/M** counts how many small windows are open and says when the limit is reached. |

## Left panel

Open it with the arrow at the left end of the top bar. It holds the **virtual buttons** your engineer set up
(for example a relay or a servo). Press them like normal buttons. A button reading **NOT SET UP** has no
action configured yet; ask your engineer (see [Input (engineer)](Engineer-Input)).

## On-screen sticks

Two sticks in the middle of the screen. They are shown when no hardware controller is plugged in and hide
automatically when one is connected (the **JOYSTICK** icon in the top bar turns from red to connected). See
[Driving](Operator-Driving).

## Speed and odometer

The pill at the bottom centre shows **Speed: N km/h (Швидкість)**. If the flight controller's speed is stale
or untrusted it shows **Speed (GPS)**, a coarser estimate from GPS. "Speed: —" means no speed source.

The second line starts as **Click to start odometer (Натисніть, щоб запустити одометр)**. Click it to start
counting distance (it also starts by itself on the first arm). Once counting, it shows **Distance**; clicking
again asks you to confirm **Reset odometer (Скинути одометр)** with the slide panel. The odometer keeps
counting from map GPS even without a flight-controller link.

## Motors panel

![ESC / wheels panel](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/hud-motors.png)

**MOTORS (МОТОРИ)** opens **ESC / WHEELS**: voltage, current, mAh, rpm and temperature for each ESC, and a
summary such as **ALL NOMINAL · 4 ESC (УСЕ В НОРМІ)** or **NO ESC TELEMETRY (НЕМАЄ ТЕЛЕМЕТРІЇ ESC)**. Click
**MOTORS** again to close it.

## Vehicle silhouette

Each stream window has a silhouette button that draws the vehicle's outline (proximity zone) over that camera;
it is green when on. The silhouette is turned on and off per camera. Its size and shape are set by an engineer:
the **FRAME (СИЛУЕТ)** button and its adjust panel exist only in admin mode.

![Silhouette adjust panel (admin)](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/hud-frame.png)

## Mini map

Bottom right. In short (full details on [Map](Operator-Map)):

| Control | What it does |
|---|---|
| GPS source button (**BEST (НАЙКРАЩЕ)** / **UGV** / **STARLINK**) | Cycles which GPS the map follows. The HUD heading follows the same source. **GPS: …** next to it shows the source really in use. |
| Position (MGRS) | Click to copy it to the clipboard. |
| **Auto (Авто)** / **Manual (Ручний)** | Auto follows the vehicle. Dragging the map switches to Manual. |
| Centre, **-** / **+** | Recentre on the vehicle, zoom out / in. |
| **ZONES (ЗОНИ)** | Front-line zones overlay on/off. |
| **TRAIL (ШЛЯХ)** | Show or hide the driven path. |
| **CLEAR (ОЧИСТИТИ)** | Erase the trail. Press twice: the first press shows **SURE? (ВПЕВНЕНІ?)** for 3 s. |
| **← START** | Appears once a trail exists; shows the distance to the trail start and recentres on it. |
| Click the map | Maximize or restore it. |

## Common problems

| Symptom | What to do |
|---|---|
| ARM / mode / gear controls are missing | The link is **DISCONNECTED**. Check the LINK block and [Network](Operator-Network). |
| Numbers are dim | Values are stale (link degraded or lost). Do not rely on them. |
| GPS shows **SPOOFED** | Treat the UGV position and speed as wrong. Switch the map GPS source to **STARLINK** if available and tell your engineer. |
| Battery shows **NO DATA** | Click the battery block to try the other source. If all are empty the vehicle sends no battery data. |
| Heading shows the wrong source | Heading follows the map GPS source; change it on the mini map. |
| On-screen sticks disappeared | A hardware controller is connected, or **JOYSTICKS** is off in the right panel. |
| Record button is grey (**DISCONNECTED**) | The recorder is not running. Check **Settings › General** connection health ([General](Operator-General)). |
| **MOTORS** is amber | An ESC reports a warning. Open the panel and tell your engineer. |
| A control from this page is missing | It may be admin-only (**CONTROL TYPE**, **FRAME**). |
