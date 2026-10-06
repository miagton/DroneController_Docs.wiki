🇬🇧 **English**  ·  [🇺🇦 Українською](Engineer-Input-UA)

# Controller setup

> **For:** Engineer (admin) · **Where:** Settings › Input (Налаштування › Керування)

The Input panel connects the operator's USB transmitter or joystick to the vehicle: which stick drives what, how the sticks are calibrated, which switches trigger actions, what the HUD's on-screen buttons send, and how stick values are shaped before they go on the wire. Operators see the first three tabs; this page covers all seven.

![Input panel, Controller tab in admin mode](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-input-controller.png)

## Tabs and the header

The tabs come in two groups. **Everyone (Усі)**: **Controller (Контролер)**, **Bindings (Прив'язки)**, **Monitor (Монітор)**. **Admin (Адмін)**: **Legacy rules (Застарілі правила)**, **Virtual buttons (Віртуальні кнопки)**, **Tuning (Тюнінг)**, **Complex behaviour (Складна поведінка)**. If an operator somehow requests an admin tab, the panel opens Controller instead.

The pill in the header shows the controller state. The app polls it twice a second:

| Pill | Meaning |
|---|---|
| `<name> · N axes · N buttons` (green) | A controller is connected and all four stick axes are bound. |
| `<name> · not calibrated` (не відкалібровано, amber) | A controller is connected, but at least one mandatory stick axis is unbound. |
| **No controller (Немає контролера)** (red) | No USB HID transmitter or joystick detected. |

## Controller tab

![Controller tab with live input](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-input-controller-live.png)

**Controller (Контролер) card.** Shows the active radio name, a **Ready (Готово)** or **Needs calibration (Потребує калібрування)** status, and three facts:

| Fact | What it shows |
|---|---|
| **Profile (Профіль)** | The transmitter profile in use. |
| **Calibrated (Відкалібровано)** | Bound controls out of the total for this radio, e.g. `12 / 12`. |
| **Input (Керування)** | **HW + on-screen (Залізо + екранні)** or **HW only**, from the input source setting below. |

The button reads **Recalibrate (Перекалібрувати)**, or **Calibrate now (Відкалібрувати зараз)** when the sticks are not calibrated. It opens the calibration wizard (see below). The wizard needs a connected controller.

![Controller tab, sticks not calibrated](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-input-needscal.png)

When the sticks are not calibrated, the card warns: "The sticks aren't calibrated yet — the vehicle won't respond to them until you do."

**Stick mapping (Призначення стіків).** Four slots: **Left stick X (Лівий стік X)**, **Left stick Y**, **Right stick X**, **Right stick Y**. Each has a picker for the action it drives (Throttle, Roll, Pitch, Yaw). If you pick an action that another slot already has, the other slot is cleared and shows "Cleared — that action moved to another stick".

**Override control channels (Перевизначення каналів керування).** With the toggle off, the card shows the RC channels the app drives on: the FC's `RCMAP_*` parameters, or built-in defaults if the FC does not report them. Turn it on to type your own Throttle / Roll / Pitch / Yaw channel numbers (1–18). These channels are used in **RC override** control mode. An out-of-range value turns red and is not sent. Use this only for a vehicle whose firmware does not publish `RCMAP_*`.

**Input source & raw data (Джерело вводу та необроблені дані)** (admin). The **Input source (Джерело вводу)** picker:

| Option | Effect |
|---|---|
| **On-screen + hardware (Екранні + апаратні)** | The HUD shows on-screen sticks when no hardware controller is used. |
| **Hardware only (Лише апаратні)** | The HUD shows no sticks until a controller is connected. |

**Live input (Ввід наживо)** shows both stick positions and the four axis values **after mapping**, from -1 to +1. **Raw HID input (Необроблений HID-ввід)** shows the data **before mapping**: the last moved control, HID buttons 0–31, and axes CH1–8 (±32767). Below it, **MANUAL_CONTROL output (Вихід MANUAL_CONTROL)** shows the staged axes (-1000 … +1000) and the button bits the app is sending. The FC never echoes buttons back, so this is the app's intent only, not a confirmation.

## Calibration wizard

![Calibration wizard intro](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/calibration-intro.png)

Calibration records two things per control: which physical control is bound to it, and whether it is inverted. It does not measure endpoints or detents, because every axis is already normalised to -1…+1.

1. Click **Recalibrate (Перекалібрувати)**. The **Calibrate your controller (Відкалібруйте контролер)** modal opens. Click **Start calibration (Почати калібрування)**.
2. For each step, move the highlighted control through its full range. The prompt names the control and what to do (move the stick up and down, flick the switch through its positions, press the button, sweep the slider).
3. When input is detected, check the direction on the meter. If pushing the control shows a negative value where it should be positive, turn on **Invert axis (Інвертувати вісь)**. Then click **Next → (Далі →)**. If the wrong control was captured, click **Rebind (Перепризначити)** to redo just that step.
4. When all steps are done, the summary lists each control as calibrated, inverted or skipped. Click **Done (Готово)**, or **Redo (Повторити)** to run it again.

![Calibration step](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/calibration-step.png)

- The steps follow the active radio. For the RadioMaster TX12 profile they are the four stick axes (R-Y, R-X, L-Y, L-X), then SB, SC, SE, SF, A, B, S1 and S2.
- The four stick axes are mandatory and cannot be skipped. The extras can be skipped with **Skip this control (Пропустити)**, because whether they reach the PC depends on the transmitter's model setup. Skipping leaves that control's existing binding untouched.
- If two steps capture the same control, the wizard warns "Same control as …". Check the transmitter model setup (two controls on one channel), or Rebind.
- **Cancel (Скасувати)** or the close button restores the previous bindings and invert settings. Nothing is changed unless you finish the run.

## Bindings tab

![Bindings tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-input-bindings.png)

Bindings attach actions to a physical control on the active transmitter. Operators can view this tab. Only admins can add, change or rebind.

- **Transmitter (Пульт)** picker: **Auto (detect)** or a specific radio. With no radio connected the tab says it is showing the remembered profile.
- **Download EdgeTX model (.yml) (Завантажити модель EdgeTX (.yml))** saves the shipped EdgeTX model file for the active radio to a location you choose.
- **Controls (Органи керування)**: click a control in the list or on the 3D model. A dot marks it calibrated (green) or not calibrated (amber).
- The detail card shows the control's actions. **Rebind (Перепризначити)** captures a new physical control and needs the radio connected. **Invert direction (Інвертувати напрямок)** flips the control.
- **Add action (Додати дію)** adds a rule: **When (Коли)** `<control>` + a trigger, then the action. Triggers:

| Trigger | Sends |
|---|---|
| **Enters (Входить у)** + position (Up / Mid / Down) | Once, on entering the position. |
| **While in (Поки у)** + position | Continuously while the switch is in that position. |
| **On click (При натисканні)** | Once per click. |
| **While held (Поки утримується)** | While held. Stops on release. |

Actions need a calibrated control. Stick axes drive the vehicle, so they cannot trigger actions. Pick a switch, button or slider instead. Rules are saved for this transmitter only.

## Monitor tab

![Monitor tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-input-monitor.png)

The Monitor tab shows what the vehicle receives and outputs, read over MAVLink. It does not read the USB radio.

| Section | Source |
|---|---|
| **Link (Зв’язок)** / **Channels (Канали)** / **RSSI** | RC link status, channel count and RSSI reported by the FC. |
| **RC input (Вхід RC)** | What the receiver gives the FC (RC_CHANNELS), CH1–CH18, µs. |
| **Servo outputs (Виходи серво)** | The PWM the FC actually drives (SERVO_OUTPUT_RAW), OUT1–OUT16, µs. |

Use it to confirm that a stick or virtual button actually moves a channel on the vehicle.

## Legacy rules (admin)

![Legacy rules tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-input-legacy-rules.png)

The older global rule list: **action ← any control**, the same for every transmitter. New setups should use Bindings. Each card shows the action, **Detect (Визначити)** to capture a control, **Bound to (Прив'язано до)** with a live bar, and a state: **Unbound**, **Firing** or **Idle**. If several rules share a control, a `×N shared` chip appears.

Turn on **Advanced view (Розширений вигляд)** to get **Add rule (Додати правило)**, delete, and per-rule pickers for **Behaviour**, target position, action, payload and **Invert**. Behaviours: **Always send**, **On click**, **While held**, **On entering a position**, **While in a position**. Deleting a rule asks first and takes effect immediately. With no controller connected, the rules are kept but are not shown.

## Virtual buttons (admin)

![Virtual buttons tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-input-virtual-buttons.png)

Virtual buttons are on-screen HUD buttons that send a value. Click **+ Add virtual button (Додати віртуальну кнопку)**. When the list is empty you can start from a template: **Relay on/off** (FC relay 0, toggle), **Servo position** (servo 9, toggle 1100 ↔ 1900) or **Arm switch** (MANUAL_CONTROL bit 6, tap). Every field stays editable.

Each card has five sections.

**1 · What it drives.** **Action type (Тип дії)** and its target:

| Action type | Target | Notes |
|---|---|---|
| **RC override (PWM) (Перехоплення RC (PWM))** | RC channel 1–18 | Lapses: about 250 ms after the last send, the channel returns to the FC's own RC input. |
| **Servo output (PWM) (Вихід серво (PWM))** | Servo channel | Latches: the vehicle keeps the last value until something sends another. |
| **FC relay (Реле FC)** | Relay number | MAV_CMD_DO_SET_RELAY. 0 = off, non-zero = on. Latches. |
| **ArduPilot aux function (Допоміжна функція ArduPilot)** | Aux function id | MAV_CMD_DO_AUX_FUNCTION, switch position 0/1/2. Latches. |
| **Joystick button bit (Біт кнопки джойстика)** | MANUAL_CONTROL bit | Only sent while the control type is Manual Control. Bits clear themselves. |
| **Joystick axis (Вісь джойстика)** | Pitch / Steering / Throttle / Yaw | Wire value -2000..2000, 0 = neutral. Lapses: about 250 ms after the last send, the axis returns to the stick. |

If you put an RC button on a channel that is mapped to a drive axis, the card warns that it fights the sticks. Pick a free channel.

**2 · How the operator uses it.** **Hold while pressed (Утримувати, поки натиснуто)**: sent while the finger is down, repeated every 50 ms. **Toggle (Перемикач)**: sent from the first click until the second. **Tap (Короткий натиск)**: sent once. **Multi-position stepper (Багатопозиційний селектор)** turns the button into a segmented selector with one value per position.

**3 · Which values go out.** Three cells: **At rest / link-up**, **Pressed**, **On release**. At rest and On release each have a switch. The card states in plain words what will be sent and warns about traps, for example a latching servo that stays at its last value because no rest or release value is set. A resting value of 0 is never sent for RC or servo. RC and servo values are clamped to the virtual-button PWM range set on the Tuning tab. **Advanced** timing appears when release or resting is on: release hold time, holding the release value as the off state, and sending the resting value only until the first press.

**4 · When it is allowed.** Optional guard rules. Each rule reads another virtual button (**is pressed** / **is NOT pressed**), an RC channel or a servo output (`=`, `!=`, `<`, `<=`, `>`, `>=`, **in range**). Rows join with AND / OR, and a read-back line shows the evaluation order. A blocked button sends nothing and releases what it held. No rules means the button is always active.

**5 · How it looks on the HUD.** Label, tooltip (empty = none) and icon.

The card header shows the live value and where it comes from: confirmed by the FC, sent but not confirmed, or no telemetry. On the HUD, **HW** means a physical control currently owns the channel and the button's presses are dropped. **TX** means this app is commanding the channel.

## Tuning (admin)

![Tuning tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-input-tuning.png)

Values save per configuration as you edit them. A blue dot marks a value changed from its default. **All defaults (Усі типові)** resets them. Tuning applies to hardware and on-screen sticks, in both control modes.

| Setting | What it does | Default / range |
|---|---|---|
| **Smoothing (Згладжування)** | How gradually output eases toward the stick when you push out. Letting go is always instant. Try about 1 if a UGV won't reverse on a quick flick. | 0 (off) · 0–20 units/s |
| **Dead zone (Мертва зона)** | How far the stick must leave centre before it counts. Fallback for every axis. | 0.05 · 0–0.3 |
| **Per axis (Для кожної осі)**: Invert, Dead zone, **Response curve (Крива відгуку)** | Invert flips one axis. A per-axis dead zone overrides the global one (blank = global). Drag the three curve dots: below the line is gentler near centre, above gives more response early. The ends are fixed. | Linear |
| **Speed gears (Передачі швидкості)** | Multiplier per gear the operator can pick. Optional per-axis overrides per gear (blank = Main). | 3 gears: 0.33 / 0.67 / 1.0 · 0.05–1.0, up to 8 |
| **Channel ranges (Діапазони каналів)** | MANUAL_CONTROL values at full reverse / centre / full forward, per axis. A wrong Neutral makes a centred stick drive. | -1000 / 0 / 1000 · ±2000 |
| **RC drive PWM (PWM приводу RC)** | PWM on the four drive channels in RC override. Shift Neutral for an ESC whose stop isn't at 1500. | 1000 / 1500 / 2000 · 500–2500 |
| **Virtual button min / max PWM** | Bounds for RC/servo virtual-button values only. Raise Max for a relay that arms high. | 1000–2000 · 1–65534 |
| **Send interval (Інтервал надсилання)** | How often control packets go out. About 16 ms is the per-frame floor. | 25 ms · 10–200 |
| **Staged arming (Ступеневий арм)** | For ESCs that need small values first: when an axis crosses centre, the sent value is held at each stage's Value for its Ms. Releasing the stick cancels immediately. Only the single-stage Throttle / Negative recipe (Value 0.06, Ms 120) is field-tested. | Value 0–0.5 · Ms 1–500 · up to 8 per direction |
| **Axis remaps (Перепризначення осей)** | Per firmware, which stick axis feeds each MANUAL_CONTROL slot, with a Scale (negative inverts). A slot left at None is sent as neutral. Setting every slot to None deletes the map. | No map = no remap |

Bench-test Channel ranges, RC drive PWM and Staged arming with the wheels off the ground.

## Complex behaviour (admin)

![Complex behaviour tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-input-complex.png)

This tab defines what an operator action does on the wire.

**MANUAL_CONTROL button bits (Біти кнопок MANUAL_CONTROL)** maps an action to a bit (0–31) in the MANUAL_CONTROL message. Modes: **Momentary (Імпульсна)** sends a pulse. **Latched (З фіксацією)** stays set and clears the other latched bits. **Toggle (Перемикач)** flips the bit. Up to 8 rows. Add with **+ Add mapping (Додати призначення)**.

**Combined commands (Комбіновані команди)** sends an extra value together with an action: target **RC channel (Канал RC)**, **Servo**, or **MC axis** (0 = pitch, 1 = steer, 2 = throttle, 3 = yaw), with an index and a value. The value is held until it changes. A value of 0 releases it. For press/release behaviour, create two rows. Up to 4 rows. Add with **+ Add command (Додати команду)**.

The arm settings for the same vehicle profile are on the UGV panel's Arming tab. See [Engineer-UGV](Engineer-UGV).

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| Header pill shows **not calibrated**; the vehicle ignores the sticks | A mandatory stick axis is unbound | Run **Recalibrate** and finish all four stick steps. |
| A stick drives the wrong function | Stick mapping is wrong | Fix it in **Stick mapping** on the Controller tab. |
| An axis works backwards | Calibration captured it inverted, or the vehicle is wired mirrored | Re-run calibration and set **Invert axis**, or use **Invert** for that axis on the Tuning tab. |
| Wizard warns "Same control as …" | Two transmitter controls share a channel in the EdgeTX model | Fix the transmitter model mixes, or download the shipped model with **Download EdgeTX model (.yml)**. |
| A switch does nothing | Control not calibrated (skipped), no action bound, or a stick axis chosen | Calibrate it, then bind an action on **Bindings** to a switch, button or slider. |
| Virtual MANUAL_CONTROL button shows OFF · NOT IN MANUAL | Control type is RC override | MANUAL_CONTROL bits are sent only in Manual Control mode. Switch the control type, or use an RC/servo action. |
| An RC virtual button's effect disappears after a moment | RC override lapses about 250 ms after the last send | Use Hold or Toggle so it is re-sent, or use a servo output if it must latch. |
| Vehicle creeps with the stick centred | Neutral is wrong for this ESC | Adjust Neutral in **Channel ranges** (Manual Control) or **RC drive PWM** (RC override), not the curve. |
| UGV won't reverse on a quick stick flick | ESC needs a reverse nudge | Set **Smoothing** to about 1, or add a Throttle / Negative **Staged arming** stage. Bench-test first. |
