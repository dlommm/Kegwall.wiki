# Kegwall documentation

The source-of-truth docs for Kegwall. The
[GitHub Wiki](https://github.com/dlommm/Kegwall/wiki) mirrors this material for
browsing; [CHANGELOG.md](https://github.com/dlommm/Kegwall/blob/main/CHANGELOG.md) describes every released version;
[CONTRIBUTING.md](https://github.com/dlommm/Kegwall/blob/main/CONTRIBUTING.md) has the workflow (including the rule that docs, changelog,
and wiki are updated with every change).

## Install & run the server

| Guide | For |
| --- | --- |
| [install/docker.md](Install-Docker) | Docker / NAS (Unraid), env vars, networking, reverse proxy + HTTPS, backups |
| [install/raspberry-pi.md](Install-Raspberry-Pi) | Raspberry Pi 4/5 — Docker or native (bare-metal), direct-BLE, kiosk display |
| [install/mini-pc.md](Install-Mini-Pc) | amd64 mini PC / Intel NUC — native install on Debian 13 (no Docker) |
| [install/unattended-debian.md](Install-Unattended-Debian) | Turnkey **installer ISO** (amd64) — flash a USB, boot, SSH in; unattended Debian + Kegwall, attached to every GitHub Release |
| [install/moving-to-github.md](Install-Moving-To-Github) | One-time switch of a pre-GitHub install to the GitHub image, remote, and release feed |

## Display the wall on a screen

| Guide | For |
| --- | --- |
| [install/native-wall.md](Install-Native-Wall) | **Native** flutter-pi wall client vs the **chromium** kiosk, and how to tell which mode a screen runs (`/etc/kegwall/display-mode`, `GET /api/system/urls`) |
| [install/android-tablet.md](Install-Android-Tablet) | Android kiosk APK for the kegerator pourer tablet (CI-built, sideloaded) |
| [install/display-agent.md](Install-Display-Agent) | Zero-dependency agent for real screen power-off (DPMS/backlight) driven by presence |

## Devices & integrations

| Guide | For |
| --- | --- |
| [setup/kegtron-cloud.md](Setup-Kegtron-Cloud) | Kegtron Pro API key + optional UDP streaming |
| [install/esp32-gen1.md](Install-Esp32-Gen1) | Kegtron Gen 1 (KT-100/KT-200) via an ESP32 BLE-to-MQTT bridge |
| [setup/home-assistant.md](Setup-Home-Assistant) | MQTT discovery, published entities, event topics |
| [setup/motion-sensors.md](Setup-Motion-Sensors) | Motion sensor hardware — mmWave, PIR/GPIO, BLE, Zigbee, HA webhook |
| [setup/face-sign-in.md](Setup-Face-Sign-In) | On-device face matching for tablet sign-in + privacy model |

## Operate & customize

| Guide | For |
| --- | --- |
| [customization.md](Customization) | Wall layout, themes, custom-CSS trust model, screensaver, pairing screens by code |
| [settings.md](Settings) | Settings sections, automations, Home Assistant, diagnostics, notifications |
| [insights.md](Insights) | Analytics (KPIs, charts, exports), every pour, logs |
| [people.md](People) | Pourers, accounts and roles, face data |
| [menu-and-kiosk.md](Menu-And-Kiosk) | The phone menu and beer sheet, the kegerator kiosk, sign-in and first-run setup |
| [beers.md](Beers) | The beer library, the beer editor and its marker preview, catalog.beer |
| [taps-and-kegs.md](Taps-And-Kegs) | Taps (levels, the tap drawer, swapping a keg), Kegs and costs, and Monitors |
| [suppliers.md](Suppliers) | Supplier directory, weekly opening hours, derived price book, who sees keg costs |
| [recovery.md](Recovery) | Backup, restore, and manual crash-loop recovery |
| [cleaning-and-pours.md](Cleaning-And-Pours) | Line-cleaning reminders, unclaimed pours, and claim windows |
| [admin-dashboard.md](Admin-Dashboard) | Tonight (what needs doing, taps, pours by hour, hardware), the admin top bar, Search and phone navigation |

## Design proposals

| Doc | For |
| --- | --- |
| [design/kegwall-v2/UI_REDESIGN_BLUEPRINT.md](https://github.com/dlommm/Kegwall/blob/main/docs/design/kegwall-v2/UI_REDESIGN_BLUEPRINT.md) | **Shipped in 2.0.0.** Kegwall V2 redesign: baseline audit, concepts, screen specs, roadmap |
| [design/kegwall-v2/ADR-0001-frontend-architecture.md](https://github.com/dlommm/Kegwall/blob/main/docs/design/kegwall-v2/ADR-0001-frontend-architecture.md) | Accepted frontend architecture decision for V2 |
| [design/kegwall-v2/IMPLEMENTATION_PLAN.md](https://github.com/dlommm/Kegwall/blob/main/docs/design/kegwall-v2/IMPLEMENTATION_PLAN.md) | **Shipped in 2.0.0** (Pi hardware measurements still pending). V2 milestones, decisions, verification and release plan |

## Reference

- [kegtron/pro-ble-format.md](Kegtron-Pro-Ble-Format) — the reverse-engineered Kegtron Pro BLE
  advertisement format. Kegtron's own API, WebSocket, and UDP streaming docs come from Kegtron and
  aren't redistributed here.

---
*Mirrored from [`docs/README.md`](https://github.com/dlommm/Kegwall/blob/main/docs/README.md). Edit the repo copy; this page is regenerated from it.*
