🇬🇧 **English**  ·  [🇺🇦 Українською](Engineer-Start-UA)

# Admin mode and configurations

> **For:** Engineer (admin) · **Where:** Settings › General › Admin access (Доступ адміна), then the Admin (Адмін) rail item

Admin mode unlocks the privileged settings in every settings panel: stream setup, network discovery, adapter addressing, WireGuard tunnel management, configuration snapshots and diagnostics. This page covers turning admin mode on and off, the Admin settings panel, how configurations are stored, and where the app keeps its files.

![Settings window in admin mode](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-settings-window.png)

## Turn admin mode on

1. Open the settings window and stay on **General (Загальне)**.
2. Scroll to the **Admin access (Доступ адміна)** card at the bottom and click **Enable admin… (Увімкнути адміна…)**.
3. In the **Admin Access (Доступ адміна)** popup, type the admin password and click **Unlock (Розблокувати)**.
4. On success the popup shows "Correct password. Access granted." Click **Ok (Ок)** to close it. On a wrong password it shows "Incorrect password. Please try again." and stays open; **Exit (Вихід)** closes it.

![Admin unlock popup](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/admin-unlock.png)

The password is checked against a hash stored in the active configuration. If the configuration has no password hash, every password is rejected (the check fails closed).

## What admin mode reveals

Once unlocked, every panel shows an amber **Admin mode (Режим адміна)** badge in its header, and admin-only controls carry a lock icon. Admin mode adds or unlocks:

| Area | What appears |
|---|---|
| Rail | **UGV (НРК)** and **Admin (Адмін)** entries (hidden for operators) |
| General | **Keep local config between sessions (Зберігати локальну конфігурацію між сеансами)**, **Input active in background (Керування активне у фоні)**, **Streaming background (Фон стрімінгу)** image picker |
| Streaming | Add/remove streams, the full stream card, **Global tuning (Глобальний тюнінг)**, **Max substreams (Максимум саб стрімів)**. See [Engineer-Streams](Engineer-Streams) |
| Network | Tabs **Adapters**, **Discovery**, **Link watchdog**, **Fleet monitor**, plus admin actions on **Connections** and **Devices**. See [Engineer-Networking](Engineer-Networking) |
| WireGuard | **Automation (Автоматизація)** and **Tunnel profiles (Профілі тунелів)** tabs, tunnel import |
| Control, Map, UGV, Starlink | Admin sections of those panels. See [Engineer-Input](Engineer-Input), [Engineer-UGV](Engineer-UGV), [Engineer-Map-Starlink](Engineer-Map-Starlink) |

## Turn admin mode off

Use any of these:

- **General › Admin access is on (Доступ адміна увімкнено) › Turn off admin (Вимкнути адміна)**.
- **Admin › Lock session (Заблокувати сесію)** in the header of the Admin settings panel.

When admin mode drops, the settings window returns to **General**, and the Networking panel returns to **Overview** if you were on an admin-only tab. Admin mode is not remembered: every app start begins in operator mode.

![General panel with admin access on](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-general-more.png)

## Admin settings panel

Open **Admin (Адмін)** in the rail. The header reads "Privileged configuration. Changes apply to the running session."

![Admin settings panel](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/eng-admin-settings.png)

### Configuration (Конфігурація)

| Setting | What it does |
|---|---|
| **CONFIGURATION NAME (НАЗВА КОНФІГУРАЦІЇ)** + **Rename (Перейменувати)** | Renames the whole configuration. The button briefly shows "✓ Renamed". |
| **Save current configuration to file (Зберегти поточну конфігурацію у файл)** › **Save to file… (Зберегти у файл…)** | Exports the active runtime settings as a `.json` file you can re-import later. A Windows save dialog opens with `<configuration name>.json` suggested. |
| **Open the settings save folder (Відкрити папку збереження налаштувань)** › **Open folder (Відкрити папку)** | Opens the folder that holds the live settings file (see [Files and folders](#files-and-folders)). |

### Snapshots (UGV variants) (Знімки (варіанти НРК))

A configuration holds one or more snapshots, one per vehicle variant. Exactly one snapshot is active; it is marked "(active)" in the dropdown. Operators switch the active snapshot with the **Preset (Пресет)** picker on General; here you manage the list.

| Action | What it does |
|---|---|
| **SNAPSHOT NAME (НАЗВА ЗНІМКА)** + **Rename (Перейменувати)** | Renames the snapshot selected in the dropdown. |
| **Duplicate (Дублювати)** | Copies the selected snapshot. |
| **New (defaults) (Новий (типові))** | Adds a snapshot built from the shipped defaults. |
| **Import snapshot… (Імпортувати знімок…)** | Adds a snapshot from a `.json` settings file. The file dialog opens in the app's StreamingAssets folder. |
| **Delete (Видалити)** | Removes the selected snapshot. |

The result line under the buttons reports success ("✓ Duplicated", "✓ Imported '<file>'") or the error.

### Security (Безпека)

**Change admin password (Змінити пароль адміна)** has three fields: **CURRENT (ПОТОЧНИЙ)**, **NEW (НОВИЙ)** and **CONFIRM (ПІДТВЕРДЖЕННЯ)**.

- **Update password (Оновити пароль)** checks the current password, then stores the new one. The new password must be at least 4 characters and match the confirmation; the confirmation border turns red while they differ.
- If the configuration has no stored password yet, leave **CURRENT** empty: the new password is set without a current-password check.
- **Reset password (Скинути пароль)** clears the stored password immediately, with no confirmation. Until you set a new one, the unlock popup rejects every password. Set the new password before you lock the session.

### Diagnostics logging (Діагностичне журналювання)

Controls what reaches `Player.log` and the uploaded crash and fleet logs. Changes apply immediately.

| Setting | What it does | Default / range |
|---|---|---|
| **Default level (Рівень за замовчуванням)** | Minimum level logged for every channel. At Info, warnings and errors always pass; Debug adds subprocess output and per-frame detail. | Info; Debug / Info / Warn / Error |
| **Collapse repeated lines (Згортати повторювані рядки)** | Collapses identical consecutive log lines. | On |
| **Per-channel level (Рівень для кожного каналу)** | Overrides the level for one channel: Core, Settings, Ui, Input, Connection, Ugv, Streaming, Gst, Talkback, Network, Map, Starlink, Subprocess, Audio, Diagnostics. "Default" means no override. | Default |
| **Reset to defaults (Скинути до типових)** | Restores the logging defaults. | |

## Configurations and presets

The **Configuration (Конфігурація)** card on General shows three pickers:

| Picker | What it does |
|---|---|
| **Active configuration (Активна конфігурація)** | The first row is the configuration in use (for example `BASE (local)`). The other rows are configurations synced by the launcher. Picking one imports it and replaces the whole local configuration, including all snapshots. |
| **Preset (Пресет)** | Switches the active snapshot inside the current configuration. |
| **Language (Мова)** | UI language. |

### Keep local config between sessions

**Keep local config between sessions (Зберігати локальну конфігурацію між сеансами)** is admin-only and stored in the configuration.

- **Off:** if the launcher has synced at least one configuration to this laptop, the app discards the local save at start and loads the shipped defaults. The hint reads "Off: the configuration resets to BASE on every start".
- **On:** the local save is loaded as is.

On a laptop with no launcher-synced configurations, the local save is always kept, whatever this toggle says.

### Importing settings

**Import settings (Імпорт налаштувань)** on General accepts a settings file exported from another console (drag and drop or **Browse… (Огляд…)**). The import replaces the current settings. Files over 4 MB are rejected, and a file with no valid configuration or snapshot is refused without touching the current settings.

### Credentials in saved files

If this laptop holds a fleet key, credential fields (WireGuard configs, stream URLs with logins, the fleet monitor API key) are encrypted whenever settings are written to disk, including **Save to file…** exports. Without a fleet key they are stored as plain text.

## Files and folders

All paths are on the operator laptop. `%USERPROFILE%\AppData\LocalLow\MopeDron\DronController` is the app's data folder.

| What | Path |
|---|---|
| Live settings file | `%USERPROFILE%\AppData\LocalLow\MopeDron\DronController\SaveData\ApplicationSettings.json` |
| Unity log | `%USERPROFILE%\AppData\LocalLow\MopeDron\DronController\Player.log` |
| Stream latency captures | `%USERPROFILE%\AppData\LocalLow\MopeDron\DronController\latency_<stream>_<stamp>.csv` |
| Video recordings | `%USERPROFILE%\AppData\LocalLow\MopeDron\DronController\VideoRecord\<date>` |
| Map tile cache | `%USERPROFILE%\AppData\LocalLow\MopeDron\DronController\MapCache` |
| WireGuard working folder | `%USERPROFILE%\AppData\LocalLow\MopeDron\DronController\wireguard` |
| Launcher-synced configurations | `%LOCALAPPDATA%\DronController\configs` |
| Streaming background images | `%LOCALAPPDATA%\DronController\backgrounds` |
| Shipped default configuration | `ApplicationSettings_default.json` in the app's StreamingAssets folder |

## Engineer pages

| Page | Covers |
|---|---|
| [Engineer-Streams](Engineer-Streams) | Adding cameras, transports (RTSP, SRT, WebRTC, HTTP, UDP), tuning, camera control |
| [Engineer-Networking](Engineer-Networking) | Network tabs, MAVLink connections, discovery and sweeps, adapters, watchdog, fleet monitor, WireGuard |
| [Engineer-Input](Engineer-Input) | Controllers, bindings, calibration |
| [Engineer-UGV](Engineer-UGV) | Vehicle parameters, arming, servos, battery |
| [Engineer-Map-Starlink](Engineer-Map-Starlink) | Map and Starlink dish settings |
| [Engineer-Troubleshooting](Engineer-Troubleshooting) | Fault finding |

For the operator view of the same panels, start at [Operator-Start](Operator-Start).

## Common problems

| Symptom | Cause | Fix |
|---|---|---|
| There is no Admin item in the rail | Admin mode is off. The Admin and UGV rail items appear only after unlocking. | Unlock from **General › Admin access › Enable admin…**. |
| Every password is rejected | The configuration has no stored password hash, for example after **Reset password**. The check fails closed. | Load a configuration that has a password, or ask whoever manages the fleet configuration to set one. |
| **Update password** says "Current password is incorrect." | The current field does not match the stored hash. | Enter the password you unlocked with. Leave it empty only if no password was ever set. |
| Local changes disappear after a restart | **Keep local config between sessions** is off and the launcher has synced configurations to this laptop. | Turn the toggle on, or export with **Save to file…** and distribute it through the launcher. |
| Picking a configuration in **Active configuration** snaps back | The import failed (invalid file, or another import was still running). | Check `Player.log` for "Configuration import failed" and retry. |
| Logs are too sparse to diagnose a stream | Default level is Info. | Set the **Streaming** or **Gst** channel to Debug, reproduce, then set it back. |
