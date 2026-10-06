🇬🇧 **English**  ·  [🇺🇦 Українською](Engineer-UGV-UA)

# UGV settings

> **For:** Engineer (admin) · **Where:** Settings › UGV (Налаштування › НРК). The UGV rail item is visible in admin mode only.

The UGV panel reads and changes the flight controller (FC) configuration over MAVLink: parameters, serial ports, servo outputs, sensor calibration and motor tests. It also holds the app-side vehicle settings (battery %, armed-state display, MAVLink sources). It replaces most of what you would otherwise do in Mission Planner.

![UGV panel, Parameters tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-ugv-parameters.png)

> **Warning.** The five tabs in the **Vehicle · writes to the flight controller (Машина · записується в польотний контролер)** group change the vehicle itself. Writes apply immediately. Some take effect only after an FC reboot, and a wrong serial or servo value can drop the link or move the wheels. Use **Save to file…** before larger changes.

## Panel layout

**Vehicle strip.** The top strip shows the link state, firmware and parameter count, and the **Vehicle actions (Дії з машиною)**:

| Action | What it does |
|---|---|
| **Resync (Пересинхронізувати)** | Asks "Resync parameters?", then re-downloads all parameters from the vehicle. Channel mapping reverts to defaults until it finishes. Read-only for the FC. |
| **Save to file… (Зберегти у файл…)** | Saves the current parameter set to a `.param` file. If the download is incomplete, it asks first and marks the file PARTIAL. Read-only for the FC. |
| **Load from file… (Завантажити з файлу…)** | **Writes to the FC.** Opens a `.param`/`.params` file, compares it with the vehicle and asks **Apply parameters (Застосувати параметри)** with the count of values that differ. Only differing parameters are written. Progress shows as "Applying parameters… n/N". |
| **Reboot FC (Перезавантажити FC)** | **Reboots the FC.** Asks "Reboot the flight controller?". The link drops for about 10 s while it restarts. Don't reboot while driving. |

**Load from file…** refuses to run when no vehicle is connected, the vehicle is armed (the button is disabled), a parameter sync is still running, or another apply is in progress. The confirmation warns when the file came from an incomplete parameter set, from a different vehicle type, or from a different vehicle. It also lists parameters that this firmware doesn't have; those are skipped.

**Tab groups.** **Vehicle** tabs: **Parameters (Параметри)**, **Serial**, **Servo (Серво)**, **Calibration (Калібрування)**, **MAV inspector (MAV-інспектор)**. **This app · saved in the vehicle profile (Ця програма · зберігається у профілі машини)** tabs: **Battery (Батарея)**, **Arming (Армування)**, **Sources (Джерела)**. The app-side tabs send nothing to the FC, work with no vehicle connected and save as you edit.

## Connection states

![Downloading parameters](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-ugv-downloading.png)

| State | What you see | What works |
|---|---|---|
| **Not connected (Не під'єднано)** | "No vehicle on the link". Vehicle tabs show a blocked card. | Battery, Arming and Sources only. |
| **Downloading parameters (Завантаження параметрів)** | Progress `n / total`. A first download takes tens of seconds. Later connects load from cache. | Search, filters and vehicle actions return when it finishes. |
| **Partial sync (Часткова синхронізація)** | Amber banner: some parameters didn't arrive. Missing ones re-sync on the next connection. | Everything, but files saved now are marked PARTIAL. |
| **Connected (Під'єднано)** | Firmware and parameter count in the strip. | All tabs. |
| **Armed** | Amber pill "Armed · editing limited". | Parameter writes still go through and apply immediately. Servo edits, sensor calibration, motor tests and Load from file are blocked. |

![Not connected](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-ugv-notconnected.png)

## Parameters

1. Type in **Search name or description… (Пошук за назвою або описом…)**. Search looks at names, display names and descriptions.
2. Narrow with the filter: **All (Все)**, **Servo**, **RC** or **Serial**.
3. Click a row. The inspector on the right shows the description, range, units, the current value and the default.
4. Enter a **New value**. For a parameter with listed values, pick from the list or choose **Custom value…**. For a bitmask, tick the flags.
5. Click **Write to vehicle (Записати в машину)**. **Revert (Повернути)** discards your draft.

The table columns are **Name**, **Value**, **Units**, **Range** (or the number of options, or **flags**) and **Last write**. Last write shows the result of your write: **Sending…**, **Set ✓**, **No reply — may have applied**, or "FC changed it to …" when the FC stored a different value. A value outside the range turns red and is not sent.

## Serial

![Serial tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-ugv-serial.png)

One row per `SERIALn` port: **Port**, **UART** (with a DMA tag where the board has DMA), **Protocol**, **Baud**, **Options** and **Last write**. This tab writes the same parameters as the Parameters tab, so changes show in both places.

- Every protocol or baud change asks first, because the app can't tell which port carries its own link. If you change the port that the controller uses to reach the vehicle, the link drops until it reconnects with the new setting.
- Serial changes take effect after a vehicle reboot. After the first change, a banner offers an inline **Reboot FC**.
- SERIAL0 is the USB port. Its options don't apply. DMA ports handle high baud rates more reliably.

## Servo

![Servo tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-ugv-servo.png)

One row per servo output: channel, the live output in µs (about 5 Hz), **Function**, **Min**, **Trim**, **Max** and **Reversed**. The bar spans Min → Max, and the white tick is Trim.

- Edits write to the FC when you leave the field. There is no confirmation step.
- PWM range is 500–2200 and you must keep Min < Trim < Max. Otherwise the value is not sent.
- The **Function** picker is searchable (the FC's full function list).
- **Show unassigned (Показати непризначені)** also lists outputs with no function.
- Outputs above 16 never report a live value, because SERVO_OUTPUT_RAW carries 16 outputs.
- Disarm first. While armed, servo settings are blocked.

## Calibration

![Calibration tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-ugv-calibration.png)

These are one-command FC calibrations for a vehicle that stays where it is. ArduPilot's full 6-position accelerometer calibration is not offered. Each button asks for confirmation, sends the command and then shows the vehicle's answer (accepted, refused, or no response). All of them **write calibration data to the FC**. All are blocked while armed and on firmware that doesn't support them.

| Card | What it does | Requirement |
|---|---|---|
| **Accelerometer (Акселерометр)** → **Calibrate accelerometer** | Rewrites the accelerometer offsets from the current position. | Park level and keep still. Fails if the vehicle moves while it samples. |
| **Level (horizon trim) (Горизонт (трим))** → **Calibrate level** | Trims the horizon only. Use after mounting changes. | Needs a calibrated accelerometer. Otherwise the FC refuses with "trim over maximum of 10°". Run Accelerometer first. |
| **Gyroscope (Гіроскоп)** → **Calibrate gyroscope** | Re-measures the gyro bias. | Vehicle completely still for a few seconds. Fails on movement or vibration. |

**Motor test (Тест моторів).** This test spins a wheel so you can see which motor is on which output. **The wheels will turn.**

1. Lift the vehicle and tick **Wheels are off the ground (Колеса над землею)**. The tick is cleared when you leave the tab.
2. Set **Throttle · 5–25 %** and the **Direction** (**Forward** / **Reverse**).
3. Click **Test left motor** or **Test right motor** and confirm. Each test runs for 2 s and stops itself. Keep hands clear.

The motor outputs come from `SERVOn_FUNCTION`. After the test, the result line says whether the output's PWM moved. If no output moved, check `BRD_SAFETY_DEFLT` (0 on a bench board with no safety switch), reboot and retest. If a different output moved, the motor is driven by another output than `SERVOn_FUNCTION` suggests. If no SERVO_OUTPUT_RAW arrived, raise its rate in the MAV inspector.

## MAV inspector

![MAV inspector](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-ugv-inspector.png)

A live table of every MAVLink message type on the link, with the field values of the latest instance.

- Switch between **Received (Отримано)** (what the FC sends) and **Transmitted (Надіслано)** (what this app puts on the wire).
- Columns: **Message**, **ID**, **Count**, **Rate**. The summary line shows types, total messages and how many are unused.
- Tags (received only): **Unused** means the message is decoded, but nothing in the app reads it. **Unknown** means the message is outside the bundled MAVLink dialect (Dec 2021), so its fields can't be decoded.
- Select a message to see its fields. For a message the FC streams to the app, the details also offer rate control: **Request rate** in Hz, **Default** and **Stop**. **This sends a stream-rate request to the FC.** The FC may accept it and ignore it, so watch the Rate column. On firmware without message-rate support, the control is hidden.

The inspector only streams while its tab is open.

## Battery (app-side)

![Battery tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-ugv-battery.png)

For FCs that report the right voltage but the wrong %. Nothing is sent to the FC.

| Setting | What it does | Default / range |
|---|---|---|
| **Use voltage-derived % (Рахувати % за напругою)** | The HUD and fleet monitor compute % from the live voltage instead of the FC's %. | Off |
| **Pack voltage at 0 % (Напруга батареї при 0 %)** | Voltage that reads as empty. | 10.5 V · 5–200 |
| **Pack voltage at 100 % (Напруга батареї при 100 %)** | Voltage that reads as full. Must be above the 0 % value. | 12.6 V · 5–200 |

The **Now** tile previews the result from live data. Voltage sags under load, so the voltage-derived % under-reads while driving.

## Arming (app-side)

![Arming tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-ugv-arming.png)

**Arm command (Команда арму).**

| Setting | What it does |
|---|---|
| **Send COMMAND_LONG arm to the FC (Надсилати команду COMMAND_LONG arm до FC)** | Also sends the standard arm command, so the FC's own armed state follows. |
| **Force arm (skip prearm checks) (Форсований арм (оминути передстартові перевірки))** | Sends COMPONENT_ARM_DISARM with param2 = 21196, which tells the FC to **skip its prearm safety checks**. Bench use only. |

**Armed state shown in the HUD (Стан армування, що показується в HUD).** Display only: it doesn't change how the vehicle arms. With no conditions, the HUD uses the FC heartbeat's armed bit, which is right for every standard vehicle. **+ Add condition (Додати умову)** adds up to 4 conditions: a servo output or RC channel compare, an HTTP-JSON poll (URL, JSON path, poll interval), or the heartbeat armed bit. **Combine** sets how conditions join (All (AND) or Any (OR)). **If a source can't be read, show** sets the fallback (Armed, Disarmed, Last known or Unknown). The pill at the top shows the state the HUD shows now.

The heartbeat source and the command target are set on the Sources tab. The MANUAL_CONTROL bit mappings for the same vehicle profile are on Input › Complex behaviour. See [Engineer-Input](Engineer-Input).

## Sources (app-side)

![Sources tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-ugv-sources.png)

The Sources tab chooses which MAVLink board receives commands and which board's data the app trusts. Use it when more than one board shares the link.

| Section | Rows | Options |
|---|---|---|
| **Boards (Плати)** · where commands go | **Drive & arm (Рух і арм)** (arm · mode · sticks · link), **FC services (Сервіси FC)** (params · firmware · streams) | **Auto** (Drive & arm: same as FC services; FC services: prefer the real autopilot), a specific `sys / comp`, or broadcast to all boards (bench-unverified) |
| **Telemetry (Телеметрія)** · accept data from | Position, Battery, Attitude, Speed (VFR HUD), RC channels, Servo outputs, EKF / Nav, Status text and others | **Auto — any sender**, or a pinned `sys / comp` |

Each row shows a status pill (**Live**, **Check**, **Silent**, **No data**) and a detail line naming what is actually feeding it. "Bridge not reporting" means the MAVLink bridge hasn't sent its source report yet.

Every packet reaches every board on the link, and the address inside the packet decides which board acts. MANUAL_CONTROL has no component address, so all boards that share a system ID receive stick input. A pinned source that goes silent keeps its last value, and nothing replaces it.

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| Vehicle tabs show "Not connected" | No MAVLink vehicle on the link | Check General › Connection health (FC row) and the connection. See [Engineer-Troubleshooting](Engineer-Troubleshooting). |
| Stuck on "Downloading parameters" | Slow or lossy link on the first download | Wait. The first download takes tens of seconds. If it ends as **Partial sync**, use **Resync** when the link is better. |
| **Load from file…** is greyed out or refuses | Vehicle armed, sync not finished, or no vehicle | Disarm, wait for the sync, then retry. |
| Link dropped after a serial change | The changed port carried the app's own link | Restore the old protocol/baud from another link (e.g. USB), or match the other end to the new rate. |
| Serial change has no effect | Serial changes need a reboot | Use **Reboot FC** when the vehicle is safe. |
| Servo edit not sent | Min/Trim/Max out of order or outside 500–2200, or vehicle armed | Keep Min < Trim < Max, disarm. |
| Level calibration refused ("trim over maximum of 10°") | Accelerometer not calibrated | Run **Calibrate accelerometer** first. |
| Motor test: no output moved | Safety switch default on a bench board | Set `BRD_SAFETY_DEFLT` to 0, reboot, retest. |
| HUD shows the wrong armed state | Custom armed-state conditions or the wrong heartbeat source | Remove the conditions on Arming, check the **Drive & arm** source on Sources. |
| Telemetry row shows **Silent** | A pinned source stopped sending | Pin another board or switch back to **Auto — any sender**. |
