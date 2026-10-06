🇬🇧 **English**  ·  [🇺🇦 Українською](Operator-Driving-UA)

# Driving: controller and on-screen sticks

> **For:** Operator · **Where:** **Settings › Input (Налаштування › Керування)**, tabs **Controller (Контролер)**, **Bindings (Прив'язки)**, **Monitor (Монітор)**

You drive with a hardware transmitter or joystick over USB (for example a RadioMaster TX12) or, without one,
with the two on-screen sticks on the HUD. This page covers connecting the controller, checking it and running
the calibration wizard.

![Input, Controller tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-input-controller.png)

## Hardware controller or on-screen sticks

- **Plugged-in controller:** it drives the four stick axes and the on-screen sticks hide. Its switches,
  buttons and sliders work too.
- **Nothing plugged in:** the HUD shows the on-screen sticks and they drive the vehicle. Drag the knob with
  the mouse or touch.

The **JOYSTICK (ДЖОЙСТИК)** block in the HUD top bar shows whether a controller is detected. If an engineer set
the input source to hardware only, the HUD shows no sticks at all until a controller is connected.

**Invert Control (Інверсія керування)** in the HUD right panel reverses all four stick axes, for example while
you drive on the rear camera. See [HUD](Operator-HUD).

## Connect the controller

1. Plug the transmitter or joystick into the laptop over USB.
2. Open **Settings › Input (Керування)**. The pill at the top right shows the controller:
   - green: "RadioMaster TX12 · N axes · N buttons (осей · кнопок)", ready to drive;
   - amber: "… · not calibrated (не відкалібровано)", run the calibration;
   - red: **No controller (Немає контролера)**.
3. The controller is picked up automatically. Its saved calibration and bindings come back when you plug it in
   again.

![No controller connected](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-input-nodevice.png)

With no controller the right side shows **No controller connected (Контролер не під'єднано)** and "Meanwhile the
HUD shows on-screen sticks." Stick mapping and channel override stay editable.

## Controller tab

| Part | What it shows / does |
|---|---|
| **Controller (Контролер)** card | Name and state: **Ready (Готово)** or **Needs calibration (Потребує калібрування)**. Facts: **Profile (Профіль)**, **Calibrated (Відкалібровано)** "N / 12" controls, **Input (Керування)**: **HW + on-screen (Залізо + екранні)** or **HW only (Лише залізо)**. |
| **Recalibrate (Перекалібрувати)** / **Calibrate now (Відкалібрувати зараз)** | Opens the calibration wizard. |
| **Stick mapping (Призначення стіків)** | Which stick axis drives **Throttle (Газ)**, **Roll (Крен)**, **Pitch (Тангаж)** and **Yaw (Рискання)**. Picking an action already used on another stick moves it and clears the other one ("Cleared — that action moved to another stick"). |
| **Override control channels (Перевизначення каналів керування)** | Off: shows the RC channels the flight controller reports. On: set your own channels (1–18). Saved as you go; an out-of-range number turns red and is not sent. Change only if your engineer tells you to. |
| **Live input (Ввід наживо)** | The two sticks as the app sees them, and Throttle / Roll / Pitch / Yaw after mapping (-1 … +1). Move the sticks to check direction. |
| Raw HID input | The controller's raw buttons and axes before mapping. Useful when a control "does nothing". |

The **Input source & raw data** card is admin-only.

## What "needs calibration" means

![Controller needs calibration](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-input-needscal.png)

The controller counts as calibrated once all four stick axes are bound. If any of them is not, the card and the
pill turn amber and the hint says "The sticks aren't calibrated yet — the vehicle won't respond to them until
you do." Run the wizard. Switches, buttons and sliders are optional: **Calibrated 8 / 12** with the four sticks
done is still drivable.

## Run the calibration wizard

Click **Recalibrate (Перекалібрувати)** or **Calibrate now (Відкалібрувати зараз)**. It takes about a minute.

![Calibration intro](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/calibration-intro.png)

1. **Calibrate your controller (Відкалібруйте контролер)**: "4 required axes, then optional switches, buttons
   and sliders". Click **Start calibration (Почати калібрування)**.
2. For each control the title says **Move *X* through its full range** and the step strip at the top shows where
   you are (R-Y, R-X, L-Y, L-X, then switches, buttons and sliders). The status line reads **WAITING FOR INPUT**
   and tells you what to do: move the stick up & down or left & right, flick the switch, press the button,
   sweep the slider.

   ![Calibration step](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/calibration-step.png)

3. When the app detects the control it shows **Input detected — check the direction (Ввід виявлено — перевірте
   напрямок)** with a live meter. Push the stick up (or right). If the value goes negative, turn on **Invert
   axis (Інвертувати вісь)**. Then click **Next → (Далі →)**.
4. Wrong control picked up? Click **Rebind (Перепризначити)** to repeat the current step.
5. Optional controls (switches, buttons, sliders) have **Skip this control (Пропустити)**. Skipping leaves that
   control's existing binding as it was. The four stick axes cannot be skipped.
6. If two controls land on the same channel the wizard warns "Same control as … — check your transmitter's
   model setup, or Rebind". Fix the model on the transmitter or rebind.
7. **Calibration complete (Калібрування завершено)** lists every control: calibrated, calibrated · inverted,
   skipped, unchanged or not set. Click **Done (Готово)**, or **Redo (Повторити)** to start again.

**Cancel (Скасувати)** or × at any point restores the previous calibration exactly as it was. The new
calibration is kept only when you reach the end of the wizard.

## Bindings tab

![Bindings tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-input-bindings.png)

A reference of what each physical control does. Click a control on the 3D model or in the **Controls** list to
see its **Actions (Дії)**, for example "When Switch SC enters Down → Toggle arm". A yellow dot means the control
is **Not calibrated (Не відкалібровано)**, green means calibrated.

- **Transmitter (Пульт)**: which radio's saved profile is active. **Auto (detect) (Авто (визначити))** follows the
  connected radio. Without a radio connected the tab shows the remembered profile.
- Adding or changing actions, **Rebind** and **Invert direction** here are admin-only ("Admin access is needed to
  add or change actions"). See [Input (engineer)](Engineer-Input).

## Monitor tab

![Monitor tab](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/op-input-monitor.png)

What the vehicle itself receives and outputs, read over MAVLink, not from the USB radio:

- **Link (Зв’язок)**, **Channels (Канали)** and **RSSI** tiles.
- **RC input (Вхід RC)**: CH1–CH18 as the flight controller receives them, in µs around 1500.
- **Servo outputs (Виходи серво)**: OUT1–OUT16, the PWM the flight controller actually drives.

A channel that is not sent shows "—". Use it to confirm a stick or switch really reaches the vehicle.

## Common problems

| Symptom | What to do |
|---|---|
| Pill says **No controller** with the radio plugged in | Re-plug the USB cable and wait a second; detection is automatic. If it still does not appear, ask your engineer. |
| Pill is amber, **Needs calibration** | Run the wizard; all four stick axes must be bound. |
| Stick moves the wrong way | Recalibrate and turn on **Invert axis** for that stick, or check **Invert Control** on the HUD is off. |
| Two controls do the same thing | The wizard's "Same control as …" warning: fix the transmitter model or rebind. |
| Live input moves but the vehicle does not | Check **Monitor**: if RC input does not change, check the link ([Network](Operator-Network)) and the ARMING and MODE blocks on the HUD. |
| A switch "does nothing" | Look it up in **Bindings**. "No actions on this control" means none is configured; ask your engineer. |
| You cancelled the wizard halfway | Nothing changed; your previous calibration is still in place. |
| On-screen sticks are gone | A controller is plugged in, or **JOYSTICKS** is off in the HUD right panel. |
