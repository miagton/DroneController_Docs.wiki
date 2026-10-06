🇬🇧 **English**  ·  [🇺🇦 Українською](Operator-General-UA)

# General settings and recording

> **For:** Operator · **Where:** **Settings › General** (Налаштування › Загальне), the first entry of the settings rail

The General page holds the language, the startup animation, the health of the app's helper services, input
and sound switches, and where your video recordings are saved. It is also the first place to look when something
"just stopped working".

![General settings](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-general.png)

## Configuration

| Control | What it does |
|---|---|
| **Active configuration** (Активна конфігурація) | The configuration the console runs on. Change it only when told to. |
| **Preset** (Пресет) | The preset loaded into that configuration. Change it only when told to. |
| **Language** (Мова) | English or Українська. The interface switches immediately. |
| **Short intro** (Скорочена заставка) | Skips the start and exit animations. Saved on this computer. |

The line in the top-right corner shows the app, launcher and Unity versions. If a newer build has been installed
it adds an amber note "… installed, restart to apply".

## UGV card

Shows whether the UGV is **Connected** (Під'єднано), **Waiting** (Очікування) or **Disconnected** (Відключено),
and the vehicle's **Firmware** (Прошивка), **System ID** and **Unique ID** (Унікальний ID). The unique ID
appears only after the flight controller has sent it.

## Connection health

**Connection health** (Стан з’єднань) lists the helper services the app runs in the background:

| Service | What it is |
|---|---|
| **Flight controller (MAVLink)** (Польотний контролер (MAVLink)) | The bridge between the app and the vehicle's flight controller. |
| **Starlink relay** (Ретранслятор Starlink) | Reads the Starlink dish for the Starlink page and the map. |
| **Talkback (go2rtc)** (Зворотний зв’язок (go2rtc)) | Runs talkback (your audio back to the camera side). |
| **Recording (OBS)** (Запис (OBS)) | The bundled recorder. |
| **WireGuard tunnel** (Тунель WireGuard) | Tunnel status only (the app does not restart it). |

| Column | Meaning |
|---|---|
| **Link** (Зв’язок) | Whether the app is linked to that helper: **Connected**, **Connecting…**, **Disconnected**, or **Fixing…** while a fix runs. |
| **Data** (Дані) | What the helper reports, for example **Ready**, **No data** (Немає даних), **no tunnel selected** (тунель не вибрано). |
| **Process** (Процес) | **Running** (Працює) or **Stopped** (Зупинено). |

The header shows a summary such as "3 ok · 1 need attention". The app already restarts a helper on its own when
its link drops.

**Fix app state** (Відновити стан застосунку) restarts all the helper processes and reconnects them, including
ones that look connected. Streams pause for a few seconds. Use it when video, telemetry, talkback or recording
stops and does not come back by itself.

The **Starlink relay** row says whether the app gets readings from the dish; it does not say the UGV is
controllable. For the link itself see [Network](Operator-Network).

## Input and audio

![More General settings](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-general-more.png)

| Control | What it does |
|---|---|
| **Input active in menu** (Керування активне в меню) | On: your joystick commands still reach the UGV while a settings menu is open. Off: input stops while a menu is open. |
| **Enable audio** (Увімкнути звук) | Telemetry alerts and warning tones from the app. This is not the camera sound; camera audio is switched per video window (see [Video](Operator-Video)). |

## Video recording

The **Video recording** (Відеозапис) card shows whether the recorder is connected (**Recorder connected** /
**Recorder offline**), **Today’s folder** (Тека за сьогодні), where today's recordings go, and **Open folder**
(Відкрити теку) to open it in Explorer. Recordings are sorted into one folder per day.

Recording is done by the OBS copy bundled with the app. Start and stop it with the record button in the HUD
top bar:

| Button label | Meaning |
|---|---|
| **READY** (ГОТОВО) | Recorder connected, not recording. Click to start. |
| **REC** (ЗАПИС) | Recording. Click to stop. |
| **BUSY** (ЗАЙНЯТО) | Starting or stopping; wait. |
| **DISCONNECTED** (ВІДКЛЮЧЕНО) | The recorder is not connected. Check the **Recording (OBS)** row and use **Fix app state** if it stays down. |

A recording that is still running when you exit the app is stopped as the app closes.

## Other cards

| Card | What it does |
|---|---|
| **Import settings** (Імпорт налаштувань) | Loads a settings file exported from another console. Your current settings are replaced. Use only when told to. |
| **Admin access** (Доступ адміна) | **Enable admin…** (Увімкнути адміна…) asks for the admin password and unlocks admin settings in every panel. |
| **Display** (Дисплей) | vSync and target frame rate. Leave as is unless the picture stutters. |

## Common problems

| Symptom | What to do |
|---|---|
| A row in Connection health stays amber or **Disconnected** | Press **Fix app state** and wait a few seconds. |
| Video, talkback or telemetry froze | **Fix app state**. Streams pause briefly while helpers restart. |
| **WireGuard tunnel** row says **no tunnel selected** | Select and activate a tunnel on the WireGuard page ([Network](Operator-Network)). |
| Record button shows **DISCONNECTED** | Check the **Recording (OBS)** row; press **Fix app state**. |
| Cannot find a recording | **Open folder** in Video recording; older recordings are in the neighbouring date folders. |
| No warning tones | Turn on **Enable audio**. |
| UGV ignores the joystick while settings are open | Turn on **Input active in menu**. |
| App takes long to start or close | Turn on **Short intro**. |
