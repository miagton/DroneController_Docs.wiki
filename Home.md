🇬🇧 **English**  ·  [🇺🇦 Українською](Home-UA)

# DronController — Guide

DronController is the ground station for driving a UGV over Starlink and WireGuard. It covers driving with a
controller or on-screen sticks, low-latency video from the vehicle's cameras, the map, telemetry from the
flight controller, Starlink link health, and recording.

![Main screen](https://raw.githubusercontent.com/wiki/miagton/DroneController_Docs/images/hud.png)

The guide has two parts. Screenshots show the Ukrainian interface.

## Operator — driving the vehicle
For everyone. Nothing here needs admin access.

| Page | What's in it |
|---|---|
| [Getting started](Operator-Start) | Screen layout, start-up and exit, roles, language |
| [HUD](Operator-HUD) | The main driving screen: top bar, control panel, mini map, stream window |
| [Driving](Operator-Driving) | Controller and on-screen sticks, calibration |
| [Video](Operator-Video) | Stream windows, HD/SD, transports, stream states |
| [Map](Operator-Map) | Mini map, GPS source, trail, zones |
| [Network, tunnel and Starlink](Operator-Network) | Is the UGV reachable: devices, WireGuard, Starlink |
| [General settings and recording](Operator-General) | Language, short intro, connection health, recordings |
| [Troubleshooting](Operator-Troubleshooting) | Symptoms and what to do |

## Engineer — setting the system up
For admins: unlock admin mode first (see [Admin mode and configurations](Engineer-Start)).

| Page | What's in it |
|---|---|
| [Admin mode and configurations](Engineer-Start) | Unlocking admin, the Admin panel, configurations and presets, files |
| [Streams and transports](Engineer-Streams) | Adding cameras; RTSP, WebRTC, SRT; tuning; camera control |
| [Networking](Engineer-Networking) | MAVLink connections, devices and discovery, adapters, watchdog, fleet monitor, WireGuard setup |
| [Controller setup](Engineer-Input) | Bindings, virtual buttons, tuning, complex behaviour |
| [UGV settings](Engineer-UGV) | Flight controller parameters, serial, servo, calibration, MAVLink inspector, battery, arming, sources |
| [Map and Starlink](Engineer-Map-Starlink) | Map behaviour, tile cache, GPS sources, the Starlink relay |
| [Troubleshooting](Engineer-Troubleshooting) | Health and Fix app state, start-up checks, logs, field failures |

> These pages also appear as rotating tips in the launcher. Click a tip to jump straight here.
