🇬🇧 **English**  ·  [🇺🇦 Українською](Operator-Start-UA)

# Getting started (operator)

> **For:** Operator · **Where:** the app opens on the main driving screen; **SETUP (ОПЦІЇ)** in the top bar opens Settings

DroneController is the operator console for driving a UGV (unmanned ground vehicle) over Starlink and a
WireGuard tunnel. It shows the vehicle's cameras, telemetry and position, and sends your controller or
on-screen stick input to the vehicle.

![Main driving screen](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/hud.png)

## The screen at a glance

| Area | What it is | Details |
|---|---|---|
| Top bar | Status, time, battery, GPS, heading, link, arming, mode, joystick, recording, motors, **SETUP** | [HUD](Operator-HUD) |
| Main window | The main camera stream (or the map, when you maximize it) | [Video](Operator-Video) |
| Stream badge | Small pill at the top of a stream: name, number, transport (RTSP / WebRTC / SRT / UDP), ping | [Video](Operator-Video) |
| Right panel | ARM, control mode, gear, show/hide toggles, substream switches | [HUD](Operator-HUD) |
| Left panel | Virtual buttons an engineer has set up (relay, servo and similar) | [HUD](Operator-HUD) |
| On-screen sticks | Two touch/mouse sticks, shown when no hardware controller is plugged in | [Driving](Operator-Driving) |
| Speed pill | Speed and the mission odometer, bottom centre | [HUD](Operator-HUD) |
| Mini map | Bottom right; click it to maximize | [Map](Operator-Map) |

The arrow buttons at the far left and far right of the top bar slide the left and right panels in and out.

## Settings

Click **SETUP (ОПЦІЇ)** in the top bar. The settings window has a rail on the left:

![Settings window, operator view](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-settings-window.png)

| Rail item | Ukrainian label | What you do there |
|---|---|---|
| General | Загальне | Language, Short intro, connection health, recording folder ([General](Operator-General)) |
| Network | Мережа | Check that the console reaches the vehicle and cameras ([Network](Operator-Network)) |
| Streaming | Стрімінг | Turn camera streams on or off ([Video](Operator-Video)) |
| Input | Керування | Controller, stick mapping, calibration ([Driving](Operator-Driving)) |
| WireGuard | WireGuard | Tunnel status ([Network](Operator-Network)) |
| Map | Мапа | Trail look and map tile cache ([Map](Operator-Map)) |
| Starlink | Starlink | Dish status ([Network](Operator-Network)) |
| Exit | Вийти | Close the app (asks **Confirm Exit (Підтвердити вихід)** first) |

The **UGV (НРК)** and **Admin (Адмін)** items only appear in admin mode.

## Start-up

When the app starts:

1. An intro animation plays.
2. A progress bar walks through the start-up steps, from **Starting application… (Запуск застосунку…)**
   through loading settings, checking the firewall and network ports, connecting to the flight controller,
   map, video, vehicle control, recording and diagnostics, to **Ready. (Готово.)**. A step that fails shows
   "… failed — continuing" and start-up carries on.
3. The main screen appears. A small pill bottom-centre reads **Almost there (Майже готово)** while the
   flight controller and the map finish loading. Each item turns teal when it is ready; the pill then says
   **Ready. (Готово.)** and fades out.

![Start-up intro](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/lifecycle-intro.png)

![Start-up progress](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/lifecycle-startup.png)

You can start working while the pill is still showing; it only tells you what is still loading.

## Exit

Click **Exit (Вийти)** on the settings rail and confirm. One of three exit animations plays at random (FPV
strike, rollover or mine; never the same one twice in a row). Then the shutdown steps run (stopping
recording, closing the WireGuard tunnel, closing the video pipelines, saving settings and so on) and the
window closes on **Goodbye. (До побачення.)**. A running recording is stopped as part of shutdown.

| FPV strike | Rollover | Mine |
|---|---|---|
| ![FPV strike](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/lifecycle-exit-fpv.png) | ![Rollover](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/lifecycle-exit-rollover.png) | ![Mine](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/lifecycle-exit-mine.png) |

## Skip the animations

**Settings › General › Short intro (Скорочена заставка)**, "Skip the start and exit animations". With it on,
the intro and exit animations are skipped; the start-up and shutdown steps still run. The setting is kept
on this computer and takes effect from the next start.

## Change the language

**Settings › General › Language (Мова)**. Pick a language from the list; each one is shown in its own
language. Labels switch immediately. The screenshots in this guide show the Ukrainian interface.

## Operator and admin

By default the app runs in **operator** mode: you drive, watch video and check the link, and settings that
change how the vehicle or the streams are built are hidden. **Admin** mode is for the engineer who prepares
the unit. It is unlocked with a password: **Settings › General › Admin access (Доступ адміна) › Enable
admin… (Увімкнути адміна…)** opens the password popup; **Unlock (Розблокувати)** confirms.

In admin mode extra rail items (UGV, Admin) and extra tabs appear, and an amber **Admin mode (Режим адміна)**
badge shows in the page header. If you see it and did not expect it, turn it off with **Turn off admin
(Вимкнути адміна)** in the same place. Engineers: see [Getting started (engineer)](Engineer-Start).

## Common problems

| Symptom | What to do |
|---|---|
| The pill stays on **Almost there** | The flight controller or the map has not finished. Check **CONNECTED** in the top bar and [Network](Operator-Network). |
| A start-up step says "failed — continuing" | The app keeps going. Check **Settings › General** connection health ([General](Operator-General)). |
| A Windows firewall prompt appeared at start | Allow it. If you decline, some network features may be unavailable. |
| The animations take too long | Turn on **Short intro (Скорочена заставка)**. |
| A tab or rail item from this guide is missing | It is admin-only. Ask your engineer. |
| Labels are in the wrong language | **Settings › General › Language (Мова)**. |
