🇬🇧 **English**  ·  [🇺🇦 Українською](Operator-Map-UA)

# Map

> **For:** Operator · **Where:** the mini map in the bottom-right corner of the [HUD](Operator-HUD); appearance in **Settings › Map** (Налаштування › Мапа)

The map shows where the UGV is, which way it points, the path it has driven and, if you turn them on, the
frontline zones and other fleet vehicles. Everything you need while driving is on the map itself; the settings
page only changes how the trail looks.

![HUD with the mini map in the bottom-right corner](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/hud.png)

## Reading the map

| Element | What it tells you |
|---|---|
| Red arrow | The UGV position and heading. Red means the heading is trusted. While the Starlink heading is still being learned the arrow shifts from amber toward red; grey means no heading is known. |
| `GPS: UGV` / `GPS: STARLINK` | The GPS source actually in use right now. |
| Coordinates (for example `36U UA 23977 92716`) | Current position in MGRS. **Click it** to copy the coordinates to the clipboard (the label briefly pulses). Shows **No GPS data** (Немає даних GPS) when there is no fix. |
| Coloured line | The breadcrumb trail: where the UGV has driven this session. |
| **Loading map** (Завантаження мапи) | Tiles are still loading. |

Before the first GPS fix the map shows a wide overview and no arrow. On the first fix it jumps to the UGV and
zooms in.

## Controls on the map

| Control | What it does |
|---|---|
| GPS source button (top left, shows **BEST** (НАЙКРАЩЕ), **UGV** or **STARLINK**) | Cycles the GPS source: BEST → UGV → STARLINK → BEST. See [GPS source](#gps-source) below. |
| **H** (К) | Resets the Starlink heading calibration so it is learned again from the next straight stretches. Shown only while Starlink is the source in use. |
| **Auto** (Авто) / **Manual** (Ручний) | Auto: the map follows the UGV. Manual: the map stays where you put it while the arrow keeps moving. |
| Crosshair button | Centres the map on the UGV. It does not switch Manual back to Auto. |
| **−** / **+** | Zoom out / in around the centre of the map. The mouse wheel does the same. |
| Drag the map | Pans the map. Dragging in Auto switches the map to Manual. |
| Click the map (without dragging) | Maximizes the map to the main view, or shrinks it back. |
| **TRAIL: ON / OFF** (ШЛЯХ: УВІМК / ВИМК) | Shows or hides the trail. Hiding does not erase it; points keep being recorded. |
| **CLEAR** (ОЧИСТИТИ) | Erases the trail. Needs two clicks: the first changes it to **SURE?** (ВПЕВНЕНІ?); click again within 3 s to confirm. |
| **← START 120 m** (← СТАРТ … м) | Appears once a trail exists. Shows the straight-line distance to where the trail starts; click it to jump the map there (the map switches to Manual). |
| **ZONES: OFF / ON** (ЗОНИ: ВИМК / УВІМК) | Shows or hides the frontline zones overlay. See [Zones](#zones). |
| **FLEET: OFF / ALL / ONLINE / OFFLINE** (ПАРК: …) | Shows other UGVs of the fleet. Only present when fleet reporting is set up on this console. |

## GPS source

The GPS source button sets which receiver drives the map, the trail and the odometer:

| Setting | Behaviour |
|---|---|
| **BEST** | Automatic. A fresh Starlink fix is preferred; the UGV's own GPS is the fallback. New or suspicious positions are held back for a few seconds until they are confirmed, so the arrow may pause briefly instead of jumping somewhere wrong. |
| **UGV** | Always shows what the UGV's own GPS reports. |
| **STARLINK** | Always shows what the Starlink dish reports. |

UGV and STARLINK are manual overrides: use them to compare the two sources side by side. The HUD GPS block shows
**SPOOFED** (ПІДРОБЛЕНО) when one of the sources jumps faster than the vehicle can move or the two sources keep
disagreeing. The check runs in every mode, but only BEST uses it to pick the source. While a source is suspect, its
positions do not extend the trail or the odometer.

If you return to BEST after checking a position in UGV mode, BEST continues from that position.

## The trail

- The trail is recorded for the current session only. It is not saved when the app closes.
- It survives a lost connection: the map, trail and odometer keep their last state.
- Very long trails keep only the most recent part (about 10 km).
- On a vehicle with Starlink the trail also records the sky state: stretches driven while the dish reported a
  blocked sky are drawn **red**, and stretches with no sky reading are drawn **grey**. Use this to reverse into
  ground where the link was known to be good.

## Zones

**ZONES** loads the DeepState frontline map. It is off at every start so nothing is downloaded until you ask.
While it loads the button shows **ZONES: …**. The data refreshes every hour while the overlay is on. If the
download fails, the last copy saved on this computer is used; **ZONES: ERR** (ЗОНИ: ПОМИЛКА) means no data
could be loaded at all.

## Fleet

When the **FLEET** button is shown, each click cycles OFF → ALL → ONLINE → OFFLINE. Each vehicle is drawn as a
dot with its name:

| Dot | Meaning |
|---|---|
| Green | Reported in the last 30 s. |
| Amber | Last report 30 s to 5 min ago. |
| Faded red | No report for 5 min or more (shown under OFFLINE). |

A dot is always the last *reported* position, not a live one.

## Settings › Map

![Map settings for operators](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-map.png)

Open **Settings › Map** (Налаштування › Мапа). Operators see two cards:

| Control | What it does |
|---|---|
| **Breadcrumb trail** (Слід руху) › **Trail width** (Ширина сліду) | Line width, 1–10 px (default 3). Use − / + or type a number. |
| **Trail colour** (Колір шляху) | Cyan, Magenta, Yellow, Orange or White. The preview shows it on light and dark terrain. Cyan and magenta stay visible on most satellite imagery. |
| **Tile cache** (Кеш тайлів) | Size on disk and number of map tiles saved on this computer, plus the folder path. |
| **Open folder** (Відкрити теку) / **Copy path** (Копіювати шлях) | Opens the cache folder in Explorer, or copies its path. |

Changes apply immediately. Map tiles you have viewed are kept in the tile cache, so areas you have already
looked at load again without a network connection.

Zoom start values and movement smoothing are admin-only and hidden for operators (see
[Engineer-Map-Starlink](Engineer-Map-Starlink)).

## Common problems

| Symptom | What to do |
|---|---|
| Map stays grey or keeps showing **Loading map** | New tiles need internet access. Areas viewed before load from the tile cache. Check the network ([Network](Operator-Network)). |
| No arrow on the map, coordinates say **No GPS data** | No GPS fix yet from the selected source. Try another source with the GPS source button. |
| Arrow stops moving for a few seconds in BEST | A new or suspicious position is being confirmed. Wait; if it persists, compare UGV and STARLINK. |
| HUD shows **SPOOFED** | One GPS source is jumping or disagrees with the other. Switch to BEST (or the source you trust) and compare both. |
| Arrow is amber or grey | Heading not trusted yet. With Starlink, drive a few straight stretches so it can learn; if it locked onto a wrong value, press **H**. |
| Map does not follow the UGV | It is in **Manual**. Click **Manual** to return to **Auto**, or use the crosshair to centre once. |
| **ZONES: ERR** | No zone data could be downloaded and none is saved on this computer. Try again when online. |
| Trail is gone | It is hidden (**TRAIL: OFF**), was cleared, or the app was restarted. |
