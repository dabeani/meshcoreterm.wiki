# MeshCore (MC-Term) User Guide

This guide explains how to use the MeshCore companion firmware with the on-device touch/keyboard interface (the **GUI**) and the browser interface (the **WebUI**).

> Drafted with AI assistance. If something here does not match what you see on your device, please report it so it can be corrected.

> **This guide describes MC-Term v0.9.16**, based on **MeshCore 1.18.0**. Every screen has a **?** help (device: status bar, WebUI: top bar; Mgmt pages also in their header) for the view you are on.

> **Most asked:** [Show a map (map tiles)](#show-a-map-map-tiles) · [Open the WebUI](#open-the-webui-in-a-browser) · [Connect the phone app](#connect-the-meshcore-phone-app) · [Join your WiFi](#join-your-wifi) · [Update the firmware](#update-the-firmware) · [Back up and restore](#back-up-and-restore) · [Something doesn't work?](#9-troubleshooting)

---

## How to read this guide

The guide is written for **two kinds of readers** at the same time:

| You are… | Read this | Skip this |
|----------|-----------|-----------|
| **New to MeshCore / not technical** | [Quick Start](#quick-start-in-10-minutes), [Glossary](#glossary), the **"In plain words"** boxes at the start of each chapter, [Troubleshooting](#9-troubleshooting) | Everything inside a 🔧 box |
| **Technical / power user** | Everything. Open the **🔧 Technical details** boxes (click the small triangle) for exact ranges, formulas, file names, protocol behaviour and per-board differences | – |

How the guide marks things:

- **"In plain words"** – a short, jargon-free explanation of what a chapter or feature is for.
- **🔧 Technical details** – a collapsible box with the deep details. It is closed by default so beginners are not overwhelmed. *(If your Markdown viewer does not support collapsible boxes, the text is simply shown open.)*
- **Mgmt → Radio → Freq** – a menu path. It means: tap the **Mgmt** tab, open the **Radio** page, then the **Freq** row.
- **Device** = the on-screen/keyboard interface on the hardware. **WebUI** = the same interface in a web browser. Differences between the two are called out where they exist.

---

## Table of Contents

**Start here**

- [How to read this guide](#how-to-read-this-guide)
- [Quick Start in 10 Minutes](#quick-start-in-10-minutes)
- [Step-by-step guides](#step-by-step-guides)
  - [Show a map (map tiles)](#show-a-map-map-tiles)
  - [Open the WebUI in a browser](#open-the-webui-in-a-browser)
  - [Connect the MeshCore phone app](#connect-the-meshcore-phone-app)
  - [Join your WiFi](#join-your-wifi)
  - [Update the firmware](#update-the-firmware)
  - [Back up and restore](#back-up-and-restore)
  - [Join a private channel](#join-a-private-channel)
  - [Show your node on the MeshCore analyzers (MQTT)](#show-your-node-on-the-meshcore-analyzers-mqtt)
- [Glossary](#glossary)

1. [Introduction](#1-introduction)
   - [What is MeshCore?](#11-what-is-meshcore)
   - [Use Cases](#12-use-cases)
   - [Supported Devices](#13-supported-devices)
2. [Installation & Setup](#2-installation--setup)
   - [What You Need](#21-what-you-need)
   - [Flashing Firmware](#22-flashing-firmware)
   - [First Boot](#23-first-boot)
3. [System Overview](#3-system-overview)
   - [How MeshCore Works](#31-how-meshcore-works)
   - [Communication Model](#32-communication-model)
   - [Node Roles](#33-node-roles)
4. [GUI Documentation](#4-gui-documentation)
   - [Main Interface Overview](#41-main-interface-overview)
   - [Status Bar](#42-status-bar)
   - [Navigation](#43-navigation)
   - [Contacts Tab](#44-contacts-tab)
   - [Channels Tab (Msgs)](#45-channels-tab-msgs)
   - [Map Tab](#46-map-tab)
   - [Management Tab](#47-management-tab)
   - [Text Editor & On-Screen Keyboard](#48-text-editor--on-screen-keyboard)
   - [Confirm Dialogs](#49-confirm-dialogs)
   - [Lock Screen & Autolock](#410-lock-screen--autolock)
   - [Touch Gestures Reference](#411-touch-gestures-reference)
   - [Keyboard Shortcuts (T-Deck)](#412-keyboard-shortcuts-t-deck)
5. [WebUI Documentation](#5-webui-documentation)
   - [Relationship to the GUI](#51-relationship-to-the-gui)
   - [Accessing the WebUI](#52-accessing-the-webui)
   - [Feature Overview](#53-feature-overview)
   - [WebUI Map Tab](#531-webui-map-tab)
   - [WebUI Keyboard Shortcuts](#532-webui-keyboard-shortcuts)
   - [Remote Usage](#54-remote-usage)
6. [Features & Capabilities](#6-features--capabilities)
   - [Messaging](#61-messaging)
   - [Channels & Group Communication](#62-channels--group-communication)
   - [Contact Management](#63-contact-management)
   - [Map & GPS](#64-map--gps)
   - [Telemetry & Sensors](#65-telemetry--sensors)
   - [Radio Configuration](#66-radio-configuration)
   - [Time Synchronisation](#67-time-synchronisation)
   - [Connectivity Transports](#68-connectivity-transports)
   - [Firmware Updates](#69-firmware-updates)
   - [Power Management](#610-power-management)
   - [Audio Notifications](#611-audio-notifications)
   - [MQTT Observer Uplink: setup step by step](#612-mqtt-observer-uplink-setup-step-by-step)
7. [Device Compatibility](#7-device-compatibility)
   - [Supported Hardware](#71-supported-hardware)
   - [Device-Specific Features & Limitations](#72-device-specific-features--limitations)
   - [Default Radio Settings](#73-default-radio-settings)
8. [Advanced Usage](#8-advanced-usage)
   - [Settings Persistence & Sync](#81-settings-persistence--sync)
   - [Map Tiles Setup](#82-map-tiles-setup)
   - [WiFi Profile Management](#83-wifi-profile-management)
   - [Repeater & Room Server Administration](#84-repeater--room-server-administration)
   - [Manual Contact Import](#85-manual-contact-import)
   - [Optimisation Tips](#86-optimisation-tips)
9. [Troubleshooting](#9-troubleshooting)
   - [First checks](#first-checks-try-these-before-anything-else)
   - [Map & GPS](#map--gps-problems)
   - [WiFi, WebUI & app connection](#wifi-webui--app-connection-problems)
   - [Radio, contacts & messages](#radio-contacts--messages-problems)
   - [Power, storage & updates](#power-storage--updates-problems)
   - [Clock & time](#clock--time-problems)
10. [Best Practices](#10-best-practices)

---

## Quick Start in 10 Minutes

**In plain words:** MeshCore turns small radio devices into a chat network that works **without internet or mobile coverage**. Your device talks to other MeshCore devices nearby by radio (LoRa). Messages can hop from device to device (through *repeaters*) to travel further. This Quick Start gets you from a box to your first message.

### Step by step

1. **Attach the antenna first.** Never switch the device on without its LoRa antenna: transmitting without one can permanently damage the radio.
2. **Install the firmware** (skip if your device already runs MeshCore with the GUI).
   Download `firmware_<board>_v…` from the [MC-Term releases page](https://github.com/dabeani/meshcoreterm/releases), open [flasher.meshcore.io](https://flasher.meshcore.io) in **Chrome or Edge** and choose **Custom Firmware**. First installation: the `…-merged.bin` file with a full flash erase; update: the file without `-merged`. Details and special cases (T-Deck DFU mode, SenseCap Indicator second chip): [Section 2.2](#22-flashing-firmware).
3. **Power on and wait.** The first boot can take 1–2 minutes and the screen may flicker. That is normal ([Section 2.3](#23-first-boot)).
4. **Check the radio settings for your country** — **Mgmt → Radio**. The built-in defaults are for Europe/UK (869.618 MHz, 62.5 kHz, SF 8, CR 8, 22 dBm). Everyone who wants to talk to each other must use **exactly the same** Freq / BW / SF / CR. Not sure what to use? Ask the local MeshCore group in your area ([Section 7.3](#73-default-radio-settings), [Section 6.6](#66-radio-configuration)).
5. **Give your device a name** — **Mgmt → Global → Name → Edit**. This is what other people see.
6. **Announce yourself** — **Mgmt → Advert → Advert Flood** (or *Advert 0-Hop*). An *advert* is a small "I am here" broadcast. Nearby devices appear in your **Contacts** tab as they announce themselves, and you appear on theirs.
7. **Send your first message.**
   - *To everybody:* **Msgs** tab → open the **Public** channel → **Send** → type → **OK**.
   - *To one person:* **Contacts** tab → tap the person → **Msg** → type → **OK**.
   `ok` next to a direct message means it arrived (WebUI: *Delivered*).
8. **Optional extras** (do these later, when the basics work):
   - Use the **phone app** over Bluetooth: pairing PIN is in **Mgmt → BLE → Custom PIN** ([Section 6.8](#68-connectivity-transports)).
   - Use a **browser** on your laptop/phone: [Section 5.2](#52-accessing-the-webui).
   - Show a **map**: needs GPS and/or map tiles ([Section 6.4](#64-map--gps), [Section 8.2](#82-map-tiles-setup)).
   - Set the **clock**: [Section 6.7](#67-time-synchronisation).

### "I want to…" cheat sheet

| I want to… | Go to |
|------------|-------|
| Change my name | **Mgmt → Global → Name** |
| Change radio frequency / settings | **Mgmt → Radio** |
| Let others find me | **Mgmt → Advert → Advert Flood / Advert 0-Hop** |
| See who is nearby | **Contacts** tab (long-press the tab for the **Discovered** list) |
| Write to someone | **Contacts** → tap person → **Msg** |
| Write to a group | **Msgs** → **Channels** → open a channel → **Send** |
| Join a private group | **Mgmt → Channels → Join channel** (name + key), long-press the **Msgs** tab, or WebUI **+ Add** |
| Make the screen turn off sooner (save battery) | **Mgmt → UI → Disp. Timeout** |
| Lock the screen | **Mgmt → Lock → Autolock** |
| Mute sounds | **Mgmt → Sound → All Sounds** |
| Pair with the phone app | **Mgmt → BLE → Custom PIN** |
| Open the web interface | **Mgmt → WiFi**: **WebUI** Enabled (default Disabled) and WiFi as transport, then `http://<devicename>.local` or `http://<ip>` |
| Share (or hide) my position | **Mgmt → Advert → Advert Location** |
| Set the clock/time zone | **Mgmt → Date/Time** |
| Back up my settings | **Mgmt → Backup** (SD card needed, device and WebUI) or copy `/MCTerm/prefs.txt` ([Section 8.1](#81-settings-persistence--sync)) |
| Find out why something doesn't work | [Troubleshooting](#9-troubleshooting) |

### Five rules that prevent most problems

1. **Antenna on before power on.**
2. **Same radio settings on every device** (Freq, BW, SF, CR). Different settings = you will never hear each other.
3. **A companion device does not relay messages.** To cover more distance you need **repeaters**, ideally placed high up ([Section 3.3](#33-node-roles)).
4. **Be patient after sending an advert.** Contacts show up when their adverts are heard, not instantly.
5. **Never share the repeater admin password or private key** over the mesh ([Section 10](#10-best-practices)).

---

## Step-by-step guides

Short answers to the questions asked most often. Each guide links to the full description.

### Show a map (map tiles)

The map needs map pictures, called **tiles**. The device downloads them itself and keeps them, so the map also works later without internet.

1. **Connect the device to a WiFi with internet.** **Mgmt → WiFi**: a profile in **Station** mode with your router or your phone's hotspot (see [Join your WiFi](#join-your-wifi)). The device's own hotspot (Access Point) has no internet, and in Bluetooth mode WiFi is off.
2. **Mgmt → Map**: **Network Tiles** = **Enabled** and **Local Tiles** = **Enabled** (Local Tiles is on by default; it is needed to *save* the downloaded tiles).
3. Open the **Map** tab and move and zoom over your area. Missing tiles are downloaded and saved in the **Tiles Folder** (`/tiles`) on the storage chosen in **Mgmt → Global → Primary Disk** (internal storage or SD card).
4. Done. The areas and zoom levels you looked at stay on the device; with WiFi off the map shows them from storage.

**Map stays black?** The blue banner at the top of the map says what is missing: *Mgmt > Map: Network Tiles on + WiFi* or *Join a WiFi with internet: Mgmt > WiFi*. The WebUI shows the same hint on **Mgmt → Map**. The **Network Tiles** row on **Mgmt → Map** shows **No WiFi** while it cannot download.

**Good to know:**

- The **Map tab in the WebUI** loads its tiles over your browser's own internet connection, so it works even when the device has no tiles ([§5.3.1](#531-webui-map-tab)).
- You can also copy a ready-made tile folder onto the SD card with a computer: [§8.2 Map Tiles Setup](#82-map-tiles-setup).
- Other map styles (topographic, cycling, …): **Mgmt → Map → Tile Source**.
- The Heltec V3 has no map on the device (WebUI map only).

### Open the WebUI in a browser

The WebUI is the same interface in a web browser on your phone or computer.

1. **Mgmt → WiFi → WebUI** = **Enabled** (default Disabled).
2. Make WiFi the active connection: tap the **WiFi** badge in the status bar (asks first).
3. Put your phone or computer on the **same WiFi** as the device, or connect it to the device's own WiFi (Access Point mode).
4. Open `http://<devicename>.local`, the **IP** shown on **Mgmt → WiFi**, or `http://192.168.4.1` in Access Point mode.
5. Log in with user `admin` and the six-digit **Custom PIN** from **Mgmt → BLE**.

Not loading? **Mgmt → WiFi → WebUI Server** must show **Running**. Details: [§5.2 Accessing the WebUI](#52-accessing-the-webui).

### Connect the MeshCore phone app

- **Bluetooth:** the device must be in Bluetooth mode (tap the **BLE** badge in the status bar, or **Use BLE** on **Mgmt → BLE**). In the app, pick your device and enter the pairing PIN: the **Custom PIN** on **Mgmt → BLE**. Pairing fails? Delete the old pairing on the phone and pair again.
- **WiFi:** with WiFi as the active connection the app can connect to the device's IP address, port **5000**. Only one app connection at a time: a new one replaces the old one.
- **USB cable (computer):** turn on **Mgmt → UI → USB Companion** ([USB Companion mode](#usb-companion-mode)).

Bluetooth and WiFi are not active at the same time. Details: [§6.8 Connectivity Transports](#68-connectivity-transports).

### Join your WiFi

1. **Mgmt → WiFi → New Profile → Add**, enter a name (for example *Home*). The editor opens with a new **Station** profile.
2. Enter **SSID** = your network name and **Password** = your WiFi password. Only 2.4 GHz networks work.
3. Tap **Connect** (saves and switches to it). **Save** only stores it.
4. The **IP** at the bottom of **Mgmt → WiFi** shows the address once it is connected.

Several saved networks are tried in turn. Details: [Page 1 — WiFi](#page-1--wifi), [§8.3 WiFi Profile Management](#83-wifi-profile-management).

### Update the firmware

- **Online (easiest):** **Mgmt → Update** → **Check** → **Install update**. Needs WiFi in Station mode with internet and a set clock. Settings, contacts, channels and identity are kept.
- **WebUI file upload:** **Mgmt → Global → FW upgrade** in the WebUI, with the `.bin` file for your board (the file without `-merged`) from the [releases page](https://github.com/dabeani/meshcoreterm/releases).
- **USB:** [flasher.meshcore.io](https://flasher.meshcore.io) in Chrome or Edge ([§2.2](#22-flashing-firmware)).

Details: [§6.9 Firmware Updates](#69-firmware-updates).

### Back up and restore

1. Insert an SD card (backups are stored on the card).
2. **Mgmt → Backup → New** (device or WebUI). The slot holds identity, contacts, channels, settings and WiFi profiles; messages and map tiles are not included.
3. To restore: select the slot → **Restore** → confirm. The device restarts with the restored state.

A backup contains your **private key**: keep the card safe. Details: [Page 19 — Backup](#page-19--backup).

### Join a private channel

- **Public hashtag channel:** **Mgmt → Channels → Add channel** (WebUI: **+ Add**) and enter `#name`. Everyone who uses the same name joins the same channel.
- **Private channel with a key:** **Mgmt → Channels → Join channel**, or long-press the **Msgs** tab for 2 seconds: enter the name and the key you were given.

Details: [§6.2 Channels & Group Communication](#62-channels--group-communication).

### Show your node on the MeshCore analyzers (MQTT)

WiFi in Station mode with internet, a set clock and your three-letter airport (IATA) code: **Mgmt → MQTT** → **IATA code** → pick an analyzer in **Slot 1** → **Observer uplink** = **Enabled**. Step by step: [§6.12 MQTT Observer Uplink](#612-mqtt-observer-uplink-setup-step-by-step).

---

## Glossary

Plain-language meanings of the words used in this guide. Beginners: you can come back here whenever a word is unfamiliar.

| Term | Meaning |
|------|---------|
| **Mesh** | A network where every device can pass messages on, so there is no central server or tower. |
| **Node** | Any device taking part in the mesh (your handheld, a repeater, a sensor…). |
| **LoRa** | The long-range, low-power radio technology MeshCore uses. Slow (small text messages), but reaches far and uses little energy. |
| **Companion Radio** | The firmware for a device *you* use to chat. It has the GUI (or connects to a phone app). It does **not** relay other people's messages. |
| **Repeater** | A device that only relays messages to extend range, usually mounted high and powered by solar. |
| **Room Server** | A shared "chat room" node you log in to with a password. |
| **Sensor node** | A node that periodically sends readings (temperature, humidity, …). |
| **Contact** | Another node your device knows about (name + public key). |
| **Advert** | A short "I am here" broadcast that lets other nodes discover you. *0-Hop* = only direct neighbours hear it; *Flood* = it is passed on across the mesh. |
| **Flood** | A packet that is rebroadcast through the whole reachable mesh. Used when the route is unknown, and for all channel messages. |
| **Direct (routing)** | A packet that follows a known route instead of being repeated everywhere. |
| **Hop** | One radio link between two nodes. "3 hops" = the message was passed on 3 times. |
| **Path / Route** | The chain of repeaters a message travelled through. |
| **DM** | Direct message to one contact, end-to-end encrypted. |
| **Channel** | A group chat. Everyone with the channel's secret key can read it. |
| **Public channel** | The built-in open channel everyone can join. Anyone on your frequency can read it. |
| **PSK (pre-shared key)** | The shared secret that protects a private channel. |
| **Public key / Private key** | Your node's identity. The public key is shared so others can send you encrypted messages; the private key must stay secret. |
| **ACK (acknowledgement)** | A small reply that proves a direct message arrived (`ok`). |
| **Region scope** | An optional tag that limits how far a channel's flood messages are meant to spread geographically. |
| **Path hash / Device ID** | A short (1–3 byte) fingerprint of a public key, shown as e.g. `[A3]`, used to name hops compactly. |
| **Freq / BW / SF / CR** | The four radio settings: frequency, bandwidth, spreading factor, coding rate. See [Section 6.6](#66-radio-configuration). |
| **dBm** | Unit of transmit power / signal level. Higher (closer to 0) = stronger. |
| **RSSI** | Received signal strength — how loud a packet was (dBm; for example −90 is stronger than −110). |
| **SNR** | Signal-to-noise ratio — how far a packet stood out from the noise (dB). Higher is better. |
| **Noise floor** | The background radio noise level your receiver sees. |
| **Airtime / Duty cycle** | How much of the time your device is allowed to transmit. Many regions limit this by law. |
| **Telemetry** | Sensor and position data a node shares. |
| **TPERM** | Per-contact permission that lets that contact request **your** telemetry (position, sensors). |
| **Transport** | How a phone/PC talks to the companion device: **BLE** (Bluetooth), **WiFi**, or the **USB cable** when **USB Companion** is on (**Mgmt → UI**). With USB Companion off, the USB cable is for flashing, debug logs and the debug CLI. |
| **AP / STA (Station)** | WiFi modes. *AP*: the device creates its own WiFi network. *STA*: it joins your router/hotspot. |
| **WebUI** | The browser version of the device interface, served by the device itself over WiFi. |
| **GUI** | The interface on the device's own screen. |
| **SD card / Primary Disk** | Optional memory card for maps and backups. *Primary Disk* chooses whether settings live on internal flash or on the SD card. |
| **Map tiles** | Small map picture files (`{z}/{x}/{y}.png`) for the map tab. |
| **NTP** | Internet time service used to set the clock automatically over WiFi. |
| **GPS fix** | The state where the GPS receiver has found enough satellites to know your position. |
| **OTA** | "Over the air" firmware update over WiFi, without a USB cable. |
| **CLI** | Command-line interface: type text commands. For advanced users. |

---

## 1. Introduction

### 1.1 What is MeshCore?

> **In plain words:** MeshCore lets small radio devices send text messages to each other over long distances **without internet, SIM card or a central server**. If two devices are too far apart, other MeshCore devices in between (repeaters) pass the message along. Your device has a touchscreen or keyboard for chatting, and can also be controlled from a phone app or a web browser.

<details>
<summary>🔧 Technical overview</summary>

MeshCore is a lightweight, decentralised mesh communication system designed for LoRa packet radios. It enables multi-hop text messaging, sensor data exchange, and network administration across groups of small embedded devices — without any internet connection, cellular infrastructure, or central server.

Unlike conventional mesh radio systems that flood every packet to every node, MeshCore uses a **hybrid routing model**: it floods messages only when a direct route is unknown, and switches to targeted direct routing once a path to the destination has been established. This dramatically reduces channel congestion in larger networks.

The MeshCore **companion firmware** extends the base mesh stack with a full-featured, touch-first graphical interface (GUI) that runs directly on the radio hardware. It also provides a browser-accessible **WebUI** that mirrors the on-device interface when the device is connected to WiFi, giving users the option to manage their device from a laptop or phone without installing any software.

</details>

---

### 1.2 Use Cases

| Scenario | Description |
|----------|-------------|
| Off-grid communication | Stay in contact during hikes, camping trips, or expeditions without mobile coverage |
| Emergency & disaster response | Deploy an instant mesh network where infrastructure is unavailable |
| Community networks | Build low-power neighbourhood or event communication grids |
| Tactical operations | Encrypted group and direct messaging without internet dependency |
| Remote sensor monitoring | Collect temperature, humidity, CO₂, and other telemetry from remote nodes |
| General LoRa exploration | Experiment with mesh networking on affordable hardware |

---

### 1.3 Supported Devices

MeshCore companion firmware runs on a range of LoRa-equipped devices. The following hardware is supported with the full graphical interface:

| Device | Display | Input | Notable Features |
|--------|---------|-------|-----------------|
| LilyGO T-Deck | 320×240 colour TFT | QWERTY keyboard + trackball | Built-in GPS, microphone, speaker |
| LilyGO T-Deck (original) | 320×240 colour TFT | QWERTY keyboard + trackball | No GPS module |
| Seeed Studio SenseCap Indicator | 480×480 colour TFT | Touchscreen | Dual MCU, hardware buttons |
| Elecrow CrowPanel 3.5" | 480×320 colour TFT | Touchscreen | SD card for map tiles, buzzer, optional GPS header |
| Elecrow CrowPanel Advance 5.0" (untested preview) | 800×480 colour TFT | Touchscreen | Hardware V1.2 / V1.3 with the SX1262 module; no SD card, sound or GPS port while the radio is used |
| Elecrow CrowPanel Advanced 7" | 1024×600 colour IPS | Touchscreen | ESP32-P4, WiFi via coprocessor, speaker, optional GPS |
| Heltec V4 with TFT display | 320×240 colour TFT | Touchscreen | Compact, optional buzzer module (GPIO6) and L76K GPS |
| LilyGO T-Display P4 (preview) | 568×1232 AMOLED | Touchscreen | ESP32-P4, WiFi/BLE via ESP32-C6, L76K GPS, speaker, vibration, SD |
| Seeed Wio Tracker L2 Pro | 320×240 colour TFT | Touchscreen | Handheld, L76K GPS, speaker, SD, 3000 mAh battery with solar input |

Every board always runs the GUI and also accepts a phone or computer app over BLE, WiFi or USB ([Section 6.8](#68-connectivity-transports)).

**Headless (WebUI-only) builds, experimental:** boards without a usable screen run the same firmware with the WebUI as their only user interface. Release files exist for the Heltec V3 (messages on its onboard OLED) and the Seeed XIAO ESP32S3 WIO (messages on the OLED of the XIAO expansion board, when it is plugged in); more boards are in preparation. See [Headless boards](#headless-webui-only-boards) in Section 7.2.

---

## 2. Installation & Setup

### 2.1 What You Need

To get started with MeshCore you need:

1. **A supported hardware device** — see the list in [Section 1.3](#13-supported-devices)
2. **A USB cable** connecting the device to your computer
3. **A modern web browser** — Google Chrome or Microsoft Edge are recommended (Firefox does not support WebSerial)
4. **A LoRa antenna** — always attach the antenna before powering the device; transmitting without an antenna can damage the radio hardware

No software installation on your computer is required for basic flashing.

> **Which firmware type do I choose?** If you want to chat, pick **Companion Radio**. Pick **Repeater** only for an unattended relay node, and **Room Server** only if you want to run a shared chat room. When in doubt: **Companion Radio**.

---

### 2.2 Flashing Firmware

MC-Term is installed with the MeshCore web flasher, using the file from the MC-Term release.

**Step-by-step:**

1. Download the file for your board from the [MC-Term releases page](https://github.com/dabeani/meshcoreterm/releases): `firmware_tdeckplus_v…` (T-Deck), `firmware_indicatorpro_v…` (SenseCAP Indicator), `firmware_elecrow35_v…` (CrowPanel 3.5″), `firmware_elecrow50_v…` (CrowPanel Advance 5.0″), `firmware_elecrow7_v…` (CrowPanel 7″), `firmware_heltecv4_v…` (Heltec V4 with display), `firmware_tdisplayp4_v…` (T-Display P4), `firmware_wiotrackerl2_v…` (Wio Tracker L2 Pro), `firmware_heltecv3_v…` (Heltec V3, WebUI-only), `firmware_xiaos3wio_v…` (Seeed XIAO ESP32S3 WIO, WebUI-only).
2. Open [https://flasher.meshcore.io](https://flasher.meshcore.io) in Chrome or Edge and choose **Custom Firmware**.
3. **First installation:** use the `…-merged.bin` file and do a **full flash erase** (removes all settings).
   **Update:** use the file **without** `-merged`; no erase, settings are kept.
4. Click **Flash** and follow the prompts to connect the device via USB.
5. Wait for the flash to complete (typically 30–90 seconds).

> **Note:** Updates can also be installed without a cable: **Mgmt → Update** downloads new releases from GitHub over WiFi (device and WebUI), or use the **.bin upload** on the WebUI's Mgmt → Global page ([Section 6.9](#69-firmware-updates)).

> **Headless (WebUI-only) boards:** the Heltec V3 image (`firmware_heltecv3_v…`) and the XIAO ESP32S3 WIO image (`firmware_xiaos3wio_v…`) are on the releases page; more boards without a screen are in preparation and have no release file yet. Both are flashed the same way (first installation with the full erase). After flashing, a board without Bluetooth opens its own WiFi network, a board with a user button starts in Bluetooth: see [Headless boards](#headless-webui-only-boards).

> **Note:** After flashing, the first boot may take 1–2 minutes. The screen may flicker briefly while partitions and settings are initialised. This is normal.

#### DFU Mode (T-Deck)

Some T-Deck variants require manual entry into Device Firmware Update (DFU) mode before flashing:

1. Hold down the trackball button while connecting the USB cable.
2. The device should appear as a serial port to the web flasher.
3. Release the trackball and proceed with flashing normally.

#### SenseCap Indicator — RP2040 coprocessor (UF2)

The [Seeed SenseCap Indicator](#seeed-studio-sensecap-indicator) has **two** MCUs:

| MCU | Role | How to flash |
|-----|------|----------------|
| **ESP32-S3** | Companion UI, LoRa, WiFi/BLE | [Web flasher](https://flasher.meshcore.io) (steps above) |
| **RP2040** | microSD, sensors, buzzer, battery sense | **UF2 file** from GitHub **Releases** over USB (not the web flasher); from v0.9.16 on also online (**Mgmt → Update**) |

The web flasher updates **only** the ESP32. An RP2040 image from v0.9.16 or newer updates itself online: **Mgmt → Update** shows the state of the RP2040 part and installs a newer image through the ESP32 (see [Online update](#online-update-mgmt--update)). An older RP2040 image cannot do that, so install the RP2040 image of your release **once over USB** as described here. The file is named like `rp2040_indicator_<version>.uf2`. An older RP2040 image with a newer ESP32 build can break SD-primary storage, map tiles, sensors, and the buzzer.

**Flash the RP2040 (drag-and-drop UF2):**

1. Download `rp2040_indicator_<version>.uf2` from the project **Releases** page (same/latest version as your companion firmware).
2. Disconnect USB if the device is plugged in.
3. Locate the **RP2040 BOOT** button on the board (small internal button; Seeed documents using a paperclip or needle through the enclosure access).
4. **Press and hold** BOOT, connect the Indicator to your computer with USB-C, then **release** BOOT once the cable is connected.
5. The computer mounts a removable drive (**RPI-RP2** on Windows/Linux; often **RP2040** on macOS).
6. **Copy** the `.uf2` file to the root of that drive (not into a subfolder). The drive ejects automatically when flashing finishes and the RP2040 reboots.
7. Disconnect USB or power-cycle, then start the device normally so the ESP32 companion firmware runs.

**USB serial ports (two interfaces):**

When both MCUs are running, two COM/serial devices may appear. Use the right one for each task:

| Typical name | MCU | Use for |
|--------------|-----|---------|
| **USB-SERIAL CH340** (Windows) | ESP32-S3 | Web flasher, ESP32 serial log |
| **USB Serial Device** (Windows) | RP2040 | Optional RP2040 serial monitor |
| **usbmodem** (macOS) | Often RP2040 when both are listed | UF2 drag-and-drop does not need a serial port |

If the web flasher cannot find the device, connect only for ESP32 flashing (no BOOT held) and select the **CH340** port. The first RP2040 update to v0.9.16 or newer uses the UF2 steps above; later ones run online.

**After flashing:**

- Confirm **Mgmt → Global → Admin → Firmware** shows your release, for example **MCTerm v0.9.16 (MeshCore v1.18.0)**.
- Check SD-primary storage, map tiles, sensor readings, and buzzer behavior.
- **Mgmt → Global → Admin → Reboot RP2040 (HW)** (double-tap to confirm) soft-resets the coprocessor without reflashing.

See also [Seeed’s Indicator flashing guide](https://wiki.seeedstudio.com/SenseCAP_Indicator_How_To_Flash_The_Default_Firmware/#for-rp2040) for hardware photos.

---

### 2.3 First Boot

When the device starts for the first time after flashing:

1. A **splash screen** is displayed for about 2 seconds while hardware is initialised. On builds with the boot console enabled, a scrollable **boot log** may appear first (migration steps, SD sync, store selection); its header shows the versions, the board and the **build date and time** of the firmware ("Built 2026-10-30 21:04"). Swipe vertically to read it; it dismisses automatically after a short hold once startup finishes. With **Primary Disk = SD Card**, the log shows **Checking SD card** and then **SD card ready**, or **SD unavailable** and **Using internal copy** when the card is missing. If the card does not answer at once, the log shows **SD channels retry n/4** (and the same for the settings: **SD prefs retry n/4**), with a pause of 0.5 s between tries; then **SD channels OK after retry**, or **SD channels unreadable** followed by **Using internal copy**. **Channels restored** means the automatic repair brought missing channels back from its copy. If the card has no settings file at all (for example a full card that could not finish saving it), the log shows **SD settings missing: internal copy used**: the device starts with the settings last kept in internal storage instead of the factory defaults and then tries to write the file again (**SD settings file updated**, or **SD settings file write failed** when the card still takes no writes).
2. The GUI opens on the **Contacts** tab, which will be empty initially.
3. A **default radio frequency and settings** are applied. For EU/UK users this is 869.618 MHz, 62.5 kHz bandwidth, SF 8, CR 8, 22 dBm. For other regions, adjust these values in **Management → Radio** before transmitting.
4. A **node name** is automatically generated. It is recommended to set a meaningful name in **Management → Global** as soon as possible, since this is how other users will identify your device on the mesh.
5. The device immediately begins listening on the configured frequency and will add any nearby MeshCore nodes to the contacts list as it hears their advertisements.

> **Antenna reminder:** Always ensure the LoRa antenna is properly attached before the first boot. Transmitting without an antenna can permanently damage the radio module.

---

## 3. System Overview

### 3.1 How MeshCore Works

> **In plain words:**
> 1. Every device is a little radio. Devices that hear each other can talk directly.
> 2. If the other person is too far away, **repeaters** in between pass the message on.
> 3. The first time you write to someone, your message is sent "to everyone" so it can find its way. Once the route is known, later messages follow that route and cause much less radio traffic.
> 4. Direct messages are encrypted so only the recipient can read them. A message you sent shows `ok` when the recipient's device confirmed it.

<details>
<summary>🔧 Technical details: flooding, direct routing, encryption</summary>

MeshCore creates a network of independent radio nodes that communicate by passing packets over LoRa. There is no central infrastructure — each node participates autonomously.

When a node wants to send a message to another node, it first needs to know **how to reach it**. MeshCore discovers routes through a flooding mechanism: the first time a message is sent to an unknown destination, it is broadcast as a **flood packet** that propagates across the network until it reaches the target. Intermediate repeater nodes pass the packet along up to a configurable maximum number of hops.

Once a bidirectional exchange has occurred and a path is known, subsequent messages are sent as **direct packets** — targeted transmissions that follow the established route and are not rebroadcast by every node. This keeps network traffic low in established networks.

Because MeshCore companion nodes do not repeat or relay packets, the mesh relies on dedicated **repeater** nodes placed strategically in the network to extend range. Room servers similarly act as infrastructure nodes that handle group message storage and distribution.

All direct messages are **end-to-end encrypted** using the recipient's public key. Only the intended recipient can decrypt the contents. Channel (group) messages use a shared pre-shared key (PSK) known to all participants.

</details>

---

### 3.2 Communication Model

MeshCore uses two primary message types from a user perspective:

**Direct Messages (DMs):**
- Sent to a specific contact
- End-to-end encrypted
- Delivery is tracked; the sender receives an acknowledgement when the message reaches the recipient
- Route to the recipient is cached and reused; if the route becomes stale, a new one is discovered automatically

**Channel Messages:**
- Sent to a named group channel
- All members who share the channel's pre-shared key can receive and decrypt them
- Always transmitted as flood packets so all participants can receive them
- A default **Public** channel exists that any MeshCore node can join without a password

---

### 3.3 Node Roles

> **In plain words:** Most people only need a **Companion Radio** (the device they chat with). **Repeaters** are optional "relay stations" that make the network reach further. **Room servers** and **sensor nodes** are special-purpose.

| Role | Description |
|------|-------------|
| **Companion Radio** | A user-facing node with a GUI (or headless BLE/WiFi endpoint). Sends and receives messages. Does **not** repeat packets unless **Client Repeat** is enabled (Mgmt → Contacts). |
| **Repeater** | A relay node with no user interface. Receives and retransmits mesh packets to extend network coverage. Most commonly deployed as a fixed, solar-powered installation. Can be managed remotely via the GUI on a companion device. |
| **Room Server** | A group chat server. Stores and forwards the posts of its own room; you log in (with its password, if it has one) to read and write. Can be managed remotely in the same way as a repeater. |
| **Sensor Node** | A battery- or solar-powered node that periodically broadcasts sensor telemetry (temperature, humidity, CO₂, voltage, etc.) into the mesh. |

---

## 4. GUI Documentation

### 4.1 Main Interface Overview

> **In plain words:** The bottom of the screen always shows four buttons: **Contacts** (who is around), **Msgs** (your conversations), **Map** and **Mgmt** (all settings). The top line shows your name, battery, and small status icons. Everything else you need is reachable from these four tabs.

The GUI is organised around **four main tabs** shown in a permanent tab bar at the bottom of the screen. The tab bar is always visible regardless of what content is displayed above it.

| Tab | Purpose |
|-----|---------|
| **Contacts** | Lists all known mesh nodes; provides access to direct messages and node details |
| **Msgs** | **Channels**, **DMs**, and **Rooms** lists; group and direct message transcripts |
| **Map** | Interactive map showing GPS positions of nodes on the mesh |
| **Mgmt** | All device settings, diagnostics, and administration functions |

The active tab is marked visually. Tap any tab icon to switch to it at any time.

---

### 4.2 Status Bar

The status bar runs across the top of the screen and is always visible.

#### Left Side

- **Radio LED** — green = received, red = sent (250 ms); a yellow ✕ over it = duty-cycle limit reached, sending waits until airtime is available
- **?** (only when **Mgmt → UI → Quick Help** is Enabled, the default) — help for the screen you are on (every view: contacts, chat, map, each Mgmt page, editor …). The same texts appear behind the **?** in the WebUI's top bar. Tap the help header to close it. The **Quick Help** row at the top of the help switches this **?** off (or on) without going to Mgmt → UI.
- **Node Name** — your device's identity on the mesh, as seen by other nodes
- **Short status text** — for a few seconds the node name is replaced by a short status, e.g. `sort:a-z`, `DMs`, `tile download 40%` or a setting you just toggled

#### Right Side

The right side of the status bar can show **battery** or **duty cycle**; a **short tap** on the battery area switches the display:

- A short tap cycles **Percent → Volts → Duty cycle → Percent**. **Mgmt → UI → Battery %** sets percent or volts (saved; the tap changes it too).
- **Battery** — percentage (e.g. `85 %`) or voltage (e.g. `4.15 V`); the icon fill is green, orange at ≤ 35 % and red at ≤ 15 %; a plug symbol shows while USB power is connected.
- **Duty cycle** — live radio TX duty cycle as a percentage.

**Centre:** when there is room, the status bar shows the local time (`--:--` while the clock is not set). **Tap the clock** to jump to **Mgmt → Date/Time**.

#### Status Icons

| Icon | Meaning |
|------|---------|
| **WiFi** badge | green = has an IP, orange = connected without IP, grey = inactive. Tap: switch the companion transport to WiFi (asks first) |
| **BLE** badge | green = phone connected, blue = waiting for a phone, grey = inactive. Tap: switch the companion transport to BLE (asks first) |
| Walking person (orange) | **F-Advert Tracking** is on ([Page 8 — GPS](#page-8--gps)) |
| Radio LED | see *Left Side* above |

---

### 4.3 Navigation

#### Touch Devices

| Gesture | Effect |
|---------|--------|
| Tap | Select items, open detail views, press buttons, switch tabs |
| Long-press | Alternate actions — see the gesture reference in [Section 4.11](#411-touch-gestures-reference) |
| Swipe / drag | Scroll lists; pan the map. Long lists (Management pages, contacts, chats) show a thin scroll bar on the right with the current position |
| Swipe left/right | Switch sub-pages in Management, Contact detail, and Channels. A sideways drag that starts on a slider (or right next to it) moves the slider and never switches the page |
| Double-tap word (message detail) | Copy word to internal clipboard |
| Hold a message 1 s | Copy the whole message |
| Double-tap or hold (0.5 s) in a text field | Paste at that point; drag sideways to move the cursor |

How far the finger has to move before a touch counts as a drag, scroll or swipe is the same distance on the glass (in mm) on every touch device, matched to the T-Deck at the same UI zoom; a screen with smaller pixels (T-Display P4) therefore needs more pixels of movement.

#### T-Deck (Physical Keyboard + Trackball)

The T-Deck has a full QWERTY keyboard and a physical trackball, providing hardware navigation across the entire interface.

| Control | Effect |
|---------|--------|
| Trackball up/down | Scroll lists |
| Trackball left/right | Pan the map; in a text field move the cursor (stray escape codes are discarded so passwords stay intact) |
| Trackball click | Screen off (wakes on the next input); long press = Back; in the symbol/emoji pad it types the focused key |
| QWERTY keyboard | Direct text input; typing in a chat opens the composer with that letter. Shortcuts: [Section 4.12](#412-keyboard-shortcuts-t-deck) |

#### Elecrow CrowPanel & SenseCap Indicator

These devices are primarily touchscreen-driven. On the SenseCap Indicator, the button on the top edge switches the screen off and on (a short click; touch also wakes it). While a popup is open, the click only closes the popup. The button is read in its own background task, so a press is not missed while the screen is busy. Long press and double click do nothing there. The Heltec V4 user button works the same way.

---

### 4.4 Contacts Tab

The Contacts tab is the primary hub for discovering nearby nodes and managing direct communication.

#### Contact List

The list shows all currently known mesh contacts. A search field at the top filters as you type: part of a name, or 8 or more hex digits of the public key (WebUI also matches the type).

**Sorting and filtering:**

While on the **Contacts** tab, **short-tap the Contacts tab bar button** (not the list header) to cycle sort modes. The status bar shows the active sort for 5 s (`sort:last heard`, `sort:a-z`, etc.). WebUI: the sort button in the header (its choice is kept in the browser):

| Mode | Description |
|------|-------------|
| **Last Heard** | Most recently active nodes first (default) |
| **Last Message** | Contacts with the most recent incoming DM first |
| **Distance** | Nearest GPS contacts first (requires your position + contact GPS); contacts without GPS sort after those with coordinates |
| **Favs Only** | Show only favourite contacts |
| **A-Z** | Alphabetical by name |

In **Discovered** mode (below), sorting is fixed by recency — tab taps show `sort:recency` instead.

**Name colour:** each name is drawn in a colour derived from the node name; the same colour is used in chats and the log. It says nothing about status or delivery. Each row also shows how long ago the node was heard (e.g. `5m`).

**Type badges:**

| Badge | Colour | Node Type |
|-------|--------|-----------|
| `USR` | Grey | Chat user / companion radio |
| `RPT` | Orange | Repeater |
| `SVR` | Blue | Room server |
| `SNS` | Green | Sensor node |

**More badges on a row:** route **F** (blue, flood), **D** (green, direct) or **xH** (orange, hops); yellow **FAV** for a favourite, or **TEL** when it may request your telemetry (not both); green **GPS** when its position is known; a red envelope for an unread DM.

**Node ID (v0.9.15; after the name since v0.9.16):** each row shows the name first and then the node's ID (the first bytes of its public key; a long name is shortened so the ID stays visible), written in the hash size that node itself uses: `A3` = 1 byte, `A3F1` = 2 bytes, `A3F1C2` = 3 bytes (taken from its last advert). This replaces the former `1B/2B/3B` badge. If no advert of the node is known yet, the ID uses the **ID Bytes** setting (Mgmt → Map). Use it to match the IDs you see in paths, traces and on the map.

**Discovered Nodes view:**

**Long-press the Contacts tab bar button** (about **2 seconds**) or swipe the list sideways to toggle between the normal contact list and **Discovered** mode. The tab label switches to **Discovered**; entering it sends a node-discover request to all node types. The top row **Discover recent adverts** asks again; each row has **Add** (becomes a contact) and **Del** (removed from the list); an empty list shows *No new nodes*.

**WebUI:** the Contacts header has **◀ ▶** arrows (like Msgs) that switch to the **Discovered** page: name, type, hops, RSSI, SNR and how long ago it was heard, with **Add** (becomes a contact) and **Del** (removed from the list). **Discover** asks the nodes in range again; the list refreshes every 5 s while it is open.

---

#### Contact Detail View

Tap any contact to open its detail panel. The panel has up to two swipeable sub-pages.

**Page 0 — Contact Info**

| Field | Description |
|-------|-------------|
| Name + type badge | Node identity and type (USR/RPT/SVR/SNS) |
| Route | Flood, Direct or N hops, with the **RSTPath** button. A contact with no stored route that was last heard by a zero-hop advert shows **Direct** (`D` in the list, "Direct (seen 0H)" here and in the WebUI, #325) |
| Ping 0-hop | ZeroPing button and its result (SNR there/back) |
| Last heard | Relative age of the most recent advert from this node |
| Telemetry perm | Whether this contact may request your telemetry |
| GPS, Range / Bearing | Last reported coordinates and the distance/direction from you (when both positions are known) |
| Telemetry | Latest values after **Telem**: battery voltage `V=`, temperature, humidity, CO₂, TVOC |
| Key | The full 32-byte public key as wrapped hex text |
| Path tools | **Trace / Find / Edit / Map** with their results |
| Path | Current routing path with intermediate hop identifiers |
| Advert path | Path of the last advert received from this node (`direct` or the hop IDs) |
| Remote CLI | Companions only (see below) |

If a contact was removed while you had its detail open (for example after **auto-add** / **purge** ran on another tab), the detail view shows **Contact missing** with a visible **Back** button and returns to the list when you tap **Back** or anywhere on the header row.

**Header buttons on Page 0** (narrow screens show the short label in brackets):

| Button | Action |
|--------|--------|
| **Back** | Return to the contact list |
| **Msg** / **Admin** (Adm) / **Room** | Companions: open the direct-message chat. Repeaters: open the repeater admin page (Page 1). Room servers: open the room page |
| **Telem** (Tel) | Ask this node for its telemetry (battery, environment). The result appears in the detail lines; **NO PERMISSION** = the node does not share telemetry with you |
| **Tperm** (TP) | Toggle whether **this contact may request your telemetry** (all of base, location, environment on/off); the line **Telemetry perm** shows the current permission |
| **Ping** | Only for repeaters with a direct (zero-hop) route: a trace-based ping, the round trip appears on the **Ping 0-hop** line |
| **Map** | (instead of Ping, when the contact has a position or map tiles are available) Switch to the Map tab centred on this contact |
| **Fav** / **Unfav** | Toggle the favourite badge |
| **Remove** (Del) | Remove this contact (asks first) |

**Action rows in the detail body:**

| Row | Action |
|-----|--------|
| **ZeroPing** | Sends a zero-hop trace ping; only a repeater in direct radio range answers |
| **RSTPath** | Forgets the stored route; the next message to this contact is sent by flood and learns a new route |
| **Remote CLI: Allow / Block** | (Companion contacts, MeshCore 1.18) Allow this contact to run CLI commands on your device remotely. **Disabled** by default; only allow nodes you trust |

**Path tools (v0.9.15)** — the row **[Trace] [Find] [Edit] [Map]** below the ping line, also in the WebUI contact detail (**Trace / Find Path / Edit Path / Show Path on Map**):

| Button | What it does |
|--------|--------------|
| **Trace** | Sends a MeshCore trace along the stored route and back (the same trace the phone app sends). Shows each hop with the SNR at which it heard the trace, and the round-trip time. Routes with 2- or 3-byte IDs are traced with 2-byte IDs. Only repeaters pass a trace on: for a companion, room or sensor the trace goes to the **last repeater** of its route and back (shown as "to last repeater"); without any repeater on the route it shows "needs a repeater on the path". A contact without a known route can only be traced when it is a repeater in direct range. |
| **Find** | Standard MeshCore path discovery (a flood request the node answers with its route). The found route appears with a **[Use]** button that stores it as the contact's route. A companion only answers if you are its contact and it shares telemetry with you; repeaters, room servers and sensors only answer nodes on their access list (log in once, guest is enough), as in base MeshCore. |
| **Edit** | Type a route by hand: hex IDs (in your own hash size, **Mgmt → Advert → Path Hash Mode**), `direct` (zero hop) or `flood` (forget the route). |
| **Map** | Shows the contact's known path on the Map tab, drawn like a message path: contact → repeaters → this device. Uses the stored route; without one, the path its last advert came over. The overlay ends when you leave the Map tab. |

Both paths are kept across reboots: the stored route is part of the saved contact, the advert paths of the last 64 heard nodes are saved with the device state.

**Page 1 — Admin / Session** (swipe left; only available for repeaters and room servers)

See [Remote Repeater Administration](#repeater-administration) and [Room Server Session](#room-server-session) later in this section.

---

#### Sending a Direct Message

1. Open any contact in the Contacts tab and tap **Msg**.
2. The text editor opens with the recipient's name shown as the title.
3. Type your message (about 157 bytes minus the length of your node name; the counter shows what is left) and tap **OK** — or press **Enter** on a hardware keyboard.
4. The message is dispatched and appears in the **Msgs → Users** tab under the conversation thread for that contact.
5. A short badge in the message header shows delivery, retries, route and heard repeats (v0.9.15, device and WebUI):

| Part | Meaning |
|------|---------|
| `..` / `ok` / `x` | Waiting for the acknowledgement / delivered / not delivered |
| `r1`, `r2` … | Retry number (Auto Retry) |
| `F` / `D` / `3H` | Sent by flood / direct (zero hop) / over 3 hops |
| `2r` | Two repeaters were heard repeating it |

Example: `[ok D 2r]`. Received messages show the hops they took, e.g. `[D]` or `[3H 1r]`; your own channel messages show the heard repeats, e.g. `[2r]` (channels have no acknowledgement). In a chat, tap the sender's `<name>` to open that contact (channels: when exactly one contact has that name; room chats: the post's author, not the room). The same works in the message detail: the coloured sender name, the **Device:** line (DM), every hop row and every **Repeats** row open that contact (a hop ID only when it is unique, or when exactly one of the contacts with that ID is a repeater). Device and WebUI follow the same rule.

---

#### Repeater Administration

> **In plain words:** If you own a repeater, you can log in to it from here (with its admin password) to check its health or change its settings **remotely over the mesh**. If you only chat, you can skip this.

When a contact is a repeater (`RPT`) and you have its admin or guest password, **Page 1** on the contact detail panel provides a full remote-management console.

**Stage 0 — Login**

- Enter the admin or guest password (empty works when you are on its access list or it has no guest password; you get guest rights).
- Optionally tick **Save credential** to store it on the device for this repeater. It is stored **encrypted** (ChaCha20-Poly1305 with a key that stays in the device's internal flash: the SD settings mirror and backups contain only the ciphertext). Credentials saved by older versions are encrypted the first time they are used.
- Tap **LOGIN**. The result — OK, Fail, Timeout, or Send Fail — is shown inline.

**Stage 1 — Overview** (after a successful login)

Twelve tiles; grey tiles need admin rights, **Regions** needs read-write. Swiping back to the Info page logs out.

**Scrolling at high UI zoom:** when a Repeater Admin page does not fit the screen (for example the T-Deck at 133–200 % UI zoom, or a short panel), the whole page scrolls: drag it up or down, and a scroll bar on the right shows the position. The section header with **Back** and every button row (also **Refresh / Add / Delete / Save** under the lists, **Request**, **Clock Sync**, **Logout**) scroll with the page, so every control stays reachable. At 100 % on the T-Deck the layout is unchanged.

| Tile | Function |
|------|----------|
| **Status** | Fetch live statistics: battery, noise floor, RSSI, packet counters, uptime |
| **ACL** | View and edit the repeater's access control list |
| **Neighbours** | Scan for adjacent repeater nodes |
| **CLI** | Open a raw command-line terminal to the repeater |
| **Device** | Read and write device name, radio parameters, and TX power |
| **Advert** | Configure advertisement intervals |
| **Clock** | Read (and optionally set) the repeater's clock |
| **Telemetry** | View live environment sensor data from the repeater |
| **Passwords** | Remote password management |
| **Reboot** | Remotely reboot the repeater (requires a second confirmation tap) |
| **Regions** | The repeater's region scopes |
| **Logout** | End the session |

**Stage 2 — Overlay views**

Each tile opens a detailed overlay. Key views:

*Status* — battery (mV and %), uptime, RX/TX air time, last RSSI/SNR, noise floor, sent and received packets (total/flood/direct), flood/direct duplicates, TX queue and receive errors, plus your access level, the repeater's clock, firmware, owner, Repeat on/off and region home / flood allowed. Refreshes itself every 10 s while open.

*Access Control List (ACL)* — displays up to 112 bytes of ACL data parsed into individual entries. Each entry shows the contact name (or the 6-byte key prefix if unknown) and its role (Guest, RO, RW, Admin). Tap an entry to select it:
- **RO / RW / Adm** — change its role; **Del** — remove it; **Ref** — reload the list (Admin only)
- **Add** — enter a full public key (on the device a 6-byte prefix of a known contact also works); it is added as RW, change the role afterwards

*Device* — name, radio frequency, bandwidth, spreading factor, coding rate and TX power, each with its own **Edit** button, sent as soon as you confirm (radio edits need a **Refresh** first). Radio changes take effect after **Reboot – apply radio** (tap twice). Also: copy the public key, refresh the firmware version, Repeat on/off. Needs RW or Admin.

*Advert* — tap a preset to set it at once: flood 6 / 24 / 48 / 168 h, zero-hop 60 / 120 / 180 / 240 min, or Off. **Advert Flood** makes the repeater advertise now.

*Clock* — displays the repeater's current time. **Clock Sync** (WebUI: **Sync Clock**) sets it to this device's time (needs RW/Admin; the repeater refuses to go backwards, so set your own clock first).

*Telemetry* — requested when opened; **Request** asks again. Shows V, T, H, CO₂, TVOC as available, or *loading...* / *NO PERMISSION* / *no answer*.

*Empty values* (every page, device and WebUI alike) — a field shows *loading...* while its request is on the way or still queued, *no answer* once it was asked and nothing usable came back within the reply window, and `-` only when it was never requested (for example the owner on an old repeater firmware). On the Device, Advert and Clock pages a value without an answer is asked once more before the next one (a single lost radio packet no longer shows *no answer*). Status waits 10 s after a missing answer before it asks again, so *no answer* stays readable; **Refresh** / **Ref** asks again.

*Passwords* — Admin only: **Set** for the admin and the guest password.

*Neighbours* — count, then one row per neighbour (name or prefix, age, SNR); **ReDiscover** asks the repeater to discover its neighbours again, select a row and **DelNeigh** removes it.

*Regions* — the repeater's home and default region and its region list with flood allow/deny. Each region has three buttons: **SetD** makes it the default (shows **Def** when it is), **Set** makes it the home region (**Home** when it is), **Allow / Deny** switches flooding; tap a region's name to select it for **Delete** (WebUI: **Delete** on each row). Below: **Refresh / Add / Delete / Save** (RW needed). On 320 px screens at 200 % UI zoom a region takes two rows: name and flood state, the buttons below.

*CLI* — a terminal with scrollback. Type commands using the on-screen or hardware keyboard. **Last** puts the previous command back into the input. T-Deck: type directly, Enter sends, Backspace deletes, Alt+C clears the output.

---

#### Room Server Session

When the contact is a room server (`SVR`), **Page 1** provides a session console:

1. Enter the room password and tap **LOGIN**. A room without a password: leave the field empty and confirm (device and WebUI).
2. On success the **Room Console** shows the room transcript with **Send** and **Logout**; your role (Guest, RO, RW, Admin) is shown on the login status line (WebUI: access level in the status block).
3. **v0.9.15:** a successful login is remembered until you tap **Logout** or the device restarts (it is kept in memory only; the password is not stored for it — use **Save credential** for that), so opening the room again goes straight to the session. The device and the WebUI share this state: a login on one side shows as logged in on the other, and **Logout** on either side ends it on both. The last 6 rooms are remembered. While logged in you can also post from the room's chat view (Msgs → Rooms) on the device and in the WebUI (same login state, the password is never kept); otherwise the send answers **Log in first: Contacts > Room**.

---

### 4.5 Channels Tab (Msgs)

The Msgs tab has **three list frames**, cycled by swiping left/right on the list headers, using the **◀ ▶** arrows, or **short-tapping the Msgs tab bar button** while already on Msgs:

| Frame | Header | Contents |
|-------|--------|----------|
| **0 — Channels** | `Msgs N/MAX` (WebUI: `Msgs N`) | Joined group channels (`#index`, name, scope badge, unread border) |
| **1 — DMs** | `DMs` | Direct-message threads (non–room-server peers) |
| **2 — Rooms** | `Rooms` | DM threads with **room server** (`SVR`) contacts |

**Long-press the Msgs tab bar button** (about **2 seconds**) to open **Join channel**: enter the secret key, then a name.

#### Sub-page 0 — Channels (Group Messages)

Displays all joined channels. Each row: `#index` (yellow), a lock for private channels, the name, a count badge (red unread / total) and the scope badge; unread channels get a highlighted border.

**Opening a channel:** tap its row to open the full transcript.

**Joining a new channel:**
- **Device:** **Mgmt → Channels → Add channel**: `#name` creates the hashtag channel (key derived from the name, the same everywhere); any other name creates a **new private channel with a random key**. **Join channel** (or long-press the Msgs tab): the secret key, then a name.
- **WebUI:** **+ Add** on the Msgs list (name + optional key), or Mgmt → Channels.

**Inside a transcript:**

Messages in channel and DM transcripts are listed in the order they arrived on your device (#369), in the device GUI as in the WebUI, so a reply from a node whose clock is behind does not appear above your own message.

The header row (channel and DM threads) provides:

| Button | Action |
|--------|--------|
| **Back** | Return to the channel or user list |
| **Read** | Mark every message in this thread as read (clears unread badges) |
| **Newest** (**New** on narrow screens) | Jump scroll to the latest message at the bottom; scrolling to the bottom marks the thread read |
| **Custom** (or **Qck** on narrow screens) | Send **Custom QuickSend** text immediately (no editor); hold 0.7 s to preview it |
| **Send** | Open the message composer |

**Per-message quick replies (Q1 / Q2):**

- **WebUI:** each message row has **Q1** and **Q2** buttons (channel and DM). They fill the composer with **Custom QuickR1** / **Custom QuickR2** from **Mgmt → Messages**, expanded with route data from that message (see [Quick Send and quick replies](#quick-send-and-quick-replies) below).
- **Device (channels):** tap a message → **Reply** in the detail header (prefills `@[sender] `) → the composer shows **QuickR1** and **QuickR2** below the text field (same templates as Q1/Q2). DM threads on the device use **Custom** / **Qck** for QuickSend only; use the WebUI for per-message Q1/Q2 in DMs.

- Messages are displayed in IRC-style with sender names coloured consistently by node identity
- **Mentions (v0.9.16):** a name written as `@[Name]` anywhere in a message (the form **Reply** puts in front of an answer) is shown as that name in its name colour, without the `@[ ]`. Tap or click it to open the contact, on the device in the chat list and in the message detail, in the WebUI in the chat and in the message detail. It opens when exactly one contact has that name; otherwise a notice says so. The device shows up to 4 mentions per message this way; copying a message keeps the typed form.
- A message that is nothing but a shared contact or channel link (`meshcore://contact/add?...` / `meshcore://channel/add?...` — the same format as the phone app's QR codes) offers a one-tap add instead of opening the detail view: **WebUI** shows it as an **Add contact** / **Join channel** button in place of the raw link; on the **device**, tapping that message shows a confirm with the name (and contact type, or channel name) before anything is added. This also works inside a room server's **Room Console** (Contacts → room contact → session), on the same line that hold-to-copy uses. A message that only mentions such a link alongside other text is left alone
- **Tap any message row** to open the [message detail view](#message-detail-view) (full text, route, scope, repeats, delivery)
- **Short-tap the channel title row** (`#N name` + scope badge) to cycle that channel's **region scope** assignment (see [Region scopes](#region-scopes-geo-filter))
- **Long-press the Back arrow** (2 s) in the header to clear the entire channel transcript (asks first)
- **Long-press the channel title row** in the header to delete the channel from your device (confirmation required)

> **Phone / WebUI companion:** While Wi‑Fi or BLE companion transport is **connected**, new messages received on the device are stored as **already read**, so the on-device unread count stays lower after you read traffic on the phone app. Messages you read only on the phone **before** disconnecting are not synced as read — use **Read** on the device thread if badges remain.

> **Note:** The **Public** channel is the default open channel shared by all MeshCore nodes. If you delete it, use **Mgmt → Channels → Restore Public** (WebUI: **Public**); it is added automatically only on a first start with no channel file. Deleting your last channel is respected: the empty list stays empty after a restart.

#### Region scopes (geo-filter)

**Region scopes** limit which geographic area a **flood** channel message is tagged for. They are optional; most traffic works without them.

| Where | What you see |
|-------|----------------|
| **Channel list row** | Scope badge: the scope name in **blue** = assigned to this channel; in **orange** = taken from the **Default Scope**; **None** = no scope; **Unscp** (WebUI: Unscoped) = sent without a scope |
| **Channel transcript title** | Same badge beside `#N channelname` (an Unscoped channel shows None here) |
| **Message detail** | **`Scope: name`** (or omitted when none) — the scope active on that packet when it was sent/received |
| **Mgmt → Channels** | Define scopes, set **Default Scope**, per-channel **Scope** / **Share** / **Del** |

**Configure scopes:** **Mgmt → Channels → Scopes** (add named regions with keys). **Default Scope** is the scope used by every channel whose Scope is **Def**. Per channel, **Scope** in Mgmt → Channels opens a list to choose from; a short tap on the transcript title cycles Default → each scope → Default.

When you send on a scoped channel, the firmware applies that channel's scope before transmit (`applyRegionScopeForChannel`). Incoming messages store the scope name on the RAM message row so detail view can show it.

**A reply keeps the scope of the message it answers (Reply With Scope):** when you use **Reply** (or **Q1** / **Q2** in the WebUI) on a channel message, the reply is sent with the scope that message arrived with, so it reaches the region it came from even when the channel is set to another scope. While you write such a reply, the device composer shows `[Reply:name]` and the WebUI channel header shows **Reply: name** instead of the channel's scope. This holds for that one reply: the next message in the channel uses the channel's scope again. In the WebUI the reply ends as soon as the text no longer starts with the inserted `@[sender]` mention; the header then shows the channel's scope again and the message is sent with it. A message that arrived without a scope, or with a scope this device does not have under **Scopes**, is answered with the channel's scope. To always use the channel's scope, set **Mgmt → Messages → Reply With Scope** to **Disabled** (device and WebUI, same setting).

**Per-channel choices (v0.9.15):**

| Choice | Sends as |
|--------|----------|
| **Default (#yourdefault)** | Uses the node's Default Scope; with no Default Scope set this is a plain flood. (Was labelled "None" before.) |
| a named scope | Flood tagged for that region |
| **Unscoped (all repeaters)** | Only offered when a Default Scope is set: a plain flood without any region tag (MeshCore `CMD_SET_FLOOD_SCOPE_KEY` variant 1). Channel list badge: `Unscp`. |

Note: whether repeaters forward an unscoped flood depends on their own settings (repeaters can limit unscoped floods); devices in direct radio range always receive it. The old global "Unscoped flood" switch is gone: every send set its scope right before sending, so the switch was always reset.

**Discover regions (v0.9.15):** **Mgmt → Channels → Scopes → Edit → Scan** (WebUI: **Discover Regions** in Mgmt → Channels). Like the phone app, it finds the repeaters in direct range (zero-hop node discover) and asks each for its regions (MeshCore anonymous "regions" request, sent direct). The names that come back are listed; tap **Add** to create the scope (**Have** = already exists). Only repeaters in direct range can answer.

#### Message detail view

> **In plain words:** Tap a message to see more about it: who sent it, when, whether a direct message was delivered, how many hops it took and how strong the signal was. Beginners mostly need **Reply**, **Resend** and **Del**.

Open from any **channel**, **DM**, or **room** transcript by tapping a message line. Opening marks that message read. Scroll vertically for long content.

<details>
<summary>🔧 Message detail fields in full (device and WebUI)</summary>

**Detail header (device)**

| Button | Channel | DM / room |
|--------|---------|-----------|
| **Back** | Return to transcript | Return to transcript |
| **Reply** | Opens composer; after send, returns to transcript. In **Reply** mode the editor offers **QuickR1** / **QuickR2** below the field | — (no Reply button on device DMs) |
| **Resend** | Shown as a 4th button alongside Reply, only on a channel message **you sent**. Sends the same text again as a brand-new message — the original is not touched or replaced | Shown in place of Reply, only on a message **you sent**. Same behavior |
| **Del** | Delete this message from RAM | Same |

**Body layout (top → bottom)**

1. **Message text** — full body; channel messages show `Sender:` prefix in nick colour. **Replace HashCodes** applies to `[XX]` tokens in the text (see [§6.1](#replace-hashcodes)).
2. **Metadata block** (varies by type):

| Field | Channel | DM / room |
|-------|---------|-----------|
| **Device:** | — | Peer name, optional duplicate count, path-hash prefix `[XX]` |
| **Sent:** | Sender's timestamp from the packet (if present) | Same |
| **Received:** | Local receive time, or relative age if RTC unset | Same |
| **Scope:** | **`Scope: name`** when the packet carried a region scope | Same |
| **Delivery:** | — | **Pending** / **Pending (retry N)** / **Delivered** / **Delivered (Nms)** / **Not delivered** |
| **Last heard:** | Sender contact's last activity (by name match) | Peer contact's last activity |
| **Diagnostics lines** | `Path: … | SNR: …dB` and `RSSI: …dBm | Repeats: N` (`--` when unknown) | Same |

3. **Path block** (when route data exists):

| Line | Meaning |
|------|---------|
| **Path: Flood** / **Path: N hops** / **Path: Direct** / **Path: Direct (N hops)** | Route type and hop count |
| **1) … 2) …** | Hop list, **closest-to-you first**; hop names use contact lookup / hash labels; the first hop (heard directly) shows the SNR |
| **(hop list unavailable)** | Flood/direct hint without full path bytes |

**Tap the `Path:` line** to open the Map tab with that message's hop overlay ([§4.6](#route-overlay-message-path)).

4. **Repeats block** (when overheard repeaters were recorded):

```
Repeats:
1) [hash/name] …
2) …
```

Lists repeaters that rebroadcast the same packet (not the same as the routing path).

Each line shows the repeater's ID hash in brackets. When several of your contacts share that hash (#250):

- exactly one of them is a repeater: its full name comes first, then the others, e.g. `AT-KO-Flandorf1/AT-7_ (2) [23]`;
- otherwise all candidates are listed, e.g. `AT-W_/AT-H_/AT-S_ (3) [06]`.

Each candidate is shortened to the first letters that tell it apart from the others (`_` marks a shortened name). The number in brackets is how many contacts match. The WebUI message detail shows the same candidates with full names, and lists all of them in the tooltip.

**Other actions in detail**

- **Double-tap a word** to copy it to the clipboard
- **Text selection** (where supported): drag to select lines in the detail body

#### WebUI message detail

Tap a message row in **Msgs** (channel or DM). The WebUI detail page mirrors the device fields in sections:

| Section | Fields |
|---------|--------|
| **Message Body** | Full text (hash replacement applied) |
| **Delivery / Route** | **Delivery** (DM), **RSSI**, **SNR**, **Route** summary + hop path HTML, **Show Path On Map**, **Flood**, **Repeats**, **Repeat count** (own messages), DM **Expected ACK** / **Wait** / **Trip** / **Read?** |
| **Metadata** | **Kind**, **Scope** (packet scope), **Sent**, **Received**, **Sender**, **Chars** |
| **Raw** | **Route Raw**, **Text Raw** (debug) |

Header: **Back**, **Del**, **Resend** (on a message you sent — channel or DM, sends the same text again as a new message), **Reply** (when a sender is known — prefills composer for channel or DM).

</details>

#### Sub-page 1 — Users (Direct Message Threads)

Lists DM conversations with non–room-server contacts in the order they started (up to 32; the least recently active one is dropped when full). Each row shows contact name (identity colour) and an unread border when new messages exist.

**Opening a thread:** tap it to view the full conversation history.

**Deleting a thread:** long-press the **thread title row** in the transcript header and confirm (same gesture as deleting a channel). Empty threads are pruned automatically.

**DM transcript header:** **Back**, **Read**, **Newest**, **Custom/Qck**, **Send** — same as channels, but no **Reply** on individual messages in detail view; use WebUI **Q1/Q2** on DM rows for quick replies. The red **Del chat** button right of the contact name deletes the whole chat (asks first; v0.9.15, #227). Tap the sender's name in a chat to open that contact.

#### Sub-page 2 — Rooms

Same list layout as DMs, but only threads whose peer is a **room server** (`SVR`). Open a room thread like a DM transcript (message detail, delivery, path — same layout as DMs).

**Room admin vs room thread:** The **Msgs → Rooms** list is for DM-style message history with that server contact. **Login** is under **Contacts → room server → Page 1**; once logged in you can also post from Msgs → Rooms ([Room Server Session](#room-server-session)). WebUI: open **room-admin** from contact detail or map popup on `SVR` markers.

---

### 4.6 Map Tab

The Map tab shows an interactive geographic view of all GPS-enabled mesh nodes.

#### Map Display

| Element | Meaning |
|---------|---------|
| Blue circle with dot | Your current location ("ME") |
| Node badge | A contact with a known position. The text is the contact name, cut to 7 characters (**Mgmt → Map → Device Names**, default Enabled), or with Device Names Disabled the node ID `[hash]` (width: **Mgmt → Map → ID Bytes**); tap the badge for the full name. **Fill = node type** (companion black, repeater orange, room server blue, sensor green), **border colour = hop count** (how far away the node was heard). **Badge Size: Compact** draws them smaller (node IDs in a tiny font) |
| Yellow ring | The selected node; it is drawn on top of nodes at the same spot (#303). WebUI: the marker whose popup is open |
| Info card (bottom-left) | The selected node: name, **(n/x)** when several nodes share the spot, and one line with type, hops, distance and age. Tap the card to open the contact |
| Info box (top-left, blue) | Altitude, speed (km/h, estimated from GPS) and zoom level; toggle with `T` (WebUI: **Alt Info Bar**) |
| Zoom badge `Z<n>` (top-left) | Shown briefly after zooming |
| Blue "No map tiles" banner | No tiles available (neither saved nor from the network). A second line says what to do: *Mgmt > Map: Network Tiles on + WiFi* (Network Tiles off and no saved tiles) or *Join a WiFi with internet: Mgmt > WiFi* (Network Tiles on, but no WiFi network joined). The WebUI **Mgmt → Map** page shows the same hint. See [Show a map](#show-a-map-map-tiles) |
| Orange "No GPS fix" / blue "GPS off" banner | GPS is searching for a fix / GPS is disabled |
| Light-blue ring around ME | GPS accuracy (HDOP × 2 m) |
| "Map data from OpenStreetMap" (bottom-right) | Attribution |

#### Map Controls

**Touch / on-screen buttons:**

| Control | Action |
|---------|--------|
| Drag | Pan the map in any direction |
| **+** / **−** buttons | Zoom in / zoom out (can be hidden in settings) |
| D-pad arrows | Coarse directional pan (can be hidden in settings) |
| **ME** button | Jump to your current GPS location and re-centre the view (shown with the D-pad buttons, **Navigation Btn**) |
| Tap a node | Select it and show the info card |
| Tap the selected node again, or tap the info card | Open the contact detail |
| Tap a spot with several nodes | Cycles through them: **(2/3)** … on the info card |
| Tap empty map | Clear the selection |

**T-Deck keyboard shortcuts while in the Map tab:**

| Key | Action |
|-----|--------|
| `W` | Pan up |
| `A` | Pan left |
| `S` | Pan down |
| `D` | Pan right |
| `I` | Zoom in |
| `O` | Zoom out |
| `R` | Re-centre on your location |
| `Enter` | Re-centre and turn on follow-me |
| `T` | Toggle the altitude bar |

#### Route overlay (message path)

From a **DM or channel message detail** view, tap the **Map** button at the right end of the **Path:** row (a tap on the row itself does the same) to open the Map tab with that message's hop path drawn. The button is shown only when there is something to draw (a hop path or a sender with a position). While the overlay is active:

- The line runs from the **sender** (green; received messages whose sender has a position) through every **repeater** in packet order (orange) to **this device** (cyan).
- Repeaters without a known position are not dropped: the line over them is **dashed** and labelled with their IDs, up to three (`A1 B2 C3`); longer gaps show the first two and the rest counted (`A1 B2 +3`). Unknown hops before the first or after the last known point get a short dashed stub (about 28 px) with their IDs, pointing away from the route (west / east when only one point is known); the WebUI map draws the same. The IDs are also listed as hop rows in the message detail.
- An ID that several of your contacts share is uncertain: it is part of the dashed gap, marked `A1?`, and **every** matching contact with a position is drawn as a **hollow** circle (up to 8), because it is not certain which one it was.
- Received messages without a stored path still show sender → this device.
- Only contacts on that path remain visible on the map.

To return to the normal map (all GPS contacts), **leave the Map tab** (switch to Contacts, Messages, or open a contact from the info card): the overlay is cleared when you leave. The same overlay opens from a contact: contact detail → **[Map]** in the path tools row.

#### Map Tiles

The map renders from two sources:

1. **Saved tiles** — slippy-tile image files stored in the standard `{z}/{x}/{y}.png` directory hierarchy on the storage chosen in **Mgmt → Global → Primary Disk** (internal storage or SD card). The root tiles directory is configurable in **Mgmt → Map → Tiles Folder** (default `/tiles`). The GUI caches up to 32 tiles in device RAM (fewer on boards with less memory; LRU eviction) to minimise repeated SD card reads during panning.
2. **Network** — tiles downloaded over WiFi from the **Tile Source** (Mgmt → Map: OpenStreetMap, OSM Germany, OpenTopoMap, Humanitarian, CyclOSM or a custom URL) when **Network Tiles** is enabled and WiFi is connected. Missing tiles are fetched on demand and, when **Local Tiles** is also enabled, saved under **Tiles Folder** on the storage selected by **Primary Disk** (internal flash or SD card).

Without saved tiles and without a WiFi connection the map is black with the *No map tiles* banner, but node positions are still plotted correctly.

#### Tiles Directory Picker

Navigate to **Mgmt → Map → Tiles Folder → Open** to choose which folder on the SD card contains the tile images. A folder browser opens at the current Tiles Folder on the SD card (pages with **more >>** / **<< prev**). Tap a directory name to enter it, tap `..` to go up, and tap **Use** to confirm (or **Cancel** to leave the path unchanged).

---

### 4.7 Management Tab

> **Help on every page (v0.9.15):** the **?** button in each page header (right of the < > arrows) opens a short help for that page; drag to scroll, tap the header (**Back**) to close. Some features have their own help: tap the label **Path tools ?** (contact detail), **Touch Calib. ?** and **USB Companion ?** (UI page), **Primary Disk ?** (Global) and **Scopes ?** (Channels). The WebUI shows the same texts: **?** in the page header and next to Path tools, Primary Disk, USB Companion, Touch Calib., Scopes, Observer uplink (MQTT) and the map layer buttons.

The Management tab provides access to all device settings and administrative functions. Swipe left or right on the **overview grid**, or use the **◀ ▶** header arrows on a settings page, to navigate. There are **23 settings pages** (plus a three-page overview grid). Tap a tile on the overview to open that page. The page numbers below are reference numbers; the arrows and the overview follow the order shown in the [Overview Grid](#overview-grid).

**Switches:** every on/off setting in Management shows **Enabled** / **Disabled** (device and WebUI).

#### Which pages do I need first?

> **In plain words:** There are 23 pages, but you will rarely touch most of them.

| Priority | Pages | Why |
|----------|-------|-----|
| **Set up once** | **Global** (name), **Radio**, **Advert**, **Date/Time** | Your identity and being able to talk to others |
| **Comfort** | **UI**, **Light**, **Sound**, **Lock**, **Messages** | Screen, sounds, quick replies, auto-lock |
| **Connect** | **WiFi**, **BLE** | Phone app and browser access |
| **Location & maps** | **GPS**, **Map** | Share position, show tiles |
| **Group & contacts** | **Contacts**, **Channels** | Who is added automatically, private channels |
| **Look & diagnose** | **Stats**, **Log**, **Sensors** | Signal quality, received packets, readings |
| **Special / advanced** | **CLI**, **Backup**, **Alarm**, **MQTT** | Command line, SD snapshots, remote siren, observer uplink |

#### Overview Grid

The overview has **three pages** (dots under the header), each a 3×3 grid filled left-to-right, top-to-bottom in the same order as the header-arrow pager. Swipe horizontally on the grid, or use the header arrows while the overview is showing.

| Overview page | Tiles (tap to open) |
|---------------|----------------------|
| **0** | Global, WiFi, BLE, **MQTT**, UI, Light, Lock, Map, Sound |
| **1** | **CLI**, GPS, Radio, Advert, Messages, Stats, Log, Sensors, Contacts |
| **2** | **Backup** (shows *SD not available* without a card), Channels, Date/Time, **Alarm** (shows **Not supported** on hardware without a buzzer or speaker) |

GPS is hidden on builds without GPS support; the later tiles then move up by one.

#### Page Index

| # | Page Name | Contents |
|---|-----------|----------|
| 0 | **Global** | Name, identity and **Identities**, firmware version / commit / build hash, system info, **Primary Disk**, **Reboot** / **Shutdown**, coprocessor info and actions (board-specific) |
| 1 | **WiFi** | Profiles, AP/STA credentials, static IP, WebUI, live link status, **Use WiFi** transport |
| 2 | **BLE** | **Custom PIN**, live link status, **Use BLE** transport, stack **Restart** (some boards), **BLE + WiFi** turn off |
| 3 | **UI** | Brightness, **Disp. Timeout**, **Quick Help**, **Battery %**, **Vibration** (T-Display P4, device and WebUI), UI Zoom, **Rotation**, **Color Scheme** (Dark/Light), **Battery 100%** calibration, **USB Companion**, **Touch Calib.** |
| 4 | **Light** | Keyboard light/blink/timeout (T-Deck+), **KB Language**, display blink, **Blink Bright** — not theme (see UI) |
| 5 | **Lock** | Autolock, **Security Lock** (PIN / Pattern), **Lock Now**, **Screen Saver**, lock background (**None / Picture / Channel / Sensors**), lock channel, PNG path, text colour, preview, timer |
| 6 | **Map** | **Navigation Btn**, zoom buttons, **Alt Info Bar**, **Def. Follow Me**, **Default Zoom**, **Device Names**, **ID Bytes**, **Badge Size**, **Tiles Folder**, local/network tiles, **Tile Source** preset, **Custom** tile URL |
| 7 | **Sound** | **All Sounds**, **When Connected**, **Quiet Hours**, volume, boot/DM/channel/ack sounds (each with a **Play** preview) |
| 8 | **GPS** | Enable/interval/pins/AutoBaud, status diagnostics, manual location, **Use Map Center**, **Tracking**, **Advert Location** |
| 9 | **Radio** | Freq, BW, SF, CR, Power, **Duty Cycle** (percent), advanced **CAD / Int. Thresh / AGC Reset / Flood / Direct TX Dly**, airtime factor, live duty, **TX Budget** |
| 10 | **Advert** | Auto 0-hop/flood intervals, advert location, path hash, manual advert + **Scan Rpts** (15 s) |
| 11 | **Messages** | QuickSend/QuickR1/QuickR2, clear RAM, retry/ack, **Replace HashCodes** |
| 12 | **Stats** | Live RSSI/SNR/margin graphs, noise floor, airtime, mesh packet counters, RAM usage, **SD Store** |
| 13 | **Log** | Scrollable log of received and sent packets with per-packet detail |
| 14 | **Sensors** | Live sensor graphs, calibration offsets, telemetry publish settings (formerly the separate **Tele** page) |
| 15 | **Contacts** | Auto-add, types, max hops, manual add, **Purge** actions |
| 16 | **Channels** | Add/join, **Restore Public**, **Scopes** (incl. **Discover regions**), **Default Scope**, per-channel Scope/Share/Del |
| 17 | **Date/Time** | Manual **Date/Time**, **Clock** 24h/12h, **Date Order**, **GPS Time** sync, NTP timezone/server, **NTP Sync every**, **Sync Prio1–3**, **NTP Status** |
| 18 | **CLI** | Local command-line shell for the node |
| 19 | **Backup** | SD backup slots: **New**, **Refresh**, **Restore**, **Delete**, **Repair**, **Multi-sel** (also in the WebUI) |
| 20 | **Alarm** | Remotely-triggerable siren: DM/channel trigger phrases and match modes, sender/channel filters, display and keyboard blink |
| 21 | **MQTT** | Observer uplink to the MeshCore analyzers or your own broker: IATA code, RX/TX packets, status interval, owner, three broker slots ([Page 21](#page-21--mqtt)) |
| 22 | **Update** | Online firmware update: checks the GitHub release for this board, shows the new version and installs it; hidden on boards without a release file ([Section 6.9](#69-firmware-updates)) |

---

#### Page 0 — Global

> **In plain words:** Your node's name and identity, system information, storage, and reboot. **Name** is the one setting everyone should change. Leave the key and storage actions alone unless you know what you want.

**Identity**

| Row / control | Action |
|---------------|--------|
| **Name** | Tap **Edit** to rename the node (advertised on the mesh). |
| **Device ID** | Read-only short hex prefix of your public key (width follows **Mgmt → Advert → Path Hash Mode**: 2 / 4 / 6 characters). **Long-press** the row to copy `Device ID: …` to the clipboard. |
| **Public Key** | Tap the row or **View** to open the **Identity** detail (scrollable): name, grouped public key, private key (if export is enabled), **SD key file** path, and **SD bundle** path (`/meshcore_identity.json`). **Long-press** a section in the detail view to copy that block (public key as raw hex, etc.). |
| **Save key to SD** | Tap the path area to edit the SD key file path; tap **Save** to write identity to SD (also writes the bundle JSON). |
| **Load key from SD** | Tap the path area to edit; tap **Load** to import identity from SD. It asks first; the current key stays under **Identities**. |
| **Set private key** | Tap **Set** to paste a **128-character hex** private key (replaces the node identity; advanced). |
| **Identities** | Shows how many identities (keys) are saved; **Open** lists them (up to 4 on Internal, 8 on the SD card) with storage, name and short key. Select one, then **Use** (switch to it and reboot), **New** (create one), **Copy** (to the other storage) or **Del** (not the active one, never the last one). **\*** marks the key the device runs with. **Del** removes every copy of that key (Internal and SD); with the **Internal** or **SD** filter only that copy. The confirm dialogs show the name and the short key, because several identities can carry the same name. Restoring a backup makes the backup's key the one in use, also after later reboots. Switching changes only the key and node name; contacts and settings stay. Also in the WebUI (**Global → Identities**). |

**Admin** (read-only, refreshes about every 500 ms while visible)

| Field | Meaning |
|-------|---------|
| **Uptime** | Time since boot |
| **Firmware** / **Build** | **MCTerm vX.Y.Z (MeshCore vX.Y.Z)**: the MC-Term release and the MeshCore version it is based on (also on the start screen). **Build**: git commit and **build hash** (8 hex digits); the build hash is the same on every board built from the same source, so you can see at a glance whether two devices run the same build. The WebUI Global page shows **Firmware**, **Build** (commit, build time), **FW Hash** (build hash) and **Image** (this board's binary hash). |
| **Heap** | Free internal RAM (and minimum seen) |
| **PSRAM** | External RAM free/total (or `none`) |
| **Flash** | Flash chip size |
| **Sketch** | Firmware partition used/free |
| **CPU** | CPU frequency |
| **Chip** | ESP32 variant, revision, core count |
| **Reset** | Last reset reason (e.g. PowerOn, SW, Panic, Brownout). The last 8 reasons are kept across restarts. **Brownout** means the supply voltage dropped too low: check battery and cable. After a crash (Panic, watchdog) the next start writes one line `panic: <reason> pc=0x… task=…` to the restart/event log (for `abort()` the reason itself names the PC); the full record (code address, caller addresses, task, uptime) and the code address of the last software restart are printed on the USB serial log at that start and kept for the debug CLI `test resets` |

**Actions**

| Row / button | Action |
|--------------|--------|
| **Storage** | Summary of primary data stores (internal vs SD usage). |
| **FW upgrade** | Hint only on device: upload a `.bin` from the WebUI **Global** page in the browser (not from the touchscreen). |
| **Primary Disk** | (SD-capable builds) Toggle **Internal** vs **SD Card** for the authoritative binary prefs blob. **`/MCTerm/prefs.txt`** on SD stays in sync when a card is present (§8.1). Switching copies all managed settings; wait for progress to finish before removing the card. If the card does not answer at a start, that start runs from internal and the SD choice is kept: the next start with the card uses the SD again. |
| **Format SD** | (device and WebUI) Erases the whole SD card and creates a new empty file system after a confirmation: map tiles, backups and all other files on the card are gone, data on Internal stays. Only while **Primary Disk = Internal** (with SD as Primary Disk the card holds your live data). On the CrowPanel 7 and T-Display P4 the device restarts and formats the card at the next start, before WiFi starts. On the **SenseCAP Indicator** the RP2040 module formats its card (FAT32 up to 32 GB, exFAT above); it needs the RP2040 firmware from this release (build 20261106) or newer, with an older RP2040 image the row is not shown. The SenseCAP reports the card in three states: **ready** (nothing extra shown), **no card** (WebUI Global: "SD card: No SD card", Format SD greyed out) and **needs formatting**, a card that answers but has no file system (device: the button reads **Format SD card (needed)** in red; WebUI: "SD card needs formatting (Format SD below)" and the button **Format SD card (needed)**); a failing card shows "SD card error". Refused while the advert files are kept on the SD card (Storage shows **· adverts, guardian on SD**): "Advert files are on the SD card: not formatting". The format runs in the background; other SD access (map tiles, file manager) fails meanwhile. On boards with their own SD slot the card state is not reported yet. A card without a usable file system (for example a GUID partition table from a Mac) shows **Format SD card (needed)** in red; formatting gives it a new partition table and FAT file system. |
| **Reboot RP2040 (HW)** | (**SenseCap Indicator** only) Double-tap to reset the RP2040 coprocessor via the board reset line. |
| **Reboot** | Restarts the ESP32 companion (confirm where prompted). |
| **Shutdown** | (v0.9.15) Saves everything exactly like Reboot (and cancels if saving fails), then powers off like the MeshCore `poweroff` command (deep sleep, radio/GPS/display off). Tap again within 5 s to confirm. Start it again with the reset button or the power switch. Also in the WebUI next to Reboot. |
| **Firmware update** | Opens **Mgmt → Update** (online updater, [Section 6.9](#69-firmware-updates)). |
| **Update ESP32-C6** | (**Elecrow CrowPanel 7"** and **T-Display P4**) Double-tap to flash the WiFi/BLE coprocessor from the embedded image on next boot (about 1 minute; the device restarts twice). If C6 firmware is outdated, a red banner warns that **WiFi is blocked** until updated, and at start the device asks once: **Update ESP32-C6** with **Update** / **Later** (**Later** asks again at the next start). A C6 that is newer than MC-Term's is not touched. If the update is interrupted, the C6 keeps its previous firmware and the next start tries again (up to 3 times). |
| **Coprocessor** | (Boards with a second chip) **Chip**; on CrowPanel 7 also **Host lib** / **Slave FW** / **Bundle** (the ESP-Hosted versions on both sides and of the embedded C6 image -- they must match); on the SenseCAP Indicator **Host**, **Link**, **Role**, **Status**, **Env** and **Sensors** of the RP2040 coprocessor. |

On **CrowPanel 7**, identity save/load/view/set actions are disabled while C6 firmware is outdated (update C6 first).

Contact purge is on **Mgmt → Contacts**, not Global.

---

#### Page 1 — WiFi

> **In plain words:** Choose whether the device **creates its own WiFi** (Access Point — easiest, connect your phone straight to it) or **joins your home/hotspot WiFi** (Station). You need WiFi for the browser interface (WebUI), internet map tiles and NTP time. WiFi and Bluetooth are not used as the companion link at the same time on most devices.

WiFi settings are stored in **saved profiles**. Changes go into an **editor** first and are written in one step, so adding or editing a network never drops the current connection: **Save** stores the profile, **Connect** stores it and switches to it, **Cancel** drops the changes. Use **Pick** to switch profiles (each profile has its own mode and credentials). See [§8.3 WiFi Profile Management](#83-wifi-profile-management).

| Control | Description |
|---------|-------------|
| **Profile** | Active profile name. Tap **Pick** to open the profile list (each row shows **AP** or **STA**). Tap **Select** to activate a profile and apply its settings; tap **Del** to delete (with confirmation); tap the **name** to edit that profile without switching to it. |
| **New Profile** | Tap **Add** and enter a name: the editor opens with an empty Station profile (DHCP). Fill in the fields, then **Save** (keep the current connection) or **Connect** (switch to it). |
| **Mode** | **Access Pt** or **Station**. Tapping it, or any field below, opens the editor for the active profile; nothing changes until **Save** or **Connect**. |
| **Save / Connect / Cancel** | (Editor) Last row while editing: **Save** writes the profile, **Connect** writes it and switches the WiFi to it, **Cancel** drops the changes. |
| **AP SSID** | (AP mode) Network name clients connect to. Default: device node name (sanitized). Empty stored value uses the node name at runtime. |
| **AP Password** | (AP mode) WPA2 password (8–63 characters). Default when unset: BLE PIN as six digits plus `00` (e.g. PIN `123456` → `12345600`). |
| **AP Clients** | (AP mode) Up to **3** devices may associate. DHCP is provided by the device at **192.168.4.1/24**. |
| **SSID** | (Station mode) Tap **Edit** to enter the upstream WiFi network name. |
| **Password** | (Station mode) Tap **Edit** to enter the network password. |
| **IP Mode** | (Station mode) **DHCP** or **Static**; when Static, edit IP, subnet, gateway, and DNS fields below. |
| **WebUI** | Enable or disable the WebUI feature (persisted). Does not bind port 80 by itself. |
| **WebUI Server** | Read-only: **Running** = HTTP/WebSocket listener active; **Stopped** = disabled, not on WiFi, or no IP yet. |
| **Live status** | Shown at the bottom of the page (values matter when WiFi transport is active on this boot): **Active**, **Link**, **Has IP**, **Role** (AP/STA), mode-specific rows (**AP SSID** / **AP MAC** / **Stations**, or **SSID** / **RSSI** / **STA MAC**), then **IP**, **Subnet**, **Gateway**, **DNS1**, **DNS2**. |
| **Switch to WiFi** | Tap the **WiFi** badge in the status bar to make WiFi the companion transport (asks first, switches without reboot); the row here shows **Info: Switch to WiFi**. Not in the WebUI. |

**Several profiles (v0.9.15):** in Station mode the device tries all saved profiles in turn until one connects, also while the screen is off. If WiFi stays down for more than a minute despite several attempts, the WiFi driver is restarted on its own (at most every 2 minutes; the device itself is not restarted).

**Static IP (STA):** When **IP Mode** is **Static**, edit **Static IP**, **Static Subnet**, **Static Gateway**, **Static DNS1**, and **Static DNS2** above the live block.

**Access Point mode:** The device hosts its own WiFi network. Connect a phone or PC to the AP SSID, then open the WebUI at **`http://192.168.4.1`** (when WebUI is enabled). The same URL works whenever the status line shows the AP address.

**Station mode:** The device joins an existing router or hotspot. Use the IP shown under **IP** for the WebUI (e.g. `http://192.168.1.45`).

**Network check (every board with WiFi):** while connected in Station mode the device pings the WiFi router (gateway) once every 20 s in the background; there is no setting for it. The result is not shown on screen or in **Mgmt → Log**: it appears only in the USB serial log and, after 3 failed pings in a row, as an entry in the restart/event log that is kept over restarts and printed on the USB serial log at the next start.

The WebUI **WiFi** page mirrors these fields (Mode, AP SSID/password, STA SSID/password, static IP options) in the same profile editor (**Save** / **Save & connect** / **Cancel**); the **WebUI** row is saved with the page **Save**.

---

#### Page 2 — BLE

> **In plain words:** Bluetooth lets the phone app talk to your device. The **Custom PIN** is the six-digit code you type when pairing. It is also the password for the browser interface.

(On builds without a BLE PIN the page shows **BLE: -**.)

| Control | Description |
|---------|-------------|
| **Custom PIN** | Six-digit fixed PIN for BLE pairing. Tap **Edit** to change. Enter this on the phone/app when prompted. |
| **Active** | **Yes** when BLE is the companion transport on this boot. |
| **Use BLE** | When WiFi is active instead, tap **Use BLE** to switch transport without a reboot (all boards). |
| **Link** | **Connected** / **Not connected** to a BLE client. |
| **RSSI** | Client link RSSI in dBm when connected; `-` otherwise. |
| **Name** | Advertised BLE name (a name prefix followed by the node name). |
| **Addr** | Local Bluetooth address (once the stack is up). |
| **Last err** | Last BLE start error text, or `-`. |

**CrowPanel 7 and T-Display P4:** Bluetooth runs on the separate WiFi/BLE chip. If its Bluetooth part hangs (and 90 s have passed since Bluetooth first started), only that chip is restarted; the device itself does not reboot.
| **BLE stack → Restart** | (Non–CrowPanel builds, BLE active) Restarts the BLE stack without a full reboot. |
| **BLE + WiFi → Turn off** | (Shown while BLE is active) Turns **both** companion radios off -- BLE and WiFi -- after a confirmation (#324). The LoRa mesh radio keeps working; the device is then only usable on its own screen (and USB). Turn one on again with **Use BLE** or by tapping the **BLE** / **WiFi** badge in the status bar. |

There is no “switch to WiFi” button on this page: tap the **WiFi** badge in the status bar (T-Display P4: **Mgmt → WiFi → Use WiFi**, reboots). The WebUI BLE page shows only the **BLE PIN** and the connection state.

---

#### Page 3 — UI

| Setting | Options | Description |
|---------|---------|-------------|
| Brightness | 0–100 % slider | Display backlight only; drag horizontally on the slider track (vertical scrolling on the page does not change the value, and a drag that starts on the slider never switches the page). Keyboard backlight is on **Light** (T-Deck). |
| Disp. Timeout | Tap **Set** | Screen soft-off delay after inactivity (what the screen shows then: **Mgmt → Lock → Screen Saver**); cycles **Disabled → 15s → 30s → 1m → 2m → 5m → Disabled** (the WebUI offers the same choices; a stored value that is not one of them, e.g. from an older WebUI or a backup, shows in seconds, e.g. **90s**, on both, and the next tap continues with the next larger choice). Any touch wakes the display. With Screen Saver **Disabled** the display panel itself sleeps too (less power); the wake repaints the whole screen. |
| Battery % | **Disabled** (default) / **Enabled** | Shows the battery in the status bar in **percent** instead of volts. Saved; the same setting as tapping the battery in the status bar. Also in the WebUI (**Mgmt → UI**). |
| Quick Help | **Enabled** (default) / **Disabled** | Shows the **?** in the status bar that opens the help for the screen you are on. In the WebUI it switches the **?** in the top bar. The **?** in each Mgmt page header always stays. The same switch sits at the top of every help screen (device and WebUI), so you can turn it off right where you see it. |
| Vibration | Enabled / Disabled | **LilyGo T-Display P4 only** (haptic motor board), device and WebUI. Toggling on plays a confirmation buzz. |
| UI Zoom | ^ / v buttons | **100%, 133%, 167%, 200%**. 100% and 200% are exact pixel copies (200% doubles every pixel, so letters stay perfectly sharp). The two in-between steps use area-weighted scaling: every stroke of every letter gets the same width with softly shaded edges, instead of some strokes being 1 px and others 2 px wide. A value saved by older firmware (e.g. 121%) is rounded to the nearest step. If the device cannot allocate the screen buffer for the new size (low memory), it shows **UI zoom failed** and keeps the previous zoom. Narrow screens (e.g. 200 % on a 320 px wide panel): a long row label is shortened (**RX D...**) so the value stays whole; on rows with an **Edit**/**Set** button the value is shown in the button instead when both do not fit (a tap still opens the editor). The status bar then moves the **BLE**/**WiFi** badges closer together and shortens the device name, or hides it when not even a few letters fit. `-` if unsupported. |
| Rotation (deg) | **0 / 180** (SenseCAP: **0 / 90 / 180 / 270**) | Every board. **0 / 180** turns the screen upside down (e.g. to mount the device the other way round); the SenseCAP Indicator's square screen also turns by 90°: each tap turns the whole screen a further 90° **clockwise** (at 90° the top of the UI is on the right-hand edge) — mount the device any way round. Touch follows the rotation, and the setting is saved and restored at boot. Only the square 480×480 panel turns by 90°; the landscape boards turn by 180° only. Also on the WebUI's UI page. |
| Color Scheme | **Dark** / **Light** | UI theme (background and text colours). |
| Battery 100% | Tap **Set** | The battery voltage (in mV, **3500–4500**) that the status bar and battery percentage treat as a full charge — a display calibration, not a charger setting. |
| USB Companion | **Enabled** / **Disabled** | Lets a computer use the device as a companion over the USB cable (for example meshcore-cli). While enabled, the USB port carries only the companion protocol: no log text, no debug CLI. Applies at once and is also on the WebUI **Mgmt → UI** page. Default **Disabled**. See [USB Companion mode](#usb-companion-mode). |
| Touch Calib. | **Start** / **Reset** | Every touch board. **Start** shows 5 crosses one after another; tap each centre 3 times. The result page shows the largest remaining error and already uses the new values, so you can try them: **Save** keeps them, **Retry** starts over, **Cancel** keeps the old ones. **Reset** (only with a saved calibration) returns to the factory values. Also on the WebUI **Mgmt → UI** page (**Start on device**, **Reset**). |
| WebUI Zoom | WebUI only: slider **100–200 %** (5 % steps) | Makes the web page bigger (text, buttons, menu) for easier reading and tapping. Move the slider to try a size (applied when you let go), press **Save** to keep it; it is saved on the device, so every browser uses it. Leaving the page without Save goes back to the saved size. The Map tab keeps its own zoom. |

---

#### Page 4 — Light

| Setting | Description |
|---------|-------------|
| Keyboard Light | **T-Deck only.** Steady keyboard backlight (0–100 % slider); default 50 %. Independent of display brightness. |
| Keyboard Blink | Enable/disable keyboard blink on new messages (T-Deck) |
| KB Blink Dur | T-Deck: keyboard blink duration, 60–500 ms (tap cycles) |
| KB Timeout | T-Deck: turn keyboard backlight off after inactivity (**Set** to choose duration) |
| KB Language | **EN**, **BG phonetic** or **QWERTZ** (German / Austrian / Swiss layout: the keys printed Y and Z are swapped) for the T-Deck hardware keyboard **and** the on-screen keyboard of every touch device (shown on all boards, also in the WebUI). **Alt+W** (T-Deck) or the **language key next to Space** (on-screen keyboard; a swipe along the Space bar works as an extra shortcut) in any text field cycles through the three. See [Bulgarian phonetic keyboard](#bulgarian-phonetic-keyboard-t-deck). |
| Display Blink | Momentarily raise display brightness when a new message arrives |
| Blink Bright | Peak brightness during display blink (0–100 % slider) |
| Disp Blink Dur | Display blink duration, 60 ms – 30 s; 1 s and longer keep the screen lit that long on a new message (WebUI: 40–30000 ms) |

---

#### Page 5 — Lock

All lock options are under the **LOCK** section on this page (not on **Mgmt → UI**).

| Setting | Options | Description |
|---------|---------|-------------|
| **Autolock** | Enabled / Disabled | After inactivity (**Autolock Timer**), the UI enters the lock overlay (mesh receive/store continues). It also locks at once every time the screen goes dark (**Disp. Timeout**, power button or knob, keyboard off), so every wake asks for the lock (PIN / Pattern if set). Toggling on resets the idle timer briefly so it does not lock immediately. |
| **Security Lock** | **Disabled** / **PIN** / **Pattern** | **Disabled:** unlock by holding 2 s (as before). **PIN:** 4–8 digits on a phone-style keypad. **Pattern:** connect at least 4 of the 3×3 dots in the right order; the lines are drawn while you swipe. Tap the button: if a code is set it asks for it first, then you choose, then you enter the new code twice. See [Security lock](#security-lock-pin-or-pattern). WebUI: **Set PIN** / **Set pattern** / **Disable** (also removes a forgotten code). |
| **Lock Now** | **Lock** | Locks the device at once (useful with a security lock). WebUI: **Lock device**. |
| **Screen Saver** | **Disabled** / **Clock** / **Lock screen** | What the screen timeout (**Mgmt → UI → Disp. Timeout**) shows. **Disabled:** dark, the panel sleeps. **Clock:** the backlight dims to about a fifth and a large clock with the date (and **New messages** when something is unread) stays visible. **Lock screen:** your lock look (Lock Background, Text Color, Channel/Sensors view) stays visible, dimmed. Applies while locked too; any touch, key or button wakes the screen. Turning the display off by button is always dark. Also in the WebUI (**Mgmt → Lock**). |
| **Lock Background** | **None** / **Picture** / **Channel** / **Sensors** | **None:** solid black lock screen. **Picture:** draw a PNG from **Picture PNG** behind the clock (1:1 from the top-left corner, not scaled). **Channel:** the latest messages of the **Lock Channel** under the clock. **Sensors:** the live sensor readings. |
| **Lock Channel** | **Next** | (Background **Channel**) Which channel the lock screen shows; **Next** steps through your channels. |
| **Lock Preview** | **Preview** | Shows the lock screen as it will look for 8 seconds. |
| **Picture PNG** | Path (default `/MCTerm/lockscreen.png`) | Tap **Set** to edit the path (must be absolute, `.png` suffix). Limits (also in the Lock page help): **PNG only, max 512 KiB**, at most 480×480 on the T-Deck, CrowPanel 3.5 and SenseCAP, 800×480 on the CrowPanel 5.0, 1024×600 on the CrowPanel 7, 1232×568 on the T-Display P4; a larger picture is refused. The picture is drawn 1:1 from the top-left corner, not scaled — make it exactly the screen size (T-Deck 320×240, SenseCAP 480×480); a smaller one leaves black at the right/bottom, a larger one is cut off. Every standard PNG type works: grayscale, grayscale+alpha, RGB, RGBA, palette, 1–16 bit, interlaced. File must exist on SD or internal storage. A file copied there by hand shows only when **Lock Background** is **Picture** (the WebUI upload sets that for you). WebUI: **Upload Picture** on **Mgmt → Lock** (stored as `/MCTerm/lockscreen.png`, sets the background to Picture). |
| **Lock Text Color** | White, Blue, Green, Yellow, Orange, Red | Colour for the clock, **Locked** label, and unlock hints on the overlay. |
| **Autolock Timer** | **5**–**3600** seconds | Tap **Set** and enter seconds (shown as `…s` on the row). Default **30** s if unset. |

**Lock overlay behaviour** (see also [§4.10](#410-lock-screen--autolock)): shows local time (or `--:--:--` if unset), **Locked**, optional **Tracking** badge when **Mgmt → GPS → F-Advert Tracking** is on, and unlock instructions. With **Lock Background → Picture**, the PNG is drawn full-screen; on touch/key activity the clock and hints appear over it.

---

#### Page 6 — Map

| Setting | Description |
|---------|-------------|
| Navigation Btn | Show or hide on-screen D-pad and **ME** buttons on the Map tab |
| Zoom Btn | Show or hide +/− zoom buttons on the Map tab |
| Alt Info Bar | Show or hide the altitude bar at the top left of the map; the `T` key on the map toggles the same setting (WebUI: **Alt Info Bar**) |
| Def. Follow Me | Whether the map follows your position when the Map tab opens; dragging stops following |
| Default Zoom | The zoom level (1–18) the Map tab opens with; tap the value to type a number. The +/− buttons change and save the same value; the map keeps its centre (WebUI: **Default Zoom**). |
| Device Names | **Enabled** (default): the map badges show the contact name, cut to 7 characters on the device and to 14 in the WebUI; a contact without a name keeps its node ID. **Disabled**: the badges show the node ID (hash). A tap on a badge shows the full name in both modes. The device map and the WebUI map share this setting; the WebUI map also has a **Names / IDs** switch ([§5.3.1](#531-webui-map-tab)). |
| ID Bytes | With **Device Names** Disabled: how many bytes of the node ID the map badges show: **Auto** (= your own Path Hash Mode) or fixed **1**, **2**, **3**. Fixed width keeps badges comparable; repeaters write their ID into a path at the size the sender chose. |
| Badge Size | **Normal** or **Compact** (#183). Compact draws the map badges with a tiny 3×5-pixel hex font and 1-pixel padding, so a 1-byte badge is 11×9 pixels instead of about 18×11 and dense areas stay readable. The coloured border (hop count) and the fill (node type) stay. A name badge (**Device Names** Enabled) keeps the normal font and only gets the 1-pixel padding. The same setting changes the WebUI map badges. |
| Tiles Folder | Folder of the saved tiles (default `/tiles`) on the Primary Disk; tap **Open** for the folder browser (**Use** / **Cancel**) |
| Local Tiles | Read tiles from **Tiles Folder**; also required to **save** network downloads into that cache |
| Network Tiles | Download missing tiles over WiFi when connected, from whichever source **Tile Source** selects |
| Tile Source | Tap to cycle through five providers: **OSM** (OpenStreetMap, default), **OSM DE**, **Topo** (OpenTopoMap), **HOT** (Humanitarian), **CyclOSM**; the row shows the active host |
| Custom | Enter your own HTTPS PNG template (e.g. `https://host/{z}/{x}/{y}.png`) instead of a preset (WebUI: **Tile Host** + **Custom Tile URL**) — both the device and the WebUI map load from this same source |
| *WebUI only* | **Web map tiles** (use the device cache or the browser's own tile loading) |
| *WebUI only* | An orange hint at the top of the page when the device map has no tiles, with the same cause as the device map banner ([Show a map](#show-a-map-map-tiles)) |

**Quick setup:** WiFi in Station mode with internet, **Network Tiles** and **Local Tiles** Enabled, then move the map over your area: [Show a map (map tiles)](#show-a-map-map-tiles).

**Map badge colours (Hop colours):** the fill shows the node type (orange = repeater, blue = room server, green = sensor, black = companion/user). The 1-pixel border shows how many hops the node's last advert travelled: green = direct, sky blue = 1, periwinkle = 2, violet = 3, pink = 4, orange = 5, red = 6 or more, grey = unknown. The WebUI map uses the same colours; the Map help (**?**) lists them too.

**Altitude bar:** On the Map tab, press **`T`** (T-Deck keyboard) to toggle the altitude bar. **Mgmt → Map → Alt Info Bar** (device and WebUI) switches it too.

**Route overlay:** Same behaviour as on the Map tab — see [§4.6 Route overlay](#route-overlay-message-path). In the WebUI, open a message detail and use **Show Path On Map**; clear with **Clear Path** or **Alt+C** — see [§5.3.1](#531-webui-map-tab).

---

#### Page 7 — Sound

On boards without a buzzer, I2S audio or (T-Display P4) vibration motor, all rows show `-` instead of toggles.

| Setting | Options | Description |
|---------|---------|-------------|
| All Sounds | Enabled / Disabled | Master mute for notification audio (shares the same setting the mesh core uses to silence the buzzer) |
| When Connected | Enabled / Disabled | Event sounds also play while a phone or computer (BLE, WiFi, USB) is connected. **Disabled** (default): silent while connected |
| Quiet Start / Quiet End | Tap **Set**, enter **HHMM** | Silence sounds during a daily window, e.g. `2230` for 22:30. Enter **`9999`** on either row to disable that boundary (no quiet hours). The range can span midnight. |
| Volume | Low / Med / High | Tap **Set** to cycle level |
| Boot Sound | Enabled / Disabled (+ **Play** preview) | Startup chime |
| New DM | Enabled / Disabled (+ **Play**) | Direct message received |
| New Channel | Enabled / Disabled (+ **Play**) | Channel message received |
| Ack | Enabled / Disabled (+ **Play**) | Outgoing DM acknowledged |

The **Play** button next to each toggle previews that sound immediately (even while **All Sounds** is off, it just reports "Sounds: Disabled" instead of playing). The WebUI has the same **Play** buttons (the sound plays on the device; on boards with a speaker) and enters quiet hours as two time-of-day pickers instead of HHMM digits.

---

#### Page 8 — GPS

> **In plain words:** Switch the GPS on or off, see whether it has found satellites, and decide whether your position is shared in adverts. A GPS needs a view of the sky and can take a few minutes to find satellites; it also uses noticeable battery.

This page (device and WebUI) is shown on every board built with GPS support, even when no receiver has been recognised yet. In that case it shows **GPS not recognized** with the reason (Disabled, UART failed, No data, No NMEA), the UART settings (RX/TX pins, AutoBaud, Baud, Defaults, Restart GPS) and manual location, so a wrong setup can be fixed from here; fix capture, tracking and the receiver/fix diagnostics appear once a receiver is recognised.

**GPS hardware**

| Setting | Description |
|---------|-------------|
| GPS function | Enable or disable the GPS module. Disabled = the receiver is powered down, also when the device starts with GPS disabled: Heltec V4 supply switched off, T-Display P4 L76K put in standby, T-Deck (and a u-blox module on a CrowPanel header) in u-blox backup mode; other modules on a header without an enable line keep their supply. Enabled again, it starts without a restart. |
| GPS Interval | Seconds between GPS position updates (0–86400); 0 = no automatic updates (the default). Tap the value to type a number |
| RX Pin / TX Pin | UART pins; tap **Edit** to change |
| AutoBaud | Automatic baud detection; when enabled, **Baud** shows **Auto** |
| Baud / Negotiated Baud | Manual baud rate when AutoBaud is off; with AutoBaud on, the speed the receiver was found at |
| Defaults | **Reset** factory GPS pin and baud defaults |
| Restart GPS | **Go** — restart the GPS driver without rebooting the device |
| *WebUI only* | **Repair receiver** (MIA-M10Q), UART / GNSS model / UBX counters |

On the T-Deck, T-Display P4 and Wio Tracker L2 the **MCU RX/TX Pin** rows are fixed (built-in receiver).

**External GPS modules (e.g. GT-U7, NEO-6M/7M clones):** a module that only sends standard NMEA (no u-blox configuration answers) is used as a generic NMEA receiver. Connect it to the GPS pins, set the baud rate (or AutoBaud) and switch GPS on; the module is not configured like the built-in receiver, it just has to send NMEA (GGA/RMC).

**Manual location**

| Setting | Description |
|---------|-------------|
| Manual Lat / Lon / Alt | Tap **Edit** to set decimal degrees / metres |
| Capture GPS Fix | Tap **Save** to copy the current live fix into manual lat/lon/alt |
| Clear Location | **Clear** — reset manual location to `0,0,0` |
| Use Map Center | Tap **Save** to copy the map viewport centre into manual lat/lon |
| Advert Location | **Disabled**, **GPS**, or **Manual** — whether coordinates are included in adverts (same control as **Mgmt → Advert**) |

**Tracking** (movement-based flood adverts):

| Setting | Description |
|---------|-------------|
| **F-Advert Tracking** | **Enabled** / **Disabled** — when enabled, the node sends an extra **flood advert** after you move farther than the distance threshold (requires a valid GPS fix). The advert carries your position only with **Advert Location = GPS**; otherwise an orange **No loc!** warns you. WebUI: **Tracking** / **Track Dist m** (GPS and Advert pages) |
| **Send tracking advert every** | Movement threshold in metres (`1`–`999`, default **15 m**). Tap **Edit** to change |

<details>
<summary>🔧 GPS receiver diagnostics (module hints, status table)</summary>

**Module hints** (from NMEA/UBX when available): **Module**, **Chip**, **Diag**, **Talker**.

**Status / diagnostics** (read-only, refreshes while the page is open):

*Reading In view / Best / Systems:* many satellites in view but only a few (or none) heard, with `GPS 0`, points to a poor sky view or interference at the antenna (indoors, metal window); no satellites at all or `n/a` points to the receiver. A satellite counts as heard only when the receiver also reports where it is in the sky (its elevation). Signals without it show as **not placed**. That is normal after power-on until the first fix (the receiver first has to find out where it is). If it stays that way for many minutes, the signals at this place are too weak for a fix: test again outdoors or at a window. The values come from a short sample every 5 minutes (every 20 seconds while this page is open); the receiver's normal output is unchanged between samples.


| Field | Meaning |
|-------|---------|
| Status | **Disabled**, **No fix**, **Fix (N)** with satellite count, or driver status text |
| GPS not recognized | Shown with the reason when no receiver answers on the pins/baud (wrong pins, module off) |
| Module / Chip / Talker | Detected receiver type, chip/firmware and NMEA talker (e.g. GP, GN) |
| Diag | Detection details when the chip could not be identified |
| Sats used | Satellites used for the fix (from the position data) |
| FixQ | GGA fix quality; **est** when UBX reports fix without GGA quality |
| HDOP | Horizontal dilution of precision |
| hAcc | UBX horizontal accuracy (metres) |
| C/N0 | Average/best signal strength (dB-Hz) of the satellites heard in the last sample |
| In view | Satellites the receiver lists as in view, and how many of them it actually hears (**heard**: signal above 0 and a reported position in the sky). `sampling` while the first sample runs, `n/a` if the receiver sends no satellite data, `-` when GPS is off |
| Best | Strongest satellite and its system (GPS, GLO, BDS, GAL, QZS) in dB-Hz; **none heard** if no satellite is received; **none, N not placed** if N signals are listed but none with a position in the sky |
| Systems | Satellites heard per system, e.g. `GPS 0 GLO 2 BDS 2` |
| Bytes | UART bytes received (count, then KB) |
| Msgs | UBX or NMEA message count |
| PVT | Age of last UBX NAV-PVT frame |
| UBX | Compact fix summary (`t` type, `ok`, `u` used sats, `v` in view) |
| Last byte / Link | Age since last UART byte (wrong wiring vs no satellites) |
| Age | Device clock compared with the receiver's time (how far the clock is ahead); **no fix** while the receiver has no usable time |
| Coords | Current node lat/lon when known |

</details>

When tracking is active, an orange **tracking** icon appears beside the WiFi/BLE badges in the status bar. Tracking is independent of **Advert Location** and **Auto Advert Flood** schedules; it only fires on movement. If GPS is off or has no fix, tracking pauses until a fix returns.

The live GPS position is not stored: after a reboot the map starts from your manual location (or its default view) until a new fix arrives.

To set a manual location directly on the device:

1. Open **Mgmt → GPS**.
2. In **Manual Location**, tap **Edit** for **Manual Lat**, enter latitude, then confirm.
3. Tap **Edit** for **Manual Lon**, enter longitude, then confirm.
4. Tap **Edit** for **Manual Alt**, enter altitude (meters), then confirm.
5. Set **Advert Location** to **Manual** so advertisements use your manual coordinates.

Advert Location modes on-device are:

- **Disabled**: do not include coordinates in adverts.
- **GPS**: advertise coordinates from the active GPS fix.
- **Manual**: advertise the saved Manual Lat/Lon/Alt values.

---

#### Page 9 — Radio

> **In plain words:** These are the "channel settings" of your radio. They must be **identical** on every device that should talk to each other. Change them only if you know what your local group uses. See [Section 6.6](#66-radio-configuration) for what each value does.

Each row has an **Edit** button; changes apply when you confirm in the editor (no separate **RADIO** commit button on device). The last three rows (**Airtime Fact**, **Duty Live**, **TX Budget**) are read-only.

| Parameter | Unit | Accepted range | Typical Values |
|-----------|------|-----------------|----------------|
| Freq | MHz | 400–2500 | 869.x (EU), 915.x (US), 433.x (Asia), etc. |
| BW | kHz | 7.8–500 | 62.5 / 125 / 250 / 500 |
| SF | — | 5–12 | 7 (fastest, shortest range) to 12 (slowest, longest range) |
| CR | — | 5–8 | 5 = lowest overhead, 8 = most redundancy |
| Power | dBm | −9 up to the board's maximum (commonly 22, up to 30 on some boards) | Legal limit varies by region and antenna; check local regulations |
| Duty Cycle | % | 10–100 | Allowed share of airtime: type **10** for 10 % (stored as airtime factor 9.0, i.e. 100 / % − 1). WebUI: **Duty Cycle %** |
| Airtime Fact | — | — | Read-only: the airtime factor derived from the duty cycle (silent time = TX time × factor) |
| RX Delay | factor 0–10 | Delay before a received flood packet is processed; longer for weaker signals so the best-heard node forwards first, 0 = off |
| RX Boost | Enabled / Disabled | Boosted receiver gain: hears weaker signals, uses more current. Shown only on radios that have it (SX126x, LR11x0), on the device and in the WebUI |
| FEM RX Gain | Enabled / Disabled | Receive amplifier (LNA) of the external LoRa front end: hears weaker signals. Shown only on boards that can switch it, today the Heltec V4.3 (KCT8103L front end), on the device and in the WebUI; the V4.2 (GC1109) has no switch. Same setting as the app command `radio.fem.rxgain`. Not yet tried on a V4.3. |
| Duty Live | % | — | Live TX duty cycle since boot (monitor for compliance) |
| TX Budget | % | — | Remaining airtime budget of the duty cycle. **HOLDING** = sending pauses until the budget has refilled |

**Advanced radio settings (MeshCore 1.18, device and WebUI → Radio → Advanced).** They take effect immediately; the defaults are right for most users.

| Row | Values | What it does |
|-----|--------|--------------|
| **CAD (LBT)** | Enabled / Disabled | Channel Activity Detection, "listen before talk": the node checks that nobody is sending before it transmits |
| **Int. Thresh** | dB 0–255, 0 = Disabled | Interference threshold: when the received level is more than this many dB above the noise floor, the channel counts as busy and the node waits before sending |
| **AGC Reset** | 0–1020 s (steps of 4), 0 = Disabled | Periodically resets the radio's automatic gain control (AGC) at this interval |
| **Flood TX Dly** | factor 0–2 | Random delay before re-sending flood packets; larger = fewer collisions, slower floods |
| **Direct TX Dly** | factor 0–2 | The same for direct (routed) packets |

A device restart may be required for some changes to take full effect. All nodes on the same mesh **must use identical radio settings** to hear each other.

> **Regulatory note:** Always operate within the legal transmit power limits and frequency allocations for your country. Unlicensed operation on LoRa frequencies is subject to duty-cycle restrictions in most regions.

---

#### Page 10 — Advert

> **In plain words:** An advert is how others learn that you exist. Short intervals = others find you faster but more radio traffic. For most people the defaults are fine; use the manual **Advert** buttons after changing your name or when you first switch on.

Advertisements are periodic broadcast packets that announce your node's presence on the mesh. Other nodes use these to discover you and add you to their contact list.

| Setting | Description |
|---------|-------------|
| Auto Advert 0-Hop | Tap to cycle: **Disabled, 1, 4, 12, 24, 72** hours |
| Auto Advert Flood | Tap to cycle: **Disabled, 1, 3, 6, 12, 24, 48, 72, 168, 255** hours (255 h ≈ 10.6 days, the largest value the field can store) |
| Advert Location | **Disabled**, **GPS**, or **Manual** — whether coordinates are included in adverts |
| Path Hash Mode | **1-Byte** / **2-Byte** / **3-Byte** — on-air path hash size; sets **Device ID** width and map badge sizes |
| **Advert 0-Hop** / **Advert Flood** | Manual actions — send a one-shot advert now |
| **Scan Rpts** | Opens **Neighbor RPTs**: sends a discover request to repeaters in **direct (0-hop)** range and collects the answers for **15 s**. Shows **Heard RPT** count, **State** (`Scanning…` / `Done`), RSSI/SNR bars, and **Add** for repeaters not yet in contacts. **Scan (15s)** runs it again, **Clear** empties the list. |

The WebUI Advert page has the intervals as number fields (0–255 h), **Advert Location**, **Path Hash Mode** and **F-Advert Tracking** / **Send tracking advert every**.

Reducing advertisement frequency (longer intervals) decreases channel usage. Advertising more frequently increases how quickly new nodes discover you.

---

#### Page 11 — Messages

| Setting | Description |
|---------|-------------|
| Custom QuickSend | Fixed phrase for one-tap send: **Custom** / **Qck** in a chat header (tap sends, hold 0.7 s previews). WebUI: **Quick Send** |
| Custom QuickR1 | Template for the **QuickR1** quick reply (WebUI: **Q1** on each message); tap **Edit** |
| Custom QuickR2 | Template for the **QuickR2** quick reply (WebUI: **Q2**); tap **Edit** |
| Clear All Msgs | **Empty** — clears channel + DM messages from RAM |
| Auto Retry | Resend a DM up to 3 times when no ACK arrives |
| Auto Reset Path | With Auto Retry, clears the stored route before the last retry (it then floods) and after the final failure |
| Direct Message Acks | **Enabled** (default) sends a second ACK copy for each DM you receive, which helps on lossy links; **Disabled** sends one. The same setting as the MeshCore app's *Multi ACKs*, device and WebUI. |
| Mark Delivered Faster | **Enabled:** the first ACK counts, even one returning over a direct route via repeaters. **Disabled:** the device ignores those, so delivery shows later (the app decides while it is connected) |
| Reply With Scope | **Enabled** (default): a reply to a channel message is sent with the region scope that message arrived with. **Disabled:** a reply uses the channel's scope like every other message. Channel messages only; see [Region scopes](#region-scopes-geo-filter) |
| Replace HashCodes | **Enabled** / **Disabled** — show contact names instead of raw `[XX]` path-hash codes in transcripts (display only; default **Enabled**) |
| Mark All Read | (v0.9.15) **Read** — marks every channel message and DM read at once (also in the WebUI message settings) |

Quick-reply templates may include placeholders expanded from the message you are replying to: `(HP)` / `[HP]` (path hashes), `(HC)` / `[HC]` (hop count), `(SNR)` / `[SNR]`, `(RSSI)` / `[RSSI]`. Example: `Heard you on (HC) at (SNR)`. See [Replace HashCodes](#replace-hashcodes) for how `[XX]` tokens in message text relate to path hashes.

---

#### Page 12 — Stats

> **In plain words:** The Stats page is your device's **health and signal dashboard**. It answers: *How noisy is the radio channel? How well do I hear others? How busy is the network? How much memory is left?* Nothing on this page changes any setting (except opening graphs and Airview), so you can explore freely.

**How to open it:** tap **Mgmt**, then open **Stats** (overview page 1, or use the header arrows). In the WebUI: **Mgmt → Stats** (adds **Core** and **Recv Errors**; no live graphs, no Messages section and no SD Store).

**Where to look for what**

| I want to know… | Look at | What it tells you |
|-----------------|---------|-------------------|
| Is the channel quiet or noisy? | **Noise Floor** | The background radio noise your receiver hears (dBm). The lower (more negative) the better. |
| How well did I hear the last packet? | **Last RSSI**, **Last SNR** | RSSI = how strong; SNR = how clearly it stood out from the noise. A packet whose RSSI is well above the noise floor is received more reliably. |
| Is a link getting better or worse over time? | Tap **>** next to **Noise Floor** (Link Margin), **Last RSSI** or **Last SNR** | A scrolling live graph of the last 64 samples (device only). The **Link Margin** graph is *RSSI minus noise floor*; its baseline is 0 dB. |
| What is actually flying around on the air right now? | **Airview** | A live picture of the channel and every packet heard — see below. |
| How much am I transmitting? | **TX Air / RX Air** and (on **Radio**) **Duty Live** | Total time spent sending / receiving since boot. |
| Is my traffic mostly flood or direct? | **Packets** | Sent/received counters split into flood and direct. |
| Is my memory filling up? | **Messages** | How many channel/DM messages are held in RAM of the maximum. |

Graph details: the RSSI graphs draw a red reference line at the noise floor; link-margin graphs draw a 0 dB baseline.

<details>
<summary>🔧 All fields on the Stats page</summary>

**Radio**

| Field | Description |
|-------|-------------|
| Noise Floor | Current receiver noise floor (dBm) |
| Last RSSI | RSSI of the most recent packet |
| Last SNR | SNR of the most recent packet |
| Airview | Opens the full-screen **Airview** (see below). Device: tap the header's Back button to exit; WebUI: tap anywhere |
| Radio RX / Radio TX | Driver-level packet counters |

**Airtime**

| Field | Description |
|-------|-------------|
| TX Air | Cumulative transmit air time (seconds) |
| RX Air | Cumulative receive air time (seconds) |

**Packets** (mesh routing)

| Field | Description |
|-------|-------------|
| Sent Flood / Sent Direct | Transmitted flood vs direct packets |
| Recv Flood / Recv Direct | Received flood vs direct packets |

**Messages** (RAM buffers)

| Field | Description |
|-------|-------------|
| Channel | Channel messages used / capacity |
| DM | Direct messages used / capacity |

**SD Store** (SD-capable builds): **Advert paths** when a card is present, else **No SD Card**.

Graph titles: **RSSI (live)**, **SNR (live)**, **Link Margin (live)** (RSSI minus noise floor).

</details>

##### Airview (Mgmt → Stats → Radio → Airview, device and WebUI)

> **In plain words:** Airview is like a **live picture of the airwaves** on your radio's channel. You see the background noise, and every time a packet is heard it shows up as a coloured mark that tells you *what kind* of packet it was (advert, channel message, direct message, …). Use it to answer: *Is the channel busy? Is something transmitting that I can't decode? Are my own sends going out? Do I hear adverts from repeaters?*
>
> Airview is **safe**: it never changes your radio settings or scans other frequencies, and sending/receiving continues normally while it is open.

**How to open and close it**

| | Device | WebUI |
|---|--------|-------|
| Open | **Mgmt → Stats → Radio → Airview** | Same path in the WebUI |
| Help | Tap the **?** button (top right). The help scrolls (drag); **Back** or **X** closes it | Click **?**; **Close** closes it |
| Exit Airview | Tap the header's **Back** button | Tap anywhere on the view |

In the WebUI, the device only measures for the browser while Airview is open.

**What you see, in 30 seconds**

1. **Header line:** the frequency, bandwidth, SF and CR you are listening on. Airview always shows *your* radio settings.
2. **Big waterfall (centre):** **time runs downwards** – the newest row is at the top, labels on the left tell how old a row is (`now`, `-5s`, `-10s` …). Left = weak signal, right = strong signal.
   - A **steady column far on the left** = the quiet background noise (normal).
   - A **short mark further right** = a packet arrived (the further right, the stronger).
   - **Colour in a cell** = how much of that moment was spent at that signal level: black = nothing, then blue → cyan → green → yellow → red = more and more.
3. **Coloured lane at the left edge + faint stripe across the row:** tells you the **type** of packet heard at that moment (colours in the table below).
4. **Packet list (right side on wide screens, otherwise below):** one line per packet, newest first.
5. **Blue bars on top (histogram):** where the signal spent its time over the last ~20 s (device) / ~30 s (browser).
6. **Cyan line:** estimated noise floor. **Orange line:** estimated receiver sensitivity (the weakest signal your current SF/BW can still decode; only drawn when it fits on the scale).
7. **Numbers under the waterfall:** Now, Floor, Peak, Busy %, packet count and rate, last packet RSSI/SNR, symbol time, bit rate, sensitivity.

**Packet colours**

| Colour | Name | Meaning |
|--------|------|---------|
| green | ADV | Adverts ("I am here") |
| yellow | CH | Channel (group) messages / data |
| magenta | DM | Direct messages |
| cyan | PATH | Returned paths |
| orange | TRC | Trace packets |
| grey | ACK | Acknowledgements (delivery confirmations) |
| violet | REQ | Requests and responses (for example remote admin/telemetry requests) |
| white | OTH | Control / multipart / raw |
| red | TX | **Your own** transmissions |

The type comes from the packet's unencrypted header only; message **content stays encrypted** and is never shown.

**Reading the picture – common situations**

| What you see | What it usually means |
|--------------|-----------------------|
| Only the quiet column on the left, no marks | Nobody is transmitting on your settings right now – or you are out of range of everyone. Send an advert and see whether *your* red **TX** mark appears. |
| Regular green **ADV** marks | Nearby nodes (often repeaters) are announcing themselves – good sign that you hear the mesh. |
| Many marks close together, high **Busy %** | The channel is busy. Consider longer advert intervals or fewer flood messages ([Section 8.6](#86-optimisation-tips)). |
| A power streak in the waterfall but **no entry in the packet list** | Something was transmitted but **not decoded**: noise or interference, a different LoRa setting (frequency/BW/SF), or a damaged packet. |
| `echo` in the packet list | One of *your own* packets was heard coming back via a repeater – proof that a repeater relayed it. |
| `TX!` in the packet list | Your own send **failed**. |
| Noise column creeping to the right | Rising noise floor – interference nearby. |

<details>
<summary>🔧 Airview in depth: measurement, packet list format, statistics</summary>

*What is measured.* The LoRa chip reports **one** power value for the channel it is tuned to, not a frequency spectrum. Airview therefore shows **signal level over time, not a frequency sweep**. It samples that value every few milliseconds and builds:

- **Waterfall:** each row is 200 ms. The horizontal axis is signal level in **2 dB steps from −130 dBm (left) to −30 dBm (right)**. A cell's colour = share of that 200 ms row spent at that level.
- **Level histogram** (blue bars; neutral colour): the same level axis summed over the whole window (about 20 s on the device, 30 s in the browser). Not related to the waterfall colours.
- **Cyan line (noise floor estimate):** the level below which 20 % of the samples fall, so packets do not distort it.
- **Orange line (sensitivity estimate):** computed from bandwidth and SF with an assumed 6 dB noise figure; shown only when it lies inside the displayed range.

*Where packet types appear.* Three places show the same colour: the **lane** at the waterfall's left edge, a faint **stripe across the whole row** (lane, stripe and the bright mark at the packet's own signal level belong together), and the **packet list**. A row with a decoded packet but no recognised type gets a white mark. The line below the stats counts packets per type over the window (types with 0 are dimmed); the small gradient under it is the waterfall colour scale.

*Packet list format* (newest first):

```
-3s  GRP_TXT  Public F 2h  -88dBm 6.2dB  54B
```

= age (same scale as the waterfall labels) · type in its colour · for channel packets the **channel name** (or `#hash` for a channel you don't have) · **F**lood or **D**irect route · hop count · RSSI · SNR · size. `TX` / `TX!` (send failed) are your own sends; `echo` is one of your own packets heard back via a repeater. The radio does not report the coding rate of a received packet, so packets cannot be told apart by CR.

*Statistics under the waterfall:*

| Value | Meaning |
|-------|---------|
| **Now** | Latest sample |
| **Floor** | Estimated noise floor |
| **Peak** | Strongest level seen in the window |
| **Busy** | Share of samples at least 8 dB above the floor |
| **Pkts / rate** | Number of decoded packets in the window and their rate |
| **Last** | RSSI/SNR of the last decoded packet |
| **Tsym / bps** | LoRa symbol time and bit rate for your SF/BW/CR |
| **Sens** | Sensitivity estimate |

*Layout:* on short, wide panels (for example the Heltec V4 TFT) the stats, packet counts and legend move into a column beside the plot.

*Hardware limit:* on the T-Watch (S7XG radio) the module cannot read live channel power: the waterfall only gets a sample when a packet was decoded.

</details>

See the [CHANGELOG](CHANGELOG.md) for when Airview features were added or changed.

---

#### Page 13 — Log

> **In plain words:** A list of the latest radio packets your device heard. Useful for checking that you receive anything at all.

A scrollable log of the most recent 48 packets (16 on boards without PSRAM, e.g. the Heltec V3), received and sent. Each row displays:
- Time of day `HH:MM` (`mm:ss` since boot while the clock is not set; WebUI: age)
- SNR and RSSI values
- Route type (Flood or Direct); your own sends are marked **[T]**, failed sends **[X]**, your own echo **ECHO**
- Payload type
- Sender identity (resolved to name if the contact is known)
- Destination hash (if present)
- Path length (number of hops)

Each entry uses the consistent identity colour for the sender, making it easy to track a specific node's packets in the log.

The log automatically scrolls to show the newest entries. Scrolling up pauses auto-follow; **Down** (or scrolling back to the bottom) follows again, **Up** jumps to the oldest entry.

**Tap any log row** to open a full-detail overlay showing the complete raw frame data including the decoded routing path; **hold a row** to copy it. WebUI: the route is shown under each row.

---

#### Page 14 — Sensors

> **In plain words:** If your device has sensors (or you plug some in), this page shows their readings with small graphs. If a reading is slightly off, you can correct it with an **offset**.

Everything about the node's own sensors on one page (Mgmt → Tele was merged into it). The same sections appear in the WebUI under **Mgmt → Sensors**.

**Live** — one row per reading, with a small graph of the last 96 samples and the current value, for example:

| Reading | Unit |
|---------|------|
| Battery voltage | V |
| Temperature | °C |
| Relative humidity | % |
| Pressure | hPa |
| CO₂ concentration | ppm |
| TVOC index | — |
| Voltage / current / power (INA2xx) | V / mA / W |
| Distance, light | cm / lux |

<details>
<summary>🔧 Supported I²C sensors and addresses</summary>

**Supported I2C sensors (all boards):** AHT10/AHT20 (0x38), BME280 / BMP280 / BME680 (0x76/0x77), BMP085/BMP180 (0x77), SHTC3 (0x70), SHT4x (0x44), LPS22HB (0x5C), INA219 (0x40), INA260 (0x41), INA3221 (0x42), INA226 (0x44), MLX90614 (0x5A) and VL53L0X (0x29) — the full MeshCore sensor set. Plug one into the board's I2C bus and it is found at boot (only addresses that answer are initialised). On the SenseCAP Indicator this is the ESP32 bus; its built-in CO₂/temperature/humidity/VOC sensors are read by the RP2040 and appear as **Indicator**.

</details>

Readings only appear if the hardware has that sensor. If two sensors report the same kind of value, the sensor name is shown in front (e.g. **BME280 Temp**). The value refreshes every 5 s while the page is open. The graphs are recorded in the background, every **Refresh (s)** seconds (default 60 s, so 96 samples ≈ 96 minutes), so they are already filled when you open the page. **Tap a Live row** for a full-screen graph with its min/max; the header **Back** button returns. Hold a row to copy its value.

**Status** — GPS state, location, altitude and, on the SenseCAP Indicator, how long ago the RP2040 last sent sensor data.

**Calibration** — every detected sensor (name and I2C address) with its readings and an **Offset** per reading (below); INA219 boards also have a **Range** row. The chip temperatures are sensors too: **ESP32** (all ESP32 boards) and **RP2040** (SenseCAP Indicator) each have a live graph and a temperature offset, and are sent as telemetry like any other sensor.

**Telemetry** — **Refresh (s)** (graph sample interval 0–3600 s, default 60, 0 = disabled) and **Base Tele**, **Loc Tele**, **Env Tele** (tap to cycle **Disabled** / **On req** / **Broadcast**): who gets this node's telemetry when they ask. Disabled = nobody, On req = only contacts you allowed (**Tperm** on the contact), Broadcast = anyone who asks. Nothing is sent unasked.

**Range (INA219)** — calibration preset for a 0.1 Ω shunt: **32V 2A**, **32V 1A** or **16V 400mA**. Power is sent in whole watts.

**Calibration offsets** — set a calibration **offset** per reading: temperature (°C), humidity (%RH), pressure (hPa), distance (cm), voltage (V), current (mA), power (W), CO₂ (ppm), VOC/IAQ index, light (lux) and altitude (m). Available on the device (tap **Offset** on a reading) and in the WebUI (Mgmt → Sensors).

- **Offset = reference value − sensor value.** Example: a trusted thermometer shows 21.0 °C and the sensor shows 22.5 °C → enter **-1.5**. Leave the sensor settled for a while before comparing; self-heating (enclosure, board) is the usual reason for warm readings.
- The corrected value is used everywhere: Live graphs, WebUI, companion app, and telemetry sent to other nodes.

<details>
<summary>🔧 Offset limits, sensor IDs and driver notes</summary>

- Limits: ±20.0 °C, ±30.0 %RH, ±200.0 hPa, ±100.0 cm, ±5.00 V, ±1000 mA, ±100 W, ±2000 ppm, ±500 (index), ±5000 lux, ±1000 m. Humidity is sent in 0.5 % steps (Cayenne LPP), so a humidity offset is applied in 0.5 % steps.
- An offset belongs to the physical sensor, stored under its ID (model + I2C address, e.g. `BME280@76`, or model + instance for non-I2C sensors, e.g. `ESP32#0`, `RP2040#0`, `Indicator#0`), so it survives reboots and stays with that sensor when others are added or removed. Enter 0 to remove it.
- A pressure offset corrects the pressure only. The altitude some sensors report is calculated by their driver from the uncorrected pressure and a fixed sea-level reference (1013.25 hPa), so it does not change.
- A reading that fails (sensor unplugged, bad checksum, out of range) is left out of that report instead of being sent as a wrong value.

</details>

- SenseCAP Indicator: the built-in sensors on the RP2040 coprocessor (SCD41, or AHT20 as fallback, for temperature/humidity; CO₂; SGP40 VOC index) appear as **Indicator**. Their values are the last ones the coprocessor reported, refreshed on request.

---

#### Page 15 — Contacts

> **In plain words:** Decide whether your device adds new people automatically when it hears them, and clean up the list. Auto-add is convenient; in a busy mesh, limit it by type and hop count so the list stays useful.

| Setting | Description |
|---------|-------------|
| Auto Add Contacts | **Enabled:** every heard advert adds its node (Overwrite oldest decides what happens when the list is full). **Disabled:** only the types checked under **Add types** are still added |
| Manual add contact | Tap **Add** to enter a public key and name without hearing an advert |
| Add types | Tap **Set** to toggle **USR**, **RPT**, **SRV**, **SNS** (used while Auto Add is Disabled) and **OW** (Overwrite oldest) |
| AutoAdd Max Hops | **Edit** — limit path length for auto-add (`No Limit`, `Direct (0 hops)`, or `N hops max`) |
| Client Repeat | **Enabled** / **Disabled** (default): this companion also repeats packets for other nodes (MeshCore 1.18) |
| ACT/MAX Contacts | Current contact count vs device maximum |
| Purge Contacts | Remove all contacts (confirmation required) |
| Purge w/o favs | Remove all non-favourite contacts |

Manual add is useful for pre-loading a known public key before nodes are in range, e.g. one shared over another channel.

The WebUI's Mgmt → Contacts page has the same **Auto Add Contacts** switch, **AutoAdd Max Hops**, the same five **Add types** check boxes (USR, RPT, SRV, SNS, Overwrite oldest; tick them, then **Save**), **Client Repeat** and both **Purge** buttons (the browser asks first); manual add is **+ Add** on the Contacts tab.

---

#### Page 16 — Channels

> **In plain words:** Add or join group chats, share a channel's secret with friends, and delete channels you no longer need.

| Control | Description |
|---------|-------------|
| Add channel | Create a new channel |
| Join channel | Join by name/PSK |
| Restore Public | Re-adds the default public channel if it is missing |
| Scopes | Edit region-scope definitions used for geo-filtered channels. In the editor, **Scan** (WebUI: **Discover Regions**) asks the repeaters in direct radio range for their regions; add one as a scope with one tap (#193). **Del** next to a scope asks first and names how many channels use it (device and WebUI) |
| Default Scope | The scope every channel set to **Def** uses (**None** when no default is set; the WebUI also has a **Clear** button) |
| Per-channel Scope | **Def** = Default scope, a region name, or **Unscp** = Unscoped (see [Region scopes](#region-scopes-geo-filter)) |
| Per-channel row | **Scope**, **Share**, **Del** — delete requires confirmation; Public channel can be re-added with **Public** |

**Share a channel** shows a popup with the channel's secret (base64, or hex for a 128-bit secret) and its stored message count — there is no QR code. On the WebUI, the same popup also copies the secret to your clipboard automatically.

---

#### Page 17 — Date/Time

> **In plain words:** Your device needs the right time for message timestamps. **Easiest setup:** enter your **time zone** (for example `CET`, `UK` or `UTC+2`), connect WiFi and leave the default **Sync Prio** order (NTP → GPS → Message). The clock then sets itself. No internet? Use GPS or set the time by hand.

| Setting | Description |
|---------|-------------|
| **Date/Time** | Current local clock; tap **Set** to enter **local** date/time (`YYYY-MM-DD HH:MM:SS`). Shows `--` if unset. Manual set always wins until the next automatic sync from a higher-priority source. |
| **Clock** | **24h** / **12h**: time format for every time shown on the device and in the WebUI (status bar, messages, lock screen, details, backup list, quiet hours on the device). 12h is written compactly: `1:05p`. Input fields keep their format (**Set** takes `YYYY-MM-DD HH:MM:SS`, quiet hours `HHMM`; the WebUI time pickers follow the browser). |
| **Date Order** | **Y-M-D** / **D.M.Y** / **M/D/Y**: format of every date shown (device and WebUI, also the backup list). Backup folder names keep their fixed `DDMMYYYY-HHMMSS` form. |
| **GPS Time** | Status: **No GPS**, **Disabled**, **No fix**, or **Fix**. Tap **Sync** for a one-shot GPS copy into the RTC; without a valid GPS time it keeps trying for 30 s (does not require GPS in a prio slot). A GPS time is valid only while the receiver sends date and time and its clock runs steadily; without a fix it is checked for 20 s first (longer after a receiver whose clock ran slow). Device only. |
| **NTP TimeZone** | Short form (`CET`, `UTC+2`, `UTC-5`, `GMT`, `BST`) or full **POSIX TZ** string. MeshCoreTerm converts short forms automatically. |
| **NTP Server** | Hostname; default `pool.ntp.org`. Tap **Set** to edit. Used when **NTP** appears in a sync priority slot. |
| **NTP Sync every** | Cycle: **1h**, **6h**, **12h**, **24h** (default), **48h**, or **Once** (WebUI: **OneTime**). Controls how often the device starts a new NTP (SNTP) sync while **NTP** is in a prio slot and WiFi is up. **OneTime** = one successful NTP apply per boot (retries about every 60 s until success, then stops until reboot). Changing interval forces the next sync when due. |
| **Sync Prio1 / Prio2 / Prio3** | Cycle each slot: **Disabled**, **NTP**, **GPS**, or **Msg** (WebUI: **Message**). **Prio1** is tried first, then **Prio2**, then **Prio3** — the first configured source that is **available right now** updates the RTC (see refresh table below). If **all three** are **Disabled**, the clock is left unchanged (no NTP/GPS/message auto-sync). Default: **NTP** → **GPS** → **Message**. **Message** uses DM/channel timestamps (not repeater/room traffic). |
| **NTP Status** | Read-only, device only: last successful **NTP** sync (e.g. `just now`, `5m ago`, `2h ago`, `3d ago`) or **N/A** / **Syncing...** / **No reply** / **Not tried** / **NTP off** / **Once (done)**. If it stays on **Syncing...**, use serial **`debug clock on`** (see [Date/Time debug](docs/DEBUG_FLAGS.md#datetime-clock-sync-debug)) and check WiFi, **NTP** in a prio slot, and `[CLK]` lines for `may_apply` / `sntp_cb`. |

<details>
<summary>🔧 Automatic sync: how often each source runs</summary>

**Automatic sync — how often each slot option runs**

Only sources that appear in **Prio1–3** (and are not blocked by a higher-priority source that is already available) can change the RTC. **Manual Date/Time → Set** and **GPS Time → Sync** are separate one-shot actions and do not depend on these slots.

| Slot option | Check / retry interval | When the RTC is actually updated |
|-------------|------------------------|----------------------------------|
| **Disabled** | Never (automatic) | No automatic updates. Current time is kept until you enable another slot or use manual **Set** / **GPS Sync**. |
| **NTP** | New SNTP sessions follow **NTP Sync every** (default **24 h**; **OneTime** = once per boot). Until the first success, retries are about every **60 s** (or **20 s** on some remote WiFi pin-config builds). WiFi reconnect can trigger a sync when the interval is due (or for **OneTime** if not yet synced this boot). | On each **successful SNTP response** (network latency applies). Only if **NTP** is the highest-priority source that is available (WiFi up). |
| **GPS** | Main loop evaluates GPS about every **60 s** (boards with GPS). Some GPS drivers may also push time after **GPS Sync** or about every **30 min** when a fix is valid. | Only if **GPS** wins priority over other available sources **and** the RTC is invalid (before 2020) **or** local time differs from GPS by more than **1 day** (and GPS is not wildly different from NTP when NTP is already valid). |
| **Message** | **On each incoming DM or channel message** (not repeater/room). No background timer. | Only if **Message** is the highest-priority source that is available for that message **and** the sender timestamp differs from local RTC by at least **60 s** (and passes sanity checks, including within **1 day** of NTP when NTP time is already valid). |

</details>

**NTP Timezone examples:**

| What you type | Meaning |
|---------------|---------|
| `UTC` or `GMT` | UTC, no DST |
| `UTC+2` | Fixed UTC+2 (no DST) |
| `UTC-5` | Fixed UTC−5 (no DST) |
| `CET` | Central Europe with DST (CET/CEST) |
| `BST` or `UK` | UK with DST (GMT/BST) |
| `EST` | US Eastern with DST |

<details>
<summary>🔧 Advanced time zones (POSIX strings)</summary>

**Advanced (POSIX — optional):**

| Region | POSIX string |
|--------|----------------|
| UK (GMT + BST) | `GMT0BST,M3.5.0/1,M10.5.0/2` |
| Central Europe (CET + CEST) | `CET-1CEST,M3.5.0,M10.5.0/3` |
| US Eastern | `EST5EDT,M3.2.0,M11.1.0` |

**Do not use IANA names** like `Europe/London` or `Europe/Vienna` — they are not supported on ESP32.

</details>

The device stores **UTC** internally. Status bar, message timestamps, and **Date/Time** display apply your TZ string as **local time**. **Date/Time → Set** expects **local** date/time, not UTC.

NTP runs when **NTP** is assigned to a sync priority slot and WiFi has an IP; the device retries SNTP periodically while WiFi stays up. Editing timezone/server triggers an immediate sync attempt. Legacy installs migrate from the old **NTP Enabled** / **Sync from Msg** toggles to the three priority slots (default **NTP** / **GPS** / **Message**).

The WebUI Date/Time page has the same rows: **Date/Time → Set** (pick date and time; it is taken as local device time), **GPS Time** with its status and **Sync**, and **NTP Status**.

Accurate time is important for message timestamps and for ensuring the routing path cache behaves correctly. GPS time sync provides an alternative to NTP in environments without internet access.

---

#### Page 18 — CLI

> **In plain words:** A text console for advanced users. Beginners can ignore this page.

A local console with a few commands for this node: `help` / `?`, `stats` (`stats-core`, `stats-radio`, `stats-packets`), `clear stats` and `scope default get / set / clear`; anything else answers **Unknown**. Repeater settings are changed in the repeater's own CLI (contact → Admin → CLI). On touch boards three buttons sit under the output — **Cmd** (open the keyboard), **Last** (edit the previous command again), **Clear** (empty output and input). On the T-Deck you type directly: **Enter** sends, **Ctrl+U** clears the line, **Alt+C** or **Ctrl+L** clears the output. The WebUI has the same page with a command field and **Send**.

The CLI is primarily an advanced diagnostic and configuration tool.

---

#### Page 19 — Backup

> **In plain words:** Make a complete snapshot of your device (identity, contacts, channels, settings) on the SD card, so you can restore it later. **Keep the card safe** — the snapshot contains your private key.

The first tile of overview page 2; without an SD card it shows **SD not available**. The WebUI has the same **Mgmt → Backup** page.

The page title **Backup** is centred in the header between the pager arrows (same layout as the Log page).

| Control | Description |
|---------|-------------|
| **New** | Create a new backup slot on SD (progress spinner with file counts) |
| **Refresh** | Rescan the backup slot list |
| **Restore** | Active once a slot is selected; asks to confirm, then reboots the device into the restored state |
| **Delete** | Active once a slot is selected (or, in Multi-sel, once at least one slot is marked); asks to confirm |
| **Repair** | Active once a slot is selected. Rebuilds that slot's metadata file (checksum, timestamp, which store — Internal or SD — it was made from) from the files already on disk, without touching their content. Use it if a slot's listing looks wrong or its checksum shows as stale, for example after files were copied onto the card by hand. |
| **Multi-sel** | Switches the slot list into multi-select mode (tap slots to mark/unmark, **Delete** removes every marked slot); tap again (**Exit Sel**) to leave it |
| Slot list | Tap a slot to select it (or mark it, in Multi-sel) |

A backup slot is a full snapshot: node identity (**including the private key**), contacts, channels, advert path cache, MC-Term settings and UI preferences, region scopes and channel-scope assignments, WiFi profiles and the lock picture — taken from the current Primary Disk (the list shows **[int]** or **[SD]**). The advert path cache (contact hop counts) comes from the Primary Disk too and a restore writes it back to the Primary Disk; older slots made on Internal (before this fix) held an outdated SD copy of it, so restoring one of those keeps the current hop counts. Messages and map tiles are not included. Because the private key is included, treat a backup slot — and the SD card holding it — the same as your node's original identity: restoring one on a different device replaces that device's identity with yours. Backup slots are **not** the same as day-to-day settings sync via **`/MCTerm/prefs.txt`** (see §8.1): a `prefs.txt` copy carries only the UI/MC-Term settings, not contacts, channels or the identity, and is far lighter to copy around than a full slot.

---

#### Page 20 — Alarm

> **In plain words:** Alarm turns your device into a **remotely triggerable siren**. You agree on a secret *trigger phrase* (for example `SOS`). When a message containing that phrase arrives – as a direct message or in a channel – your device **sounds a loud alarm** and can show a **blinking full-screen popup** saying who sent it. It is useful for waking someone up, calling attention to a base station, or an emergency call-out in a group.
>
> **It is off by default.** Nothing happens until you set **Alarm Seconds** to a number above 0 *and* switch on at least one trigger.

**How to open it:** tap **Mgmt**, then **Alarm** (overview page 2, fourth tile). In the WebUI: **Mgmt → Alarm**. On hardware with no buzzer or speaker the page shows a single **Alarm: Not supported** row. While the alarm rings, the page shows **Alarm Ringing!** with a **STOP** button.

**What the alarm does when it triggers**

1. Plays the chosen siren (**Wail, Police, Fire, Ambulance**) on the buzzer/speaker for **Alarm Seconds**.
2. Optionally shows a **full-screen blinking popup** with the sender's name and any text that followed the phrase (**Blink on Alarm → Display**).
3. Optionally **blinks the keyboard backlight** while the siren sounds (T-Deck only).
4. **Silencing it:** the **first touch anywhere** on the device (not only on this page) stops the sound and the blinking but leaves the popup on screen; a **second, separate touch** closes the popup.

##### Set up a "SOS" alarm in 6 steps (example)

| Step | Where | Setting |
|------|-------|---------|
| 1 | Alert | **Alarm Seconds** → `30` (the siren sounds for 30 s; `0` = feature off) |
| 2 | Alert | **Alarm Sound** → pick one by tapping (**Wail / Police / Fire / Ambulance**) |
| 3 | DM Trigger | **Trigger: DM** → **Enabled** |
| 4 | DM Trigger | **DM Phrase** → **Set** → type `SOS` |
| 5 | DM Trigger | **DM Match** → **Whole word** (so `SOS` fires on "help SOS!" but not on "SOSO") |
| 6 | DM Trigger | **DM Senders** → tap, pick the trusted contact(s) who may trigger it (up to 8) |

*Test it:* from the allowed contact, send you a direct message such as `SOS test`. The siren sounds, and if **Blink on Alarm** is on you see the popup. Touch the screen once to silence, again to close the popup.

> **Safety tip:** Prefer the **DM trigger with a sender filter** for anything important. Direct-message senders are verified by their public key. Channel-message senders are only a **name written in the text**, so anyone posting in that channel could imitate it. Also pick a phrase that people will not type by accident.

##### All settings explained

**Alert** (applies to both triggers)

| Setting | Description |
|---------|-------------|
| **Alarm Seconds** | **0–999** seconds the alarm sounds once triggered. **0 disables the whole feature** – both triggers below only arm once this is non-zero. |
| **Alarm Sound** | Tap to cycle: **Wail**, **Police**, **Fire**, **Ambulance**. |

**DM Trigger** – react to **direct messages**

| Setting | Description |
|---------|-------------|
| **Trigger: DM** | Enable/disable matching incoming direct messages. |
| **DM Phrase** | Tap **Set** to enter the trigger text (up to 23 characters). Matching is **case-insensitive** and surrounding spaces are ignored. |
| **DM Match** | Tap to cycle how the phrase must appear in the message (see table below). |
| **DM Senders** | **Any** sender, or tap to open a picker and mark up to 8 specific contacts by their public key (the button then shows **N sel.**). |

**Channel Trigger** – react to **group channel messages**

| Setting | Description |
|---------|-------------|
| **Trigger: Channel** | Enable/disable matching incoming channel messages. |
| **Ch Phrase** | Same as **DM Phrase**, for channel messages. |
| **Ch Match** | Same match modes as **DM Match**. |
| **Channels** | **All** channels, or tap to open a picker and mark specific channels. |
| **Ch Senders** | **Any sender**, or tap to open a picker and mark up to 8 sender names. Channel messages carry the sender's name as plain text, not a cryptographic identity, so — unlike the DM sender filter's real public-key match — this is a best-effort match anyone posting to the channel could spoof. |

**Match modes** (same for DM and channel) – example phrase `SOS`:

| Mode | Fires when the message… | Example that fires | Example that does not |
|------|-------------------------|--------------------|-----------------------|
| **Starts with** (default) | begins with the phrase | `SOS come now` | `help SOS` |
| **Contains** | has the phrase anywhere, even inside a word | `help SOS!`, `SOSO` | `S O S` |
| **Ends with** | ends with the phrase | `help SOS` | `SOS come now` |
| **Exact** | is exactly the phrase | `SOS` | `SOS now` |
| **Whole word** | has the phrase as a separate word anywhere | `help SOS!` | `SOSO` |

**Display** – popup on the screen

| Setting | Description |
|---------|-------------|
| **Blink on Alarm** | Disabled by default. When enabled, a triggered alarm also shows a full-screen, blinking popup naming who sent the trigger and any text after the phrase. |
| **Blink Interval** | Tap to cycle **200ms, 500ms, 1s** (default), **2s, 3s, 4s, 5s**. |

**Keyboard** (LilyGo T-Deck only)

| Setting | Description |
|---------|-------------|
| **Blink on Alarm** | Disabled by default. Blinks the physical keyboard backlight for as long as the alarm is actively sounding — independent of the Display blink above. |
| **Blink Interval** | Same cycle as the Display section. |

**WebUI:** Mgmt → Alarm mirrors every one of these settings, including the specific DM sender / channel / channel-sender picks (the same persisted lists). Instead of tap-to-cycle it uses selectors and the page **Save** button.

**Good to know**

- The alarm only reacts to **messages your device receives**, so the device must be switched on and in radio range (directly or through repeaters).
- If nothing happens: check **Alarm Seconds** is above 0, the trigger switch is on, the phrase and match mode fit the test message, the sender/channel filter allows it, and **Mgmt → Sound** is not muted (see [Troubleshooting](#9-troubleshooting)).
- The [CHANGELOG](CHANGELOG.md) lists alarm changes (match modes, WebUI page, keyboard/display blink fixes).

---

#### Page 21 — MQTT

> **In plain words:** your node can report what it hears to the public MeshCore analyzer maps (e.g. meshcore-analyzer.eu, LetsMesh), so the mesh in your area becomes visible there. It only sends what the radio receives anyway; your private key never leaves the device.

**Needs WiFi** (Station mode with internet) and spare memory: about 15–20 KB per encrypted (TLS) broker; a broker pauses first when memory gets tight. Not available on the T-Watch 2019 (the page says so).

| Row | Values | What it does |
|-----|--------|--------------|
| **Observer uplink** | Enabled / Disabled (default Disabled) | Master switch for all slots. WebUI: **Enabled** |
| **IATA code** | 3 letters, required | Your nearest airport code (e.g. `VIE`); the analyzers group nodes by it |
| **RX packets** | Enabled (default) / Disabled | Report every radio frame your node receives |
| **TX packets** | Disabled / Enabled / Advert (default) | Also report your own transmissions: all of them, or only your adverts. WebUI: **Publish TX packets** (Disabled / All / Own adverts) |
| **Status every** | 1, 2, 5 (default), 10, 15, 30, 60 min | Interval of the periodic status message (WebUI: number field 1–60) |
| **Owner key** / **Owner email** | optional | Sent with the status message so the analyzer can link the node to its owner |
| **Slot 1–3** | preset or **Custom** | Up to three brokers at once. Presets: **meshcore-analyzer.eu**, **LetsMesh EU / US**, **DutchMeshCore 1 / 2**, **MeshMapper**, **meshcore.ca 1 / 2**. Slots start Disabled. Below each slot its live **status** (device): connected (time, sent count), connecting, retry / paused in N s (with error code; a failed connection is retried every 15 s), no wifi, no time, low heap, bad config, or disabled |
| Custom: **URL** | `wss://host:443/mqtt`, `mqtts://…`, `ws://…`, `mqtt://…` | Your own broker |
| Custom: **Auth** | JWT / Password / None | **JWT** = token signed with the node's own key (like the analyzers; needs **Audience** = the broker host); **Password** = **User** + **Password** (any characters incl. umlauts and symbols; at most 31 bytes user, 47 bytes password: Ä, € and the like count 2-3 bytes) |
| Custom: **TLS verify** | Enabled / Disabled | **Enabled** (default): a `wss://` / `mqtts://` broker must present a certificate from a known authority. **Disabled**: any certificate is accepted (self-signed brokers); the link stays encrypted but the broker is not authenticated, so use it only on a network you trust. Preset brokers always verify |

**Quick start:** set the **IATA code**, pick a preset in **Slot 1**, switch **Observer uplink** on. Step-by-step setup, custom brokers and troubleshooting: [6.12 MQTT Observer Uplink](#612-mqtt-observer-uplink-setup-step-by-step). The node appears on the analyzer within about a minute. The same page is in the WebUI (**Mgmt → MQTT**, section *Observer uplink*).

### 4.8 Text Editor & On-Screen Keyboard

The text editor overlay appears whenever the interface requires text input — for messages, settings, passwords, channel names, and search fields. On hardware keyboard devices (T-Deck), physical key input is active in all text fields without needing to open the on-screen keyboard explicitly.

#### Layout

```
┌────────────────────────────────────┐
│ Field title            [counter]   │
│ ┌──────────────────────────────┐   │
│ │ typed text with cursor █     │   │
│ └──────────────────────────────┘   │
│ ┌──────────────────────────────┐   │
│ │ 1 2 3 4 5 6 7 8 9 0 #        │   │
│ │ q w e r t y u i o p ü        │   │
│ │  a s d f g h j k l ö ä       │   │
│ │   z x c v b n m ß  àá        │   │
│ │ Cancel Back ^ Sym [EN] OK    │   │
│ └──────────────────────────────┘   │
└────────────────────────────────────┘
```

#### Keyboard language (on-screen keyboard)

The on-screen keyboard follows **Mgmt → Light → KB Language** (also in the WebUI): **EN** (QWERTY with ä ö ü ß), **DE QWERTZ** (Z and Y swapped, ü ö ä ß) or **BG phonetic** (Cyrillic keys in the same places as the T-Deck's phonetic mapping: q=я, w=в … y=ъ, plus ш щ ч ю). The language key shows the active language (**EN** / **DE** / **BG**); tap the **language key** next to Space to switch (a swipe left or right along the Space bar does the same). BG applies in messages, quick texts, names and search; passwords, WiFi, MQTT, repeater and room logins and CLI commands stay Latin, and the line under such a field says so.

#### Keyboard Modes

| Mode | How to activate |
|------|----------------|
| lowercase | Default on open; sentence-style fields capitalise the first letter by themselves |
| UPPERCASE | Tap **^** (Shift) |
| Symbol set 1 (SYM1) → SYM2 → emoji | Tap **Sym** repeatedly (emoji only in message and name fields), then back to letters |
| Next / previous page | Swipe sideways over the keys |

On the **T-Deck** no on-screen keyboard is shown in letter mode: you type on the hardware keyboard, and a touch bar **Cancel | # | SYM1 | SYM2 | (EMO) | OK** opens the symbol and emoji pads. **Alt+S** cycles lowercase → UPPERCASE → SYM1 → SYM2 → emoji, **Alt+E** opens the emoji pad, **Ctrl+U** clears the field.

#### Input Actions

| Action | Touch | Hardware keyboard |
|--------|-------|-------------------|
| Insert character | Tap key | Type key |
| Delete character | Tap **Back** | Backspace |
| Confirm / Send | Tap **OK** | Enter |
| Cancel | Tap **Cancel** | **Alt+C** |
| Move cursor left/right | Tap in the text field, or drag sideways in it | Trackball left/right |
| Copy a word | Double-tap the word (message detail) | — |
| Copy a whole message | Hold the message 1 s | — |
| Paste from clipboard | Double-tap or hold (0.5 s) in the text field; pastes at that point | — |
| Symbol printed on a key (`# 1 @ ! ? …`) | SYM1 / SYM2 | **Sym**+key |
| Open the on-screen symbol pad | Tap **Sym** | **Alt+S** (emoji: **Alt+E**) |
| Accented letter (ä, é, ñ, ç, ł …) | Type the letter, then tap **àá** (right end of the last letter row) | Type the letter, then **Alt+A** |

#### Accented letters

Type the plain letter, then press **Alt+A** (T-Deck keyboard) or tap the **àá** key on the touch keyboard's letters page (bottom row, right). The letter before the cursor turns into its next accented form, and each further press moves on through the list. After the last form it is the plain letter again. A short popup shows the whole list with the current choice in brackets, for example `o ö ó ò [ô] õ ø`. This works in text fields for names and messages and in the contact search. Passwords, keys and CLI commands stay ASCII.

| Letter | Forms (lowercase; uppercase works the same) |
|--------|-------|
| a | ä à á â ã å æ ą |
| c | ç ć č |
| e | é è ê ë ę ě |
| i | í ì î ï |
| l | ł |
| n | ñ ń ň |
| o | ö ó ò ô õ ø |
| r | ř |
| s | ß ś š (uppercase: Ś Š) |
| u | ü ú ù û ů |
| y | ý ÿ (uppercase: Ý) |
| z | ź ż ž |

All these letters have their own glyph on the device screen. In the WebUI, type them with your computer's keyboard as usual.

#### T-Deck Alt Symbols

The T-Deck keyboard cannot type some ASCII characters. While a text field is open, **Alt**+key inserts them. Each one relates to the symbol printed on its key (e.g. **D** carries `5` → `%`, **N** carries `,` → `<`). An Alt combination never types the plain letter. Alt+B (keyboard light), Alt+C (cancel), Alt+L (lock) and Alt+S (symbol pad) are reserved. The editor itself shows only one plain line under the text field (for example `English abc   Alt+W: Bulgarian`: current language and case, and what **Alt+W** switches to); the full list is in the editor help (**?** in the status bar).

| Alt+ | O | D | F | Z | N | M | T | Y | G | V | I | K |
|------|---|---|---|---|---|---|---|---|---|---|---|---|
| Inserts | `=` | `%` | `^` | `&` | `<` | `>` | `[` | `]` | `\` | `\|` | `~` | `` ` `` |

#### Bulgarian phonetic keyboard (T-Deck)

**Alt+W** cycles the hardware keyboard through **EN**, **BG phonetic (traditional)** and **QWERTZ** (German / Austrian / Swiss: the key printed Y types z and the key printed Z types y, in every text field). For ä ö ü and other accents use **Alt+A** (see Accented letters). The phonetic layout works in text fields for names and messages and in the contact search (passwords and CLI commands always stay ASCII). The choice is saved; it is also **Mgmt → Light → KB Language** and **KB Language** in the WebUI settings. The line under the text field shows the active language and the next one, e.g. `Bulgarian абв   Alt+W: German`; the other T-Deck shortcuts (Sym + key, Alt+S, Alt+E, Alt+C, Alt symbols) are in the editor help (status bar ?) and in [Section 4.12](#412-keyboard-shortcuts-t-deck).

| Key | q | w | e | r | t | y | u | i | o | p | a | s | d | f | g | h | j | k | l | z | x | c | v | b | n | m |
|-----|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BG | я | в | е | р | т | ъ | у | и | о | п | а | с | д | ф | г | х | й | к | л | з | ь | ц | ж | б | н | м |

**ч ш щ ю** are on the keys that type `` ` [ ] \ ``: **Alt+K** = ч, **Alt+T** = ш, **Alt+Y** = щ, **Alt+G** = ю. In BG these four Alt keys replace the symbols they would type otherwise; `[ ] \` and the backtick come from the **Alt+S** symbol page. Capitals follow Shift and the start of a sentence.

**Letters without a glyph:** accented letters the device font does not have are shown without the accent instead of `?` (e.g. "żółty" → "zolty"). The message itself keeps the real characters; the WebUI and other apps show them correctly.

#### Internal Clipboard

The GUI maintains a private clipboard (up to 256 characters) for copy and paste within the device.

- **Copy a word:** double-tap any word in a message detail view. A brief notification shows the copied text.
- **Copy public key:** open **Mgmt → Global → Public Key** (Identity detail) and long-press the public-key block, or long-press the **Device ID** row to copy the short ID.
- **Copy a message:** hold a message (or the text in message detail) for 1 s.
- **Paste:** double-tap (or hold 0.5 s) in a text field; the text is inserted at that point.
- The clipboard is saved to the SD card as `/clipboard.txt` and is restored on reboot.

#### Password Fields

Fields designated as passwords — BLE PIN, WiFi password, repeater admin passwords — display characters as `•` dots. The actual value is withheld from the display but can be copied from a clipboard operation in specific flows (e.g. copying a displayed credential for transfer).

#### Character Counter

For channel and DM messages, QuickSend / QuickR1 / QuickR2 and room posts, a counter `n/max` is shown in the top-right corner of the input box (max is about 157 bytes minus the length of your node name).

---

### 4.9 Confirm Dialogs

Destructive or irreversible actions ask before they run: most show a confirmation dialog with a title, a description and **OK** / **Cancel**; buttons that restart or switch off the device (e.g. **Power off**, **Update ESP32-C6**) instead ask for a second tap within 5 s (**Tap again …**).

**Cancel** is on the left, **OK** on the right; a tap outside the box cancels. T-Deck: **Enter** or **Y** = OK, **N** = Cancel. Where a dialog opens from a tap (e.g. the status bar badges), the finger-up of that tap is ignored for 450 ms so it cannot answer the dialog by accident.

| Action | Location |
|--------|--------|
| Delete channel | Long-press channel title row in transcript header |
| Delete DM thread | Long-press the thread title in the transcript header, or **Del chat** |
| Clear a transcript | Long-press the Back arrow in a chat (2 s) |
| Remove a contact | **Remove** in the contact detail |
| Add a contact / join a channel from a link | Tap a message that is only a `meshcore://` contact or channel link |
| Clear All Msgs | Mgmt → Messages |
| Identity Use / Delete / New | Mgmt → Global → Identities |
| Primary Disk switch | Mgmt → Global |
| BLE stack restart, BLE + WiFi off | Mgmt → BLE |
| Switch transport | Tap the **WiFi** / **BLE** badge in the status bar, or Mgmt → BLE → **Use BLE** |
| Share channel (shows the secret) | Mgmt → Channels → Share |
| Purge all contacts | Mgmt → Contacts → Purge Contacts |
| Purge contacts (keep favourites) | Mgmt → Contacts → Purge w/o favs |
| Disable all flood adverts | Mgmt → Advert |
| Disable all direct adverts | Mgmt → Advert |
| Delete WiFi profile | Mgmt → WiFi → Profiles |

---

### 4.10 Lock Screen & Autolock

#### Enabling Autolock

1. Go to **Mgmt → Lock**.
2. Set **Autolock** to **Enabled**.
3. Tap **Set** on **Autolock Timer** and enter idle seconds (**5**–**3600**).
4. Optional: set **Lock Background** to **Picture** (a PNG at **Picture PNG**, or upload it in the WebUI), **Channel** (latest messages of the Lock Channel) or **Sensors** (live readings), and pick **Lock Text Color**.

**Lock Now** on the same page locks at once.

The timer resets on every touch, keypress, or navigation event. The lock does not engage during the boot splash screen. Every time the screen goes dark (Disp. Timeout, the power button or knob, keyboard off) the device locks at once, whatever the timer says: the next wake always shows the lock screen and asks for the PIN or pattern if a Security Lock is set. The timer only matters while the screen stays on. With Autolock disabled the screen-off does not lock; use **Lock Now**.

#### Behaviour While Locked

When locked, normal UI input is blocked and a full-screen overlay is drawn:

- **Lock Background → None:** black screen (display may soft-off until you touch; see below).
- **Lock Background → Picture:** your PNG fills the screen; touch or a key press turns the panel on and shows the time and hints on top.
- Shows **HH:MM:SS** (device local time), **Locked**, and — if **F-Advert Tracking** is enabled — an orange **Tracking** badge.
- Mesh receive, message storage, and radio activity continue; only the interactive UI is suspended.

Configure appearance under **Mgmt → Lock** ([Page 5](#page-5--lock)).

#### Unlocking

**On touch devices:**

1. Long-press anywhere for **2 seconds**. A progress bar and **Hold: X.Xs** countdown appear.
2. Release early and the attempt resets; hold until the bar completes.

**On keyboard devices (e.g. T-Deck):**

- Press **Alt+L** to lock; when locked, **Alt+L** unlocks (or opens the PIN / pattern pad when a security lock is set). The **2 s** long-press works too.

With a **security lock** (below) the long-press is replaced by the PIN or pattern.

#### Security lock (PIN or pattern)

**Mgmt → Lock → Security Lock** adds a code to the lock screen, as on a phone:

| Type | How you unlock |
|------|----------------|
| **Disabled** | Hold 2 s (unchanged). |
| **PIN** | Tap the lock screen; a keypad (1–9, **Del**, 0, **OK**) appears. Enter 4–8 digits and tap **OK**. Digits show as `*`. T-Deck: the digit keys, Backspace and Enter work too. |
| **Pattern** | Tap the lock screen; 3×3 dots appear. Swipe through at least 4 dots (each once) in your order; the connecting lines are drawn as you go. Release to check. |

- **Setting it up:** tap the **Security Lock** button, choose **PIN** or **Pattern**, enter the new code, then repeat it. To change or remove it you first enter the current code.
- **Every restart starts locked** while a security lock is set and **Autolock** is on; a reboot never opens the device then. With Autolock off the device never locks by itself, at a restart neither; **Lock Now** still asks for the code.
- **Wrong tries:** a too-short entry is only a hint. After **5 wrong tries** the device waits **30 s**, then 1, 2, 5, 10 and 30 minutes for each further wrong try; the wait survives a restart. A right code resets the count.
- **Forgotten code:** log in to the **WebUI** (admin PIN) → **Mgmt → Lock** → **Disable** (or set a new PIN / pattern there). A factory reset removes it as well.
- **Stored securely:** only a salted, iterated SHA-256 hash is kept in the device's internal flash. The code itself is never stored, never shown, and not included in `prefs.txt`, the SD mirror or backups (a restored backup keeps the device's current lock).
- **WebUI:** **Mgmt → Lock** shows the type and offers **Set PIN** (enter twice), **Set pattern** (click the 3×3 dots in order, twice), **Disable** and **Lock device**.

**After unlocking:**

The touch that unlocks is ignored until you lift your finger, so nothing underneath is pressed. Autolock then waits at least 3 s (1.5 s after boot) before it can lock again.

#### Soft-Off (Display Sleep)

**Mgmt → UI → Disp. Timeout** turns the backlight off after inactivity, then puts the display panel to sleep as well; a tap wakes it and repaints the screen. With **Mgmt → Lock → Screen Saver** set to **Clock** or **Lock screen** the timeout shows a dimmed clock or your lock look instead. This is independent of **autolock** — both can be active. Entering lock while soft-off forces the panel on so the lock screen remains visible when **Lock Background → Picture** is used.

---

### 4.11 Touch Gestures Reference

| Gesture | Effect |
|---------|--------|
| Single tap | Select, open, activate |
| Short tap battery indicator | Cycle status label: **Percent → Volts → Duty → Percent** |
| Tap status bar clock | Open **Mgmt → Date/Time** |
| Long-press Contacts tab (2 s) | Toggle **Discovered** nodes view (also: swipe the list sideways) |
| Short tap Contacts tab | Cycle contact sort mode (not in Discovered view) |
| Short tap Msgs tab | Cycle **Channels → DMs → Rooms** lists |
| Long-press Msgs tab (2 s) | Open join-channel secret-key editor |
| Long-press Back arrow in transcript (2 s) | Clear the transcript (asks first) |
| Long-press channel/DM title in transcript header | Delete channel or DM thread (with confirmation) |
| Hold **Custom** / **Qck** in a chat header (0.7 s) | Preview the QuickSend text (edit it in Mgmt → Messages); a tap sends it |
| Tap a selected map badge again | Open the contact |
| Long-press lock screen | Unlock (2-second hold) |
| Double-tap word in detail view | Copy word to clipboard |
| Hold a message (1 s) | Copy the whole message |
| Double-tap or hold (0.5 s) in a text field | Paste from clipboard at that point |
| Swipe up/down | Scroll any list or log |
| Swipe left/right | Switch Msgs frames, Mgmt pages, contact detail pages |
| Drag on map | Pan map |

<details>
<summary>🔧 Touch handling internals (scroll gating, dropout protection)</summary>

#### Scroll Gating

Fixed headers, title bars, and action bars do not initiate drag-scroll when a touch begins in their region. Only the scrollable content area below responds to vertical drag. This prevents unintentional scrolling when tapping buttons in headers.

#### Touch Dropout Protection

A 150 ms grace window joins brief touch-panel dropout events into the preceding gesture, so that a momentary lift during a slow drag does not break the scroll. After a dialog opened by a tap, the finger-up of that tap is ignored for 450 ms, so it cannot answer the dialog.

</details>

---

### 4.12 Keyboard Shortcuts (T-Deck)

#### Map Tab

| Key | Action |
|-----|--------|
| `W` | Pan up |
| `A` | Pan left |
| `S` | Pan down |
| `D` | Pan right |
| `I` | Zoom in |
| `O` | Zoom out |
| `R` | Re-centre on your location |
| `Enter` | Re-centre and turn on follow-me |
| `T` | Toggle altitude bar |

#### Text Editor

| Key | Action |
|-----|--------|
| Printable characters | Insert at cursor position |
| Backspace | Delete character before cursor |
| Trackball left/right | Move cursor left/right |
| Enter | Confirm and send |
| Alt+C | Cancel and close editor |
| Ctrl+U | Clear the field |
| Alt+S | Cycle lowercase → UPPERCASE → SYM1 → SYM2 → emoji |
| Alt+E | Emoji pad |
| Alt+A | Accent of the letter before the cursor |
| Alt+W | Next keyboard language (EN / BG / QWERTZ) |
| Sym + key | The symbol printed on the key |
| Alt+O / D / F / Z / N / M | `=` `%` `^` `&` `<` `>` |
| Alt+T / Y / G / V / I / K | `[` `]` `\` `\|` `~` `` ` `` |

**Anywhere:** **Alt+L** locks (or unlocks / opens the PIN pad), **Alt+B** wakes the screen and turns the keyboard light on (until the KB Timeout). In a chat, typing a letter opens the composer with it.

#### Repeater / Local CLI

| Key | Action |
|-----|--------|
| Printable characters | Add to command input |
| Enter | Send command |
| Backspace | Delete last character |
| Ctrl+U | Clear the input line |
| Alt+C / Ctrl+L | Clear the output |

---

## 5. WebUI Documentation

### 5.1 Relationship to the GUI

The WebUI is a browser-based interface that mirrors the on-device GUI in structure, appearance, and functionality. It is served directly from the device itself over WiFi — no external server or cloud service is involved. When the device is connected to a WiFi network (or acting as a WiFi access point), any device on the same network can open the WebUI in a web browser. The WebUI keeps working while the MeshCore app is connected over WiFi. If the device is very low on memory at that moment, opening the page shows "Low memory while an app is connected"; close the app or try again in a moment.

The WebUI offers the same **four main tabs** as the on-device GUI: **Contacts**, **Msgs**, **Map**, and **Mgmt**. (Channels, DMs, and room-server threads all live under **Msgs**, not separate top-level tabs.) All data visible in the WebUI comes from the device in real time via a WebSocket connection; changes made in the WebUI are immediately reflected on the device and vice versa.

---

### 5.2 Accessing the WebUI

> **In plain words — quick version:**
> 1. On the device: **Mgmt → WiFi** → set **WebUI** to *Enabled* and make sure WiFi is the active connection (tap the **WiFi** badge in the status bar).
> 2. Connect your phone/laptop to the device's WiFi (Access Point mode), or put both on the same network (Station mode).
> 3. Open `http://192.168.4.1` (Access Point mode), `http://<IP shown under Mgmt → WiFi>` or `http://<devicename>.local` in a browser.
> 4. Log in with user `admin` and the six-digit **Custom PIN** from **Mgmt → BLE**.
>
> If the page does not load, see [Troubleshooting](#9-troubleshooting).

<details>
<summary>🔧 Full requirements, login and session behaviour</summary>

The on-device **HTTP/WebSocket server** (port 80) starts only when **both** are true:

1. **WebUI** is **Enabled** (**Mgmt → WiFi → WebUI** — default **Disabled**).
2. **WiFi** is the **active transport** (not BLE or Off) and the link has a usable IP (Station associated or Access Point running, e.g. `192.168.4.1`).

Enabling **WebUI** while the device is on **BLE** turns the setting on but does **not** start the server. After you switch transport to **WiFi** and the link has an IP, the server starts automatically. **Mgmt → WiFi → WebUI Server** shows **Running** only when the listener is actually bound; **Enabled** with **Stopped** means waiting for WiFi or an IP.

Anyone who can reach the device IP on the LAN can open the login page; **you must sign in** before data or settings are available.

**Prerequisites**

1. **WiFi** transport selected and up (Station or AP) — see [§8.3](#83-wifi-profile-management).
2. **WebUI: Enabled** on the device.
3. The device's **Custom PIN** (Mgmt → BLE → **Custom PIN**). This is the WebUI password.

**When connected to an existing WiFi network (Station mode):**

1. Connect the device to your WiFi (active WiFi profile, Station mode).
2. On the device, note the IP in **Mgmt → WiFi** (e.g. `192.168.1.45`) or use the address your router assigned.
3. On a phone or PC on the **same network**, open a browser: `http://<device-ip>` (example: `http://192.168.1.45`).

**When using the device as a WiFi access point:**

1. Use a WiFi profile in **Access Point** mode; connect clients to the AP SSID (see [§8.3](#83-wifi-profile-management)).
2. Open `http://192.168.4.1` in the browser (typical AP address when the status line shows the AP is up).

**Login (required)**

The first screen is the **MeshCore WebUI** login overlay:

| Field | Value |
|-------|--------|
| **User** | `admin` (fixed; shown on the form) |
| **Password** | The device's **6-digit Custom PIN** (same PIN used for BLE pairing) |

Tap **Login**. On success, the overlay closes and the WebUI loads contacts, channels, map, and management pages. A **session token** is stored in the browser (`localStorage`); the next visit on the same browser may skip the login step until that token expires or is cleared.

Wrong credentials show **Login failed**; API and WebSocket requests without a valid token return **401 Unauthorized**.

**After login**

- The browser opens a **WebSocket** to the device for live data (messages, contacts, GPS, debug tiles).
- If the connection drops, the client retries with backoff (about 1.5 s up to ~12 s). If the session is no longer valid, you are returned to the login screen.
- Logging out or clearing site data removes the saved token; you must log in again.
- **Keyboard shortcuts** use **Alt** + a letter (e.g. **Alt+S** opens map search on the Map tab). These are browser shortcuts in the WebUI, not the T-Deck Map pan keys (`W`/`A`/`S`/`D`). Full list: [§5.3.2](#532-webui-keyboard-shortcuts).

</details>

> **Security:** The WebUI has no separate account password — knowledge of the Custom PIN (and network access to the device IP) is enough to sign in. Do not expose the WebUI to the public internet without a VPN or tunnel; see [§5.4](#54-remote-usage).

---

### 5.3 Feature Overview

The WebUI provides full access to device state and configuration:

| Tab | Features |
|-----|----------|
| **Contacts** | Search (name / pubkey / type), sort (**Last Heard**, **A-Z**, **Last Msg**, **Distance**, **Favs**), manual **+ Add** by pubkey, contact detail (GPS, telemetry, path, actions), repeater admin, room-server console |
| **Msgs** | Three frames like the device: **Msgs** (channels), **DMs**, **Rooms** — use header **◀ ▶** arrows. Channel/DM threads with auto-read on open, per-row **Del** / **RPL** (received messages only) / **Q1** / **Q2**, a **T** (translate) button right of the sender name, composer with byte counter. **+ Add** panel for new channels (name + optional base64/hex/`psk:` key) |
| **Map** | Interactive map; **Alt+S** search — [§5.3.1](#531-webui-map-tab). Layer switch, path overlay, **Clear Path** |
| **Mgmt** | The device pages plus two browser-only pages. WebUI order: Global, WiFi, BLE, UI, Light, Lock, Map, Sound, GPS, Radio, Advert, Messages, Stats, Log, Sensors, Contacts, Channels, Date/Time, CLI, **Storage** (file manager, browser only), **Debug** (diagnostics, browser only), Alarm, **MQTT**, **Backup**. Every page header has a **?** with that page's help (the same texts as on the device). Setting rows use the device's labels. Overview grid lists all pages |

**Saving settings in the WebUI:** a settings page has one **Save** button in its header (it stays at the top while you scroll, also on phones). It is greyed out until a row differs from the value the device sent; a changed row gets an orange mark, and setting it back to the old value removes the mark again. **Save** stores every changed row of the page (the number in the button, e.g. **Save (3)**, says how many); a row that the device refuses stays marked and the message names it, the others are stored. Settings that the device changes meanwhile do not overwrite a row you changed. Leaving the page (other page, overview, tab bar) with unsaved rows asks **Discard unsaved changes?** (**Discard** / **Stay**). Buttons that act at once (Reboot, Format, Upload, Add, Delete, Connect, Tile Source, the Alarm pick lists, the WiFi profile editor) are unchanged. Questions before such actions open in the WebUI's own dialog.

**WebUI vs device (Mgmt highlights):**

| Page | WebUI notes |
|------|-------------|
| **Global** | Firmware `.bin` upload, identity import/export (file + hex), **Identities** list (Use / New / Copy / Del), **Firmware** / **FW Hash** / **Image** rows, primary storage switch with progress overlay |
| **UI** | Brightness slider, **Disp. Timeout** (the device's choices Disabled / 15s / 30s / 1m / 2m / 5m; a different stored value is listed too, e.g. 90s), **Quick Help**, **Battery %**, **UI Zoom** (where the board supports it), **Rotation**, **Color Scheme**, **Battery 100%**, **USB Companion**, **Touch Calib.** (every touch board), **Vibration** (T-Display P4), **WebUI Zoom** |
| **WiFi** | Extra reconnect/diagnostic rows (sleep inhibit, last event, disconnect reason) |
| **GPS** | Simpler status block, but the same actions as the device — **Restart GPS**, **Repair receiver**, **Restore Defaults**, **Use Map Center**, **Clear Loc**. The detailed UART diagnostics (FixQ, HDOP, hAcc, C/N0, Bytes/Msgs/PVT, Last byte) are device-only. |
| **Advert** | Also shows **F-Advert Tracking** / **Send tracking advert every** here (the device keeps those on the GPS page only) |
| **Messages** | Same rows as the device |
| **Stats** | Same rows as the device; the **>** next to **Noise Floor**, **Last RSSI** and **Last SNR** opens the same full-screen live graph (Link Margin, RSSI, SNR: 4 samples a second, the last 64; red line = noise floor or 0 dB). Tap anywhere to close it |
| **Radio** | Device labels (Freq, BW, SF, CR, Power, Duty Cycle, RX Delay, CAD (LBT), Int. Thresh, AGC Reset, Flood TX Dly, Direct TX Dly) with the unit after the field; **RX Boost** only on radios that have it and **FEM RX Gain** only on the Heltec V4.3, as on the device |
| **Sound** | **Quiet Start** / **Quiet End** use two time-of-day pickers instead of the device's HHMM digit entry; **Play** plays the sound on the device |
| **Contacts (Mgmt 15)** | Auto Add Contacts, AutoAdd Max Hops, the five Add types, **Client Repeat**, **Purge Contacts** / **Purge w/o favs** (the browser asks first); manual add is **+ Add** on the Contacts tab |
| **Channels** | Same Add/Join/Scopes (incl. **Discover Regions**)/Share/Del as the device; the per-channel scope button shows **Def**, the scope name or **Unscoped** like the device, and its picker offers **Default (…)**, the scopes and, when a Default Scope is set, **Unscoped**; **Share** copies the secret to your clipboard automatically |
| **Sensors** | Same sections as the device (Live graphs, Status, Calibration, Telemetry permissions); click a Live row for a large graph; the offsets and the INA219 **Range** are saved with the page **Save** |
| **Date/Time** | Same rows as the device: **Date/Time** (pick date and time, **Set**), **GPS Time** status and **Sync**, Clock, Date Order, NTP settings, **NTP Status** |
| **Alarm** | Every device option, including the specific DM sender / channel / channel-sender picks (a pick is stored at once), with the page **Save** instead of tap-to-cycle |
| **CLI (18)** | The same local commands as the device page (help, stats, clear stats, scope default). Lines starting with **test …** or **debug …** run the device debug CLI (debug builds only) and show its full output, the same commands as on the USB serial port (**test help** lists them). There is no confirmation: commands that change settings, block the device or reboot it act at once |
| **Storage (19)** | File manager: browse folders on internal flash or SD, view/edit a text file, delete (a file or an empty folder), see capacity used (also correct for SD cards over 4 GB). A different feature from the device's **Backup** at the same index; the WebUI has its own **Backup** page (below) |
| **Backup** | Same slot list and buttons as the device (New, Refresh, Restore, Delete, Repair, Multi) on the same backup engine. While a job runs (also one started on the device) the WebUI shows a progress overlay and the device refuses other changes from the WebUI until it is done. Restore first checks the free space, asks for confirmation, then the device reboots and the page reloads. SD-card boards only ("SD not available" otherwise) |
| **MQTT** | Same rows as the device (section *Observer uplink*): IATA code, RX/TX packets, status interval, owner, three broker slots with presets or a custom broker, live slot status |
| **Debug (20)** | Live diagnostics cards (CPU/heap, UI state, mesh JSON, memory breakdown). **Copy Debug Snapshot** in Help. Browser-only page, only in builds with the WebUI debug page enabled |

The WebUI supports large contact lists through paginated delivery — contacts are loaded in batches to avoid overloading the connection. All updates from the mesh (new messages, new contacts, GPS movements, signal changes) are pushed to the browser automatically without requiring a page refresh.

**Tab-bar mail badges:** unread channel and DM counts appear as small envelope icons on the **Msgs** tab (and update on every tab while connected).

**Debug page (browser-only, only in builds with the WebUI debug page enabled, listed ahead of Alarm):** Live diagnostics pushed over WebSocket — CPU/heap/PSRAM, UI state (display, soft-off, lock, tab), timers, battery, WebSocket client counts, message-store sizes, SD queue, and mesh/radio JSON stats. Tap a card to show or hide its description. Use **Copy Debug Snapshot** (Help) when reporting issues.

---

### 5.3.1 WebUI Map Tab

The browser **Map** tab uses Leaflet. The browser loads the tiles itself over its own internet connection (**Device** layer = the tile source of **Mgmt → Map**); only with **Device cache: On** do they come through the device's cache (device source only). A tile the device has not cached yet is then downloaded by the device (Network Tiles on and WiFi connected, T-Deck and Heltec V4) and saved in its cache, so the cache fills while you browse; otherwise the browser loads it itself.

| Control | Action |
|---------|--------|
| **+** (top-right) | Open **map search** panel — filter by name, hash, or type; tap a result to centre the map and open that marker's popup. Same as **Alt+S** when the Map tab is active ([§5.3.2](#532-webui-keyboard-shortcuts)). |
| **Names / IDs** (top-right, left of **+**) | Badge text of the markers: **Names** = contact name (up to 14 characters, a longer name ends with …; hover for full name · node ID · hops), **IDs** = node ID (hash). It is the same setting as **Mgmt → Map → Device Names**, saved on the device at once, so the device map follows; a change made on the device shows on the open map. On a phone the switch is hidden while the search panel is open. |
| Layer buttons (Device / Dark / Light / Topo) | Basemap in this browser: **Device** = the tile source chosen in **Mgmt → Map** (as on the device), **Dark** / **Light** = Esri gray canvas, **Topo** = OpenTopoMap. Stored in the browser. With **Device cache: On** the map always shows the device's tiles (the cache holds only that source). **Alt+D** / **Alt+L** / **Alt+T** pick Dark / Light / Topo. The **Credit** note at the bottom right names the provider of the tiles you see. |
| **Clear Path** (bottom-left) | Visible only while a path overlay is active — removes hop lines and shows **all** contacts again (zoom/pan unchanged). Leaving the Map tab also clears it, on the device and in the WebUI. |
| Marker popup | Compact card: name; type, hop count, distance and age; node ID and coordinates; **Open Contact / Repeater Admin / Room Server**. When a path to the node is stored, the hop count (e.g. **4 hops ›**) is a link that shows that path on the map. Repeaters can be added to a manual path while **Build Path on Map** is active |

#### Message path overlay

**v0.9.15:** same drawing as the device — sender (green) → repeaters (orange) → this device (cyan); repeaters without a position are a dashed segment labelled with their IDs (e.g. `1E D5`, longer gaps `1E D5 +3`), a shared ID is part of the gap as `1E?` and each contact with that ID is a hollow circle (hover/tap for its name). **Show Path On Map** is also offered for received messages without a stored path (sender → this device).

1. In **Msgs** (channel or DM thread), open a message that has path metadata.
2. In message detail, tap **Show Path On Map**.
3. The Map tab opens with numbered hop markers, route polylines, and **only contacts on that path** visible (same filtering idea as the device GUI overlay in [§4.6](#route-overlay-message-path)).
4. To exit overlay mode and restore the full contact map, tap **Clear Path** (bottom-left) or press **Alt+C** while the Map tab is focused.

> **Note:** **Clear Path** clears the **view overlay** only. It does not change stored routing paths on contacts or messages. **Build Path on Map** (contact detail) is a separate flow for editing a contact's outbound path; cancel that with **Alt+P** or the path-picker **Cancel** button.

Live marker updates while you stay on the Map tab (WebSocket pushes) refresh positions without reloading the page; path overlay geometry is updated incrementally when overlay mode is active.

Map **Alt+** shortcuts are listed in [§5.3.2](#532-webui-keyboard-shortcuts). **Alt+H** on the Map tab opens **Map Shortcuts** (marker legend and shortcut list); the **?** opens the Map help.

---

### 5.3.2 WebUI Keyboard Shortcuts

The WebUI is used in a **desktop or mobile browser**. Shortcuts are **Alt** + letter (hold **Alt**, tap the letter). They are **not** the on-device T-Deck Map keys (`W` / `A` / `S` / `D` pan the hardware map; **Alt+S** in the browser opens **search** on the WebUI map).

> **Tip:** On macOS, **Option** is the same modifier as **Alt** for these shortcuts.

#### Map tab shortcuts

Works when the WebUI **Map** tab is selected (focus is in the page). **Alt+M** switches to Map from any other tab.

| Shortcut | Action |
|----------|--------|
| **Alt+S** | **Map search** — open the top-right search panel, focus the search field, and show matching contacts (name, pubkey, type, hash). **Enter** selects the first result; **Escape** closes search. |
| **Alt+M** | Switch to the Map tab |
| **Alt+F** | Centre map on this device (self GPS) |
| **Alt+D** | Basemap: **Dark** |
| **Alt+L** | Basemap: **Light** |
| **Alt+T** | Basemap: **Topo** |
| **Alt+C** | **Clear Path** — exit message path overlay; show all contacts again |
| **Alt+P** | Cancel **Build Path on Map** picker (if active) |
| **Alt+H** | Open **Map Shortcuts** help (marker legend + shortcut list) |

**Map search workflow (Alt+S or + button):**

1. Open the Map tab (or press **Alt+M**).
2. Press **Alt+S** (or tap **+** at the top-right of the map).
3. Type in the search field — results update as you type (up to 24 matches).
4. Click a result (or press **Enter** with the field focused) to pan/zoom to that node and open its popup.
5. Press **Escape** or tap **×** on **+** to close the search panel.

---

### 5.4 Remote Usage

The WebUI is designed for local network use. It is not intended to be exposed directly to the internet. For remote access over the internet, use a VPN or a secure tunnel.

**Practical limitations:**
- The WebUI requires the device to be on WiFi or acting as an AP. It is not available when the device is in BLE-only mode.
- The browser fetches map tiles over its own internet connection; the device's internet access and SD tiles only matter with **Device cache: On**.
- Very large contact lists (hundreds of contacts) load progressively; the initial page may show a partial list for a few seconds on first connection.

---

## 6. Features & Capabilities

### 6.1 Messaging

MeshCore supports two types of text messaging: **direct messages** (one-to-one, end-to-end encrypted) and **channel messages** (group, PSK-encrypted).

#### Direct Messages

- Maximum message length: about 157 bytes minus the length of your node name (the counter in the editor shows what is left)
- Encryption: end-to-end using the recipient's public key
- Delivery tracking: each sent message is assigned a pending state; it shows `ok` (WebUI: *Delivered*) when an acknowledgement is received, or `x` (*Not delivered*) if no acknowledgement arrives after the retries
- Route caching: the path to the recipient is cached after the first successful exchange. Subsequent messages reuse this path without flooding. If delivery fails, the route is reset and the message floods again when **Auto Retry** and **Auto Reset Path** are enabled
- Message history is kept in RAM only: it is cleared by a reboot or firmware update (contacts, channels and settings are saved)

#### Channel Messages

- Maximum message length: about 157 bytes minus the length of your node name
- Encryption: all participants share a pre-shared key (PSK); messages are decryptable by anyone with the key
- All channel messages use flood routing, so they propagate across the entire reachable mesh
- Message history per channel is kept in RAM only: it is cleared by a reboot or firmware update
- Every device holds up to **40 channels** and **350 contacts**, and keeps up to **512 messages** in memory per list (channels, DMs) on boards with PSRAM (128 without); multiple channels can be joined simultaneously

#### Quick Send and quick replies

MeshCore provides three configurable message shortcuts in **Mgmt → Messages**:

| Setting | UI label | What it does |
|---------|----------|----------------|
| **Custom QuickSend** | **Custom** / **Qck** (thread header) | Sends the phrase **immediately** to the open channel or DM — no composer |
| **Custom QuickR1** | **Q1** (WebUI); **QuickR1** (device composer) | Inserts expanded template text into the composer for a **reply** to a specific message |
| **Custom QuickR2** | **Q2** (WebUI); **QuickR2** (device composer) | Second quick-reply template (same behaviour as Q1) |

**Quick Send (Custom QuickSend):**

- Tap **Custom** / **Qck** in the channel or DM transcript header (sends immediately to the open thread).
- **Hold** the **Custom / Qck** button (about **0.7 s**) to *see* the phrase without sending it (v0.9.15). Edit it in **Mgmt → Messages → Custom QuickSend**.
- If unset, the device falls back to a default test phrase (`RangeTest - ACK?`).

Useful for canned status lines such as `OK` or `Heading back`.

**Quick replies Q1 / Q2 (Custom QuickR1 / QuickR2):**

- Configure both strings under **Mgmt → Messages** (up to 127 characters each).
- **WebUI:** in an open channel or DM thread, tap **Q1** or **Q2** on a message row. The composer is prefilled with the template after placeholder expansion; for incoming channel traffic the WebUI may add an `@[sender]` prefix.
- **Device:** in a **channel** thread, tap a message → **Reply** → tap **QuickR1** or **QuickR2** in the editor. Placeholders `(HP)`, `[HP]`, `(HC)`, `[HC]`, `(SNR)`, `[SNR]`, `(RSSI)`, `[RSSI]` are filled from that message’s route/SNR/RSSI data. Edit if needed, then confirm **OK** to send.
- If a template is empty, the device shows **QuickR1 not set** / **QuickR2 not set**; the WebUI shows a similar notice.

Quick Send and Q1/Q2 are separate: Quick Send transmits directly; Q1/Q2 only prepare (or prefill) a reply tied to a chosen message.

**Translate (WebUI only):** tap **T** right of the sender name (channel and DM rows, also next to **Message Body** in the message detail) to show the text translated into your browser language below the original, labelled with the languages and the source (e.g. `de→en · Google`); tap **T** again for the original only. Chrome/Edge on a desktop translate on the computer itself, but only on an HTTPS page — on the device WebUI (`http://`) and in other browsers the text is sent to Google Translate (MyMemory if Google does not answer) when you tap **T**, never before. Without internet the line says **Translation unavailable (offline?)**; tap **T** twice to retry.

#### Replace HashCodes

MeshCore routes packets using shortened **path hashes** — the first 1, 2, or 3 bytes of each node’s public key (see **Mgmt → Advert → Path Hash Mode** and your **Device ID** on **Mgmt → Global**). On the air and in stored message text, those hops often appear as bracketed hex:

| Pattern | Path hash size | Example |
|---------|----------------|---------|
| `[XX]` | 1 byte | `[A3]` |
| `[XXXX]` | 2 bytes | `[A3F2]` |
| `[XXXXXX]` | 3 bytes | `[A3F2C1]` |

Bots, repeaters, and users may embed these tokens in channel or DM text (for example route reports, diagnostics, or templates that expand `(HP)` / `[HP]` to a hop list).

**Replace HashCodes** (**Mgmt → Messages**, default **Enabled**) controls **display only**:

- **Enabled:** in channel/DM transcripts and message detail, each matching `[XX]` / `[XXXX]` / `[XXXXXX]` token is shown as **`[ContactName]`** when that prefix matches a node in your **Contacts** list (same lookup as the map hash badge and route overlay).
- **Disabled:** messages show the literal hex tokens as received — useful for debugging, support logs, or copying exact on-air path data.

This does **not** change what was transmitted or what is saved on SD; it only changes how the device UI and WebUI render message bodies. Unknown hashes (no matching contact) stay as `[A3]` etc. The WebUI setting is the same (**Replace HashCodes** under node/message settings); unresolved hashes are shown in monospace grey, resolved ones as a name badge plus the hash.

**When to use it:**

- Leave **Enabled** for day-to-day reading — channel traffic and quick-reply expansions are easier to follow when hop codes become repeater or user names you already know.
- Turn **Disabled** if you need the exact hash bytes (troubleshooting routes, comparing with a packet log, or matching **Path Hash Mode** on another node).

Ensure repeaters and peers you care about are in **Contacts** (auto-add or manual); replacement only works for public-key prefixes you have stored locally.

#### Unread state and marking read

- Unread badges appear on the Msgs tab, channel rows, and DM rows when messages have not been marked read on the device.
- Open a thread and scroll to the bottom to mark visible traffic read automatically, or tap **Read** in the transcript header to mark the whole thread at once.
- Tap **Newest** to jump to the latest message without scrolling manually.
- **Mgmt → Messages → Mark All Read** (device and WebUI) marks everything read at once.
- While a phone or browser companion session is **connected** over Wi‑Fi/BLE, newly arriving messages are ingested as read on the device; use **Read** after disconnect if you cleared unread state only on the companion app.

---

### 6.2 Channels & Group Communication

#### Joining Channels

Channels can be joined in these ways:

1. **By name:** **Mgmt → Channels → Add channel** (WebUI: **+ Add** on the channel list) and enter a name or `#hashtag`. A hashtag channel's key is derived from its name, so anyone using the same name on the same radio frequency can participate.
2. **By name + PSK:** **Mgmt → Channels → Join channel**, or long-press the **Msgs** tab (2 s): enter the name and the pre-shared key (base64 is usual; the WebUI also accepts hex or a `psk:` prefix). Only devices with the matching key can decrypt messages.
3. **By link:** a received message that is only a `meshcore://` channel link offers to join that channel when you tap it.

Changes are saved immediately.

Joined channels are written to the same store as contacts. With **Primary Disk → SD Card**, channel data is saved on the SD card (not only internal flash), so new channels survive reboot when the card is present. If at start the card cannot supply the channel file and an older internal copy had to be used instead, the automatic repair refills the affected channel slots from its own copy (boot log: **Channels restored**) (#362).

#### The Public Channel

A default **Public** channel exists that is pre-configured on all MeshCore nodes. It has a known public key, so any node on the same frequency can participate. If you deleted it, **Mgmt → Channels → Restore Public** adds it again. A first start without any saved channels creates it; if you delete every channel yourself, none is re-created after a restart.

#### Channel Management

- **Delete a channel:** long-press the **channel title row** in the transcript header, or use **Mgmt → Channels → Del** (asks first).
- **Clear transcript:** long-press the **Back** arrow inside a channel transcript (2 s; asks first).
- **Cycle scope:** short-tap the channel title row in a transcript, or **Mgmt → Channels → Scope** per channel.
- **Share a channel:** Mgmt → Channels → Share shows the channel's secret as text (there is no QR code) — see [Page 16 — Channels](#page-16--channels).

#### Region scopes

Optional **geo-filter tags** for flood traffic. Define named scopes under **Mgmt → Channels → Scopes**; assign per channel or set a **Default Scope**. Scope badges on channel rows and **`Scope:`** in [message detail](#message-detail-view) show which region applied. See [§4.5 Region scopes](#region-scopes-geo-filter).

---

### 6.3 Contact Management

#### Auto-Population

New nodes are discovered from their advertisement packets:
- **Auto Add Contacts Enabled** — every heard node is added (**Overwrite oldest** decides what happens when the list is full)
- **Auto Add Contacts Disabled** — only the types checked under **Add types** (USR, RPT, SRV, SNS) are still added
- **Hop limit** — only nodes reachable within **AutoAdd Max Hops** are added

#### Manual Import

If you know a node's public key but it is not in radio range, you can add it manually:
1. Go to **Mgmt → Contacts → Manual add contact** and tap **Add**.
2. Enter the full 32-byte hexadecimal public key.
3. Enter a display name and confirm.

The contact appears in the list immediately and will be available for messaging.

#### Favourites

Mark a contact by tapping **Fav** in the contact detail view. Favourite contacts:
- Are the only contacts shown with the **Favs only** sort
- Are kept when **Purge w/o favs** is used
- Show a yellow **FAV** badge in the contact list

#### Telemetry Permissions

**Tperm** in the contact detail view allows (or denies) this contact to request **your** telemetry (position, sensors), when **Mgmt → Sensors → Base / Loc / Env Tele** is set to **On req**. To see **their** telemetry, tap **Telem**; it answers only if that node allows you.

---

### 6.4 Map & GPS

#### GPS Acquisition

On first boot or after enabling the GPS module, allow up to 5 minutes for an initial satellite fix, especially indoors or in built-up areas. **Mgmt → GPS** shows whether the module is searching or has a valid fix. Once a fix is acquired, the map automatically places the "ME" marker at your location.

For best results, position the device with a clear view of the sky. Some device variants (e.g. T-Deck) have specific antenna placement requirements — consult your device's documentation for the optimal antenna orientation.

#### GPS Coordinate Sharing

When **Advert Location** is enabled (Mgmt → Advert), your GPS coordinates are included in advertisement packets. Other nodes receive these coordinates and can plot your position on their maps. Disable **Advert Location** if you do not want to share your position.

The live GPS position is not stored: after a reboot the map starts from your manual location (or its default view) until a new fix arrives.

#### Movement tracking (Tracker)

**Mgmt → GPS → Tracking** controls automatic **flood adverts** when your position changes:

1. Set **F-Advert Tracking** to **Enabled**.
2. Set **Send tracking advert every** to the distance in metres you must move before another tracking advert is sent (default **15 m**).
3. Ensure **GPS function** is on and the module has a valid fix (**Advert Location → GPS** if you want coordinates in those adverts).

Each time you move at least that far from the last tracking anchor, the device issues a flood advert (rate-limited to about one attempt every 1.5 s). Other nodes can discover your updated position without waiting for the normal auto-advert schedule. An orange tracking icon in the status bar indicates tracking is enabled.

On the WebUI, the same options appear on the GPS and Advert pages as **F-Advert Tracking** and **Send tracking advert every**.

#### Offline Mapping

For offline map tiles, use the slippy-tile format (`{z}/{x}/{y}.png`) under **Mgmt → Map → Tiles Folder**, on **internal flash** or **microSD** depending on **Mgmt → Global → Primary Disk**. You can copy tiles from a PC (MOBAC, MAPC2MAPC, etc., zoom 8–16) or let the device download them when **Network Tiles** and **Local Tiles** are enabled and WiFi is connected (see [§8.2](#82-map-tiles-setup)).

The device also keeps 32 map tiles in RAM to reduce storage reads while panning.

#### Message path on the map

On the device, tap **Map** on the **Path:** row in message detail (or the row itself) to show the hop route on the Map tab ([§4.6](#route-overlay-message-path)). In the WebUI, use **Show Path On Map** and **Clear Path** / **Alt+C** ([§5.3.1](#531-webui-map-tab)).

---

### 6.5 Telemetry & Sensors

**Mgmt → Sensors** (device and WebUI) shows the node's own readings — battery, temperature, humidity, pressure, CO₂, TVOC, INA2xx power values and more, depending on the hardware — each with a live graph of the last 96 samples, plus status rows, calibration offsets and the telemetry permissions (see the Sensors page description above). Local telemetry is independent of radio communication — it reads the hardware sensors directly.

**Remote telemetry** from other node types (sensor nodes, repeaters) is visible in the contact detail view under the Telemetry field. Tap **Telem** to request it; the node answers only if it allows you (its own telemetry setting), not because of your **Tperm**.

---

### 6.6 Radio Configuration

> **In plain words:** Think of the radio settings as the "channel" and "speed mode" of a walkie-talkie.
>
> | Want… | Do… | Cost |
> |-------|-----|------|
> | More range | Higher SF, lower bandwidth | Messages take longer to transmit and block the channel longer |
> | Faster messages | Lower SF, wider bandwidth | Shorter range |
> | More robust in noisy places | Higher CR | A little more airtime |
>
> **Golden rule:** Frequency, bandwidth, SF and CR must be **identical** on every device in your group. If you can't hear anyone, check this first.
>
> Respect your country's legal limits for frequency, transmit power and airtime.

MeshCore uses LoRa radio modulation. The key configurable parameters are:

**Frequency:** The centre frequency in MHz. All nodes on the same mesh must use the same frequency. Consult your regional radio regulations for authorised ISM-band frequencies (e.g. 868 MHz in Europe, 915 MHz in North America).

**Bandwidth (BW):** The LoRa channel width. Narrower bandwidth gives better sensitivity and longer range but lower data rates and slower messaging. Wider bandwidth allows faster communication at shorter range. Common values: 62.5 kHz (maximum range), 125 kHz (balanced), 250/500 kHz (high throughput, shorter range).

**Spreading Factor (SF):** Controls the encoding spread. Higher SF = greater range and interference resilience, lower data rate, longer airtime. Lower SF = shorter range, faster messages. SF 7–8 is typical for shorter distances; SF 11–12 for maximum range on very sparse networks.

**Coding Rate (CR):** Forward error correction overhead. CR 5 (4/5 encoding) has less overhead; CR 8 (4/8 encoding) is more robust in noisy environments. MC-Term's EU default is CR 8; use what your local mesh uses.

**TX Power:** Output power in dBm. Higher power extends range but increases current draw and may exceed regulatory limits. Always verify the legal limit for your region and frequency band before increasing power. Heltec V4: an amplifier (PA) after the radio chip raises the radiated output above the set value; lower it if your regional limit requires.

**Airtime factor / duty cycle:** **Mgmt → Radio** sets the **Duty Cycle** in percent (10 = 10 %), shows the derived **Airtime Fact**, and **Duty Live** (TX time since boot). **TX Budget** shows how much of the allowed airtime is left; when it is used up the device keeps outgoing packets queued and the round radio dot at the top left of the status bar (device and WebUI) shows a yellow **X** ("HOLDING" on the TX Budget row) until sending is allowed again. Monitor **Duty Live** against regional limits (e.g. 1 % in some EU SRD sub-bands). The lowest duty cycle you can set is **10 %** (the firmware limits the airtime factor to 9), so for stricter limits keep your own traffic low.

> All nodes communicating on the same mesh must have **identical** frequency, bandwidth, spreading factor, and coding rate settings. If any parameter differs, two nodes will not hear each other. On device, edit each row with **Edit** — there is no batch **RADIO** commit button.

---

### 6.7 Time Synchronisation

> **In plain words:** Set your time zone and let WiFi (NTP) or GPS set the clock. Manual entry is the fallback.

Accurate time is used for message timestamps and routing cache management.

- **Automatic sources:** **NTP** (over WiFi), **GPS** and **Message** (the sender time of incoming messages), in the order set by **Sync Prio1–3**; the first available source sets the clock (intervals: [Page 17 — Date/Time](#page-17--datetime)).
- **By hand (device):** **Date/Time → Set** enters the local time; **GPS Time → Sync** copies the GPS time once.

The NTP server hostname and timezone string are configurable. Use short forms like `CET` or `UTC+2`, or a full POSIX string (see [Page 17 — Date/Time](#page-17--datetime)). The firmware validates NTP timestamps and rejects implausible values.

**Quick check:** after saving the timezone, the status-bar clock should match local UK/EU/US time **before** NTP sync (TZ alone shifts display). With **NTP** in a prio slot and WiFi connected, **NTP Status** should show e.g. `just now` after a successful sync.

---

### 6.8 Connectivity Transports

> **In plain words:** To use your phone or computer with the device you can connect by **Bluetooth** (phone app) or **WiFi** (browser/WebUI). A computer can also use the **USB cable** once **USB Companion** is switched on (**Mgmt → UI**). Most devices use one of Bluetooth/WiFi at a time; switch on the Mgmt → WiFi or Mgmt → BLE page. USB Companion works next to either of them.

The companion firmware can connect to external client applications (mobile apps, WebUI, Python/JavaScript tools) via these transports:

| Transport | Description |
|-----------|-------------|
| **BLE** | Bluetooth Low Energy. Suitable for short-range connections to a paired phone or tablet. Uses a fixed 6-digit PIN for pairing. |
| **WiFi** | Connects to an existing WiFi access point (STA mode) or creates its own network (AP mode). Enables the WebUI and remote access. |
| **USB** | The USB cable, when **USB Companion** is on (**Mgmt → UI**, device and WebUI). Disabled by default. See [USB Companion mode](#usb-companion-mode) below. |

Headless (WebUI-only) boards are used through the WebUI ([Headless boards](#headless-webui-only-boards)). Those without a screen that have a user button start in Bluetooth, like other MeshCore devices (pairing PIN `123456` until you change it); a triple click on the button switches between Bluetooth and WiFi with the WebUI. The Heltec V4 with OLED starts in Bluetooth. The Heltec V3, ThinkNode M9 and XIAO ESP32S3 (without the Wio board) have no Bluetooth and start in WiFi.

Only one primary transport (BLE or WiFi) is active at a time. Switch by tapping the **WiFi** or **BLE** badge in the status bar (asks first), or with **Use BLE** on **Mgmt → BLE**. The switch happens at once, without a reboot, on every board (the T-Display P4 and CrowPanel 7 restart their WiFi/BLE co-processor in the background). **BLE + WiFi → Turn off** (Mgmt → BLE) turns both off.

#### USB Companion mode

With **USB Companion** on, a client on a computer talks to the device over the USB cable with the standard MeshCore companion serial protocol, the same one the upstream USB companion firmware uses. For example, meshcore-cli connects with its serial-port option:

```
meshcore-cli -s /dev/ttyACM0        # macOS: /dev/cu.usbmodem…, Windows: COMx
```

- **Switch:** **Mgmt → UI → USB Companion** on the device (**Enabled** / **Disabled**) or the **USB Companion** row on the WebUI **Mgmt → UI** page. The change applies at once, without a reboot, and is saved like every other UI setting (internal storage or SD card, and in backups).
- **Only the companion protocol on USB:** while it is on, the device writes no log text and the debug CLI does not listen on the USB port, because any extra text would break the app's data stream. This also covers the boot: the firmware turns the log off before anything else. Only the chip's own boot lines (printed by the ESP32 ROM before the firmware starts) can still appear, and clients skip them.
- **Debug log and CLI:** switch USB Companion off. The log and the CLI are back at once.
- **Together with BLE or WiFi:** USB Companion runs next to the active BLE or WiFi transport. The device sends its replies and notifications to every connected client.
- **WebUI:** the WebUI stays reachable while an app is connected, also over the USB cable, so you can still use it, for example to switch the mode off again.
- **Connected state:** the device treats the USB app as connected from its first command until the cable is unplugged. On the SenseCAP Indicator, whose USB port goes through a USB-serial chip, an unplug cannot be detected, so it stays connected until the next reboot.
- **Flashing:** firmware updates over USB (web flasher, esptool) work whether the mode is on or off.

#### Settings from the MeshCore phone app (app CLI)

The original MeshCore app has a command line (MeshCore 1.18 companion CLI) that also works on MC-Term. The commands change the same settings as the device and the WebUI, so all three always show the same value:

| App command | On MC-Term |
|---|---|
| `get/set name`, `board`, `ver`, `reboot`, `poweroff` | As in MeshCore; reboot and power off save everything first. |
| `set pin <6 digits>` | The Bluetooth PIN (**Mgmt → BLE**); like there, it takes effect after a reboot. Anything but 6 digits is refused. |
| `get/set tz.offset <-12..14>` | Sets **NTP TimeZone** (**Mgmt → Date/Time**, WebUI) to `UTC+N`. `get` shows the offset in force now, summer time included (for example `1` for `CET` in winter). |
| `set wifi.ssid <name>` and `set wifi.pwd <password>` (either order) | Saves a WiFi profile named after the network (or updates the saved profile with that network) and makes it the one `set wifi.enabled 1` connects to. The running connection stays as it is until then. A password without a network name goes to the network of the active profile. |
| `set wifi.enabled 1` / `0` | Selects the profile from `set wifi.ssid` / `set wifi.pwd` and switches to **WiFi** (already in WiFi: reconnects with that profile), or switches back to **Bluetooth**, about a second after the reply (the link the app used closes). Without a new network it uses the active profile. |
| `set wifi.clear` | Deletes the active WiFi profile (no question asked, as in MeshCore) and switches to **Bluetooth**. |
| `get wifi.ssid / wifi.pwd / wifi.enabled / wifi.status / wifi.ip` | The active profile's network and password (in plain text, as in MeshCore), whether WiFi is the transport, its connection and IP address. |
| Radio commands (`get/set radio`, `tx`, `af`, `dutycycle`, `rxdelay`, `txdelay`, `direct.txdelay`, `cad`, `int.thresh`, `agc.reset.interval`, `multi.acks`, `path.hash.mode`, `radio.rxgain`) | As in MeshCore, on the same settings as **Mgmt → Radio** (`multi.acks` = **Mgmt → Messages → Direct Message Acks**, `path.hash.mode` = **Mgmt → Advert → Path Hash Mode**, `radio.rxgain` = **RX Boost**). `set radio` takes effect after a reboot, as the app says. |
| `get/set radio.fem.rxgain` (Heltec V4) | **FEM RX Gain** on **Mgmt → Radio**. As in MeshCore, only the V4.3 (KCT8103L front end) can switch its receive amplifier; a V4.2 answers **unsupported**. |

**Access Point vs Station:** Each saved WiFi profile stores whether it uses **AP** or **STA** mode plus the credentials for that mode. Switching profiles is the recommended way to move between a field hotspot, home router, and office WLAN (see [§8.3](#83-wifi-profile-management)). New devices default to **AP** when no Station SSID is configured.

**Access Point mode:** The device creates its own WiFi network (SSID/password from the active profile), assigns clients an address via DHCP (**192.168.4.1/24** on the device), and allows up to **three** associated clients. The WebUI is reachable at **`http://192.168.4.1`** when WebUI is enabled.

---

### 6.9 Firmware Updates

Firmware updates can be performed:

1. **Via the web flasher** — connect the device via USB and use [https://flasher.meshcore.io](https://flasher.meshcore.io) as described in [Section 2.2](#22-flashing-firmware). Settings are preserved unless a full erase is performed.
2. **Online update** — **Mgmt → Update** on the device and in the WebUI (every board with a release file: T-Deck, Heltec V4, SenseCAP Indicator, CrowPanel 3.5, 5.0 and 7, T-Display P4, Wio Tracker L2 Pro). Details below. The T-Display P4 and the CrowPanel 7 also offer **Update ESP32-C6** for their coprocessor.
3. **WebUI .bin upload** — **Mgmt → Global → FW upgrade** in the WebUI (every board): upload the `.bin` built for this board (the file without `-merged`). The device reads the written image back and compares it with the file before it restarts into it ("Written image differs from the file - nothing installed" otherwise: the old firmware stays), then reboots. If the connection drops during the upload, the upload is cancelled and the old firmware keeps running; simply upload again.

**SenseCap Indicator:** the WebUI .bin upload and the web flasher update the ESP32 only. The **RP2040** part is updated online on **Mgmt → Update** (below); an RP2040 image older than v0.9.16 needs the `.uf2` from Releases once over USB first, as described in [SenseCap Indicator — RP2040 coprocessor](#sensecap-indicator--rp2040-coprocessor-uf2).

#### Online update (Mgmt → Update)

The device asks GitHub (`github.com/dabeani/meshcoreterm`) for the latest **stable** release (no pre-releases) and installs the file made for this board. It never installs the same or an older version. Needs **WiFi Station** with an IP and a set clock (NTP or GPS; the secure connection checks certificate dates).

| Row / button | What it does |
|--------------|--------------|
| **Updates** | **Off**: no automatic check. **Notify** (default): checks about 1 minute after start once WiFi and the clock are up, then every 24 h (after a failed check every hour). A new version opens a prompt: **View** opens this page, **Later** waits for the next check. The WebUI shows a bar with **Install / Later / Skip this version / Details**. **Auto**: installs a new version by itself when nobody has touched the device for 10 minutes, no backup, storage switch or WebUI transfer runs and the battery is above about 3.75 V (or the board has none). With sound **quiet hours** set it waits for them, at most 24 h. |
| **This firmware / Latest release** | The running MC-Term version and the newest release with its date. **Check** asks GitHub now. GitHub allows 60 checks per hour per network. |
| **Status / Last check** | Progress or the last result in plain words (for example "Up to date", "v0.9.16 available", "Checksum mismatch: download damaged, nothing installed"). |
| **Install update** | Asks first. Saves all data (same as Reboot), downloads the image into the second firmware slot while a progress screen is shown, checks the size and the SHA-256 checksum GitHub publishes for the file, saves again, switches to the new image and restarts. If anything fails, the running firmware stays and nothing is switched. A red **Cancel** button on the progress screen (tap it; on the T-Deck **Enter** or the trackball click also work; the WebUI has one too) stops the download: nothing is installed, the old firmware keeps running and the status says "Cancelled". Once the new image is being switched it can no longer be cancelled (the screen says so). |
| **Remind me later / Skip this version** | Later: no reminder until the next check. Skip: no reminder for this version (Unskip undoes it); Install still works. |
| **RP2040 part** | (**SenseCAP Indicator** only) The state of the second chip: **build …, up to date**, **update ready, use Install**, **its update follows the firmware update**, **needs one update over USB (.uf2 file); later ones install online**, **update needed, check for updates**, **update needed, no file online for this version (USB: .uf2 file)**, **update running** or **not connected**. |
| **Release notes** | The first lines of the release text. |

Settings, contacts, channels and the identity are kept. Before restarting into the new image, the device reads it back from flash and compares it with the downloaded file. A new firmware that crashes, restarts or loses power within its first minute is replaced by the previous one at the next start (bootloader rollback); on the T-Deck and CrowPanel 3.5 opening the USB serial port restarts the device, so wait a minute after an update before connecting a serial monitor. Needs about 40 KB of free internal memory; otherwise the page says how much is free. The WebUI `.bin` upload stays available.

**SenseCAP Indicator — RP2040 part:** every firmware version knows which RP2040 image it needs. When the RP2040 runs an older one, **Install update** (with no newer firmware waiting) installs it: the device downloads `rp2040_indicator_<version>.uf2` from the release of the running firmware version, checks the SHA-256 checksum GitHub publishes for it, saves your data and sends the image to the RP2040. The RP2040 checks what it received, installs it at its own restart and links again; the ESP32 does not restart. The same progress screen is shown; **Cancel** works until the whole image is sent. Meanwhile the SD card, the sensors and the buzzer of the RP2040 pause, for about 20 seconds. If anything fails before the RP2040 installs, it keeps its image and the status says why.

- After an **online firmware update** the RP2040 update follows by itself a minute or two after the restart (also with **Updates = Off**).
- After a WebUI `.bin` upload or a USB flash: **Notify** shows a prompt after the next check (the WebUI a bar with **Install / Later / Details**), **Auto** installs it under the same rules as a release, **Off** waits for **Check** and **Install**.
- It starts by itself only once per firmware version; after a failed or cancelled update use **Install**.
- An RP2040 image older than v0.9.16 has no receiver for this: the page says **needs one update over USB (.uf2 file)**. Install the `.uf2` once as described in [SenseCap Indicator — RP2040 coprocessor](#sensecap-indicator--rp2040-coprocessor-uf2).

After any firmware update, verify that your radio settings (frequency, bandwidth, etc.) are still correct before transmitting.

**Updating from an older version.** Your settings, contacts, channels and identity are carried over automatically. At the first start after the update the device brings older on-device state into the current layout in verified steps, and only one start later, after everything has loaded cleanly, it removes the leftovers of the old layout. There is nothing to do by hand; if a step cannot complete (for example because the SD card is not inserted), the device keeps running with what it has and tries again at the next start. CrowPanel 3.5 with Primary Disk = SD: the node settings the device really ran with are carried over to the card, contacts and channels stay as they are on the card.

---



### 6.10 Power Management

MeshCore is designed with power efficiency in mind.

**Display sleep:** The display enters soft-off after **Disp. Timeout** (**Mgmt → UI**) elapses; **Mgmt → Lock → Screen Saver** decides whether it goes dark (Disabled, the panel sleeps) or shows a dimmed clock or lock screen. The touch panel remains powered, so a touch wakes the display without a hardware button. This is the largest single contributor to battery life improvement.

**Brightness:** Lower **Mgmt → UI → Brightness** to reduce backlight current. On T-Deck, **Keyboard Light** on **Mgmt → Light** is separate from the display.

**GPS:** The GPS module is a significant power consumer. Disable it (**Mgmt → GPS → GPS function**) when location is not required.

**Radio:** The LoRa radio is active continuously for reception. Reducing TX power and decreasing advertisement frequency reduce transmit power consumption.

**Sounds:** Active buzzers draw current when producing sound. Disabling notifications reduces idle power draw on devices with always-on buzzer hardware.

**Autolock:** Autolock only locks the UI (on touch boards it shows the lock screen); the screen goes dark through **Disp. Timeout**. Use both so the device is locked and dark in a pocket or bag.

---

### 6.11 Audio Notifications

Devices with onboard audio hardware (buzzer or speaker) can play notification sounds for various events. All audio settings are in **Mgmt → Sound**:

- **All Sounds** — master enable for notification audio
- **When Connected** — whether event sounds also play while a phone or computer is connected (default Disabled = silent)
- **Quiet Start / Quiet End** — a daily silent window
- **Boot Sound**, **New DM**, **New Channel**, **Ack** — per-event tones (each has a **Play** preview, on the device and in the WebUI)

**Volume** can be set to Low, Med or High. Disabling individual notification sounds does not affect the other sounds. The remote siren is on **Mgmt → Alarm**.

> **Audio hardware:** T-Deck speaker, CrowPanel 7 I2S speaker, CrowPanel 3.5 buzzer, SenseCAP buzzer (via the RP2040), Heltec V4 buzzer (only with the plug-in buzzer module on GPIO6; without it the Sound settings stay but nothing is heard), T-Display P4 ES8311 speaker (plus vibration for event feedback). The CrowPanel Advance 5.0 has no sound output with the radio in use.

### 6.12 MQTT Observer Uplink: setup step by step

The observer uplink sends what your radio receives to MQTT brokers, for example the public analyzer maps. It runs on the device itself, over WiFi; no phone or computer is needed. Settings: device **Mgmt → MQTT** (page 21) or WebUI **Mgmt → MQTT** (same settings).

**Before you start**

1. **WiFi in Station mode with internet**, and WiFi as the active connection, see [Page 1 — WiFi](#page-1--wifi). Access-point mode has no internet.
2. **Correct clock.** The analyzers log in with a token signed by your node key, and the token carries a date. Set a time zone on **Mgmt → Date/Time** and let NTP sync once (**NTP Status** shows a time).
3. **Your IATA code**: the three-letter code of the nearest airport (for example `VIE` for Vienna). The analyzers group nodes by it.

**Set up a public analyzer (most users)**

1. Open **Mgmt → MQTT**.
2. **IATA code** → **Set** → enter the three letters.
3. **Slot 1** → tap until the analyzer of your region appears (device: **Analyzer EU**, **LetsMesh EU / US**, **DutchMC 1 / 2**, **MeshMapper**, **mc.ca 1 / 2**; the WebUI shows the full names meshcore-analyzer.eu, DutchMeshCore, meshcore.ca).
4. **Observer uplink** → **Enabled**.
5. Watch the **status** row under the slot: **connecting**, then **connected Ns, sent N**. Within about a minute your node shows up on the analyzer's map under your IATA code.
6. Optional: **Owner key** / **Owner email** let the analyzer link the node to you; **RX packets** / **TX packets** / **Status every** choose what is sent (defaults are fine).

Slots 2 and 3 work the same way. Each encrypted broker connection needs about 15–20 KB of memory, so use only the slots you need.

**Your own broker (Custom)**

1. Pick **Custom** in a slot. Rows **URL**, **Auth**, **Audience**, **User**, **Password** and **TLS verify** appear.
2. **URL**: `wss://host:443/mqtt` (WebSocket over TLS), `mqtts://host:8883`, or unencrypted `ws://…` / `mqtt://host:1883`.
3. **Auth**: **Password** (enter **User** and **Password**), **None** (open brokers), or **JWT** (the token the analyzers use; set **Audience** to the broker's host name).
4. The node publishes to `meshcore/<IATA>/<node public key>/packets` (received frames) and `meshcore/<IATA>/<node public key>/status` (periodic status; also the last-will message when the connection drops).

**Status row: what it means**

| Status | Meaning and what to do |
|--------|------------------------|
| **uplink disabled** / **off** | The master switch is off, or the slot has no preset. |
| **no wifi** | No Station connection with internet. Check Mgmt → WiFi. |
| **no time** | The clock is not set yet; a JWT login needs it. Set a time zone, check NTP Status (Mgmt → Date/Time). |
| **bad config** | IATA code missing or not three letters (`XXX` is not accepted), or the custom URL is invalid. |
| **connecting** | Connection is being built. Usually takes a few seconds. |
| **connected Ns, sent N** | Working: connected for N seconds, N messages sent. |
| **retry in Ns (err N)** | The last attempt failed; the next one follows after 15, 30, 60, 120, then every 300 s. A wrong URL, password or audience shows here. |
| **low heap** / **paused** | Not enough free memory right now; the slot waits and resumes by itself. Use fewer slots or close memory-heavy pages (map). |

**Privacy**

- Only what your radio receives anyway (frames that are on the air for everyone) plus a status message with node name, firmware and radio settings is sent; the owner key/email only if you enter them.
- Your **private key never leaves the device**: the login token is signed on the device.
- Switching **Observer uplink** off stops all slots at once.

---

## 7. Device Compatibility

### 7.1 Supported Hardware

| Device | Processor | Display | GPS | Audio | SD Card | BLE | WiFi |
|--------|-----------|---------|-----|-------|---------|-----|------|
| LilyGO T-Deck | ESP32-S3 | 320×240 TFT | ✓ | Speaker | ✓ | ✓ | ✓ |
| LilyGO T-Deck (OG) | ESP32-S3 | 320×240 TFT | — | — | ✓ | ✓ | ✓ |
| Seeed SenseCap Indicator | ESP32-S3 + RP2040 | 480×480 TFT | — | Buzzer (via RP2040) | ✓ (via RP2040) | ✓ | ✓ |
| Elecrow CrowPanel 3.5" | ESP32-S3 | 480×320 TFT | optional header | Buzzer | ✓ | ✓ | ✓ |
| Elecrow CrowPanel Advance 5.0" (untested preview) | ESP32-S3 | 800×480 TFT | — | — | — | ✓ | ✓ |
| Elecrow CrowPanel Advanced 7" | ESP32-P4 | 1024×600 IPS | optional | I2S speaker | ✓ | ✓ (via C6)| ✓ (via C6)|
| Heltec V4 with TFT display | ESP32-S3 | 320×240 TFT | optional L76K | optional buzzer module | — | ✓ | ✓ |
| LilyGO T-Display P4 (preview) | ESP32-P4 | 568×1232 AMOLED | ✓ (L76K) | ES8311 speaker + vibration | ✓ | ✓ (via C6) | ✓ (via C6) |
| Seeed Wio Tracker L2 Pro | ESP32-S3 | 320×240 TFT | ✓ (L76K) | ES8311 speaker | ✓ | ✓ | ✓ |
| Headless boards (WebUI only, experimental; list in [Section 7.2](#headless-webui-only-boards)) | ESP32-S3 (Station G3: ESP32) | — (not driven) | board-dependent | board-dependent | — | — | ✓ |

---

### 7.2 Device-Specific Features & Limitations

#### LilyGO T-Deck

- Physical QWERTY keyboard and trackball provide the most complete input experience
- Keyboard backlight blink notification is available on this device only
- GPS module requires correct UART baud rate (38400) and antenna orientation; external antenna strongly recommended for reliable fix acquisition
- Up to 32 GB SD cards supported; FAT32 format required

#### LilyGO T-Deck (Original)

- No GPS module; GPS-related settings and map **ME** / follow-me behaviour are limited
- Physical QWERTY keyboard and trackball; no **Keyboard Light** / keyboard-blink rows (those are T-Deck only)
- Map tab still supports keyboard pan/zoom (`W`/`A`/`S`/`D`, `I`/`O`, `R`, `T` for altitude bar)
- Same core messaging, channels, and management pages otherwise

#### Seeed Studio SenseCap Indicator

- Touchscreen only; no physical keyboard or trackball
- Button on the top edge: click = screen off/on, read in its own background task so a press is not missed while the screen is busy (same as the Heltec V4 button)
- No built-in GPS; GPS features unavailable
- Rotation 0/90/180/270° (**Mgmt → UI → Rotation**)
- The online update (**Mgmt → Update**) updates the ESP32 and then the RP2040; the WebUI .bin upload updates the ESP32 only. An RP2040 image older than v0.9.16 needs its `.uf2` once over USB
- Dual-MCU architecture (ESP32-S3 + RP2040): ESP32 runs the companion; RP2040 owns the onboard microSD, sensors, buzzer, and battery measurement — both need the images of the same release ([§2.2 RP2040 UF2](#sensecap-indicator--rp2040-coprocessor-uf2))
- Map tiles and primary data can use the RP2040-attached SD when **Mgmt → Global → Primary Disk** is set to **SD Card**; network download remains available when SD is empty

#### Elecrow CrowPanel 3.5"

- Capacitive touchscreen only
- SD card slot available for map tiles
- Buzzer for sounds and the alarm
- No built-in GPS; an external receiver can be connected to the GPS header (RX 18 / TX 17)

#### Elecrow CrowPanel Advance 5.0" (untested preview)

- **Untested preview:** this build was written from Elecrow's schematic and example code and compiles, but it has not run on a real board yet. Display, touch, backlight and radio still need their first check on hardware; please report what you see.
- For hardware **V1.2 / V1.3** only (the version is printed on the back). V1.0 and V1.1 control the display differently and are not supported.
- 800×480 capacitive touchscreen. The UI starts at **UI Zoom 200%**; **Mgmt → UI** changes the zoom and offers **Rotation** 0° / 180°
- Needs Elecrow's **SX1262 LoRa module** in the wireless slot and the DIP switch on the back set to the wireless module ([Elecrow wiki](https://www.elecrow.com/pub/wiki/CrowPanel_Advance_5.0-HMI_ESP32_AI_Display.html)). The switch connects the same pins either to the radio or to the SD slot, speaker, microphone and UART socket, and only the switch can change that
- So with the radio in use there is **no SD card** (settings, contacts and saved map tiles are kept on the internal flash; network tiles work; no backups to a card), **no sound** (the Sound rows show `-`) and **no GPS socket** (**Mgmt → GPS** is not shown)
- No battery reading
- Flash over the board's USB-C socket; the online update (**Mgmt → Update**) is available

#### Elecrow CrowPanel Advanced 7" (ESP32-P4)

- Largest supported display: 1024×600 MIPI-DSI IPS
- WiFi and Bluetooth provided through an integrated ESP32-C6 coprocessor
- Switching between BLE and WiFi happens without a reboot, but takes a little longer than on native ESP32 boards (the coprocessor switches)
- I2S speaker for sounds and the alarm
- GPS not built in; an external receiver can be connected (pins 48 / 47)
- Requires USB-C power delivery capable of 8–10 W for the display and coprocessor; underpowered USB ports may cause display instability

#### Heltec V4 with TFT display

- 320×240 touch TFT (ST7789, CHSC6X touch); boards without the display are not covered by this GUI guide
- Buzzer for sounds and the alarm
- Optional L76K GPS; no SD card
- Button: a click switches the screen off and on, exactly as on the SenseCap Indicator
- The default **Power** is 22 (the radio chip's setting in front of the PA amplifier, as in the base MeshCore Heltec V4 firmware)

#### Seeed Wio Tracker L2 Pro

- 3.2" 320×240 touch TFT (NV3031B, GT911 touch), same screen layout as the T-Deck and the Heltec V4
- ES8311 speaker for sounds and the alarm; L76K GPS (GPS off in the settings powers the receiver down); microSD card (map tiles, backups, SD as Primary Disk; Format SD works on the device)
- Battery voltage from the board's own ADC; USB power is detected
- Buttons: the side WAKE button and the User/Boot button below the screen both work like the SenseCap Indicator's button (a click switches the screen off and on)
- SD card: a card with a GUID partition map (for example erased on a Mac) is recognised and shows **Format SD card (needed)** on Mgmt → Global
- State at v0.9.16: running on a real board with display, touch, both buttons, WiFi, BLE, LoRa, the battery reading, sound, GPS time and the GPS satellite rows checked; a GPS position was obtained indoors at a window (3.5 minutes after the start, then kept); open sky is not checked yet.

#### Small OLED boards (ui-mini)

Boards with a 128x64 OLED and one button (first: DFRobot FireBeetle 2 ESP32-C6 with an SX1276 module) run the baseline MeshCore companion with the compact **ui-mini** screens instead of MC-Term (no PSRAM on these boards). The Home pages are the standard ones (name, unread count, IP, Bluetooth PIN, radio, advert). A received message opens the **message list**: a status bar on top (number of new messages, link state `app` / `wifi` / `bt`, time once the clock is set), then up to three messages, newest first, each with sender, hops in brackets or `(D)` for direct, age and the first line of the text. **Click** = next message (marks it read; after the last one back to Home), **double click** = open the selected message word-wrapped / close it, **long press** = mark all read and go Home. The list keeps the last 16 messages in memory; a restart clears it. Pair the app over Bluetooth (PIN 123456) and set WiFi with `set wifi.ssid` / `set wifi.pwd` in the app CLI, then reboot; the app then connects over WiFi on port 5000.

#### Headless (WebUI-only) boards

> **In plain words:** a headless build has no screen and no touch (the Heltec V3 / V4 show messages on their small OLED). The device is a LoRa node on your WiFi, and you set it up and use it through the WebUI in a browser (Section 5). Boards without a screen that have a user button start in Bluetooth for the MeshCore phone app, like other MeshCore devices; a triple click on the button switches to WiFi and the WebUI. Everything the WebUI offers on the other boards is there: contacts, channels, direct messages, rooms, repeater administration, map (markers; tiles only where the board stores them), sensors, pager alarm, backup, settings. Experimental: release files exist for the Heltec V3 and the XIAO ESP32S3 WIO; the other boards listed below are in preparation and have no release file yet.

Boards: Heltec V3, Heltec V4 with the onboard OLED (the TFT V4 runs the normal touch build), Heltec V4 R8, Heltec E213, Heltec E290, Heltec T190, Heltec RC32, LilyGO T-Beam 1W, LilyGO T-Beam S3 Supreme, Meshnology W12, Station G2, Station G3 (ESP32), ThinkNode M9, Seeed XIAO ESP32S3, Seeed XIAO ESP32S3 WIO.

**First start:**

1. Flash the headless image over USB with the web flasher ([Section 2.2](#22-flashing-firmware)); there is no on-screen setup.
2. A board without a screen that has a user button (list under **Bluetooth by button** below) starts in **Bluetooth**: pair the MeshCore phone app with the PIN `123456`. For the WebUI, **triple-click** the button: the board switches to WiFi and stays there over restarts until the next triple click. The Heltec V3, ThinkNode M9 and XIAO ESP32S3 (without the Wio board) start in WiFi.
3. In **WiFi** the **WebUI is switched on**. Without a saved network the device opens its own **access point**: network name = the device name (a default name is set on the first start), password = the six-digit PIN followed by `00`. A board without any screen starts with the PIN `123456` (password `12345600`). The Heltec V3 and V4 pick a random PIN on the first start and show the hotspot name and its password on the OLED.
4. Connect a phone or laptop to that network and open **`http://192.168.4.1`**. Sign in with user `admin` and the PIN. On a board without a screen, change the PIN on **Mgmt → BLE → Custom PIN** after the first sign-in: until then the start PIN `123456` pairs over Bluetooth and opens the hotspot and the WebUI for anyone nearby.
5. On **Mgmt → WiFi**, add a profile for your own network (Station mode) and select it; from then on the device joins your WiFi and is reachable at `http://<devicename>.local` or its IP. Give the node a name on **Mgmt → Global**.

**What is different from a board with a screen:**

- **Bluetooth by button:** on a board without a screen that has a user button (Heltec V4 R8, E213, E290, T190, RC32, LilyGO T-Beam 1W, T-Beam S3 Supreme, Meshnology W12, Station G2, Station G3, XIAO ESP32S3 WIO) the board starts in Bluetooth; a **triple click** on the button switches to WiFi with the WebUI, and a triple click again switches back. In Bluetooth mode WiFi and the WebUI are off and the board advertises for the MeshCore phone app under the name `MeshCore-<device name>`; the pairing PIN is the device PIN (start PIN `123456`, see First start). Pairing with the app is not checked on these boards yet. The choice is kept over a restart. There is no screen to confirm on, so the switch happens at once. On the XIAO ESP32S3 WIO the status LED flashes briefly every 2 seconds while Bluetooth is active and stays dark in WiFi mode. If WiFi cannot be started at all, these boards fall back to Bluetooth, as boards with a screen do.
- **No Bluetooth** on the Heltec V3 (not enough memory next to WiFi), the ThinkNode M9 and the XIAO ESP32S3 without the Wio board (no button to switch back): the MeshCore phone app connects over WiFi (or USB with **USB Companion**); a saved "BLE" transport preference is treated as WiFi. If the station network cannot be brought up at all, the device opens its access point instead of falling back to Bluetooth.
- **No display, no touch:** the display timeout, lock screen and screen-related settings have no visible effect. Heard contacts are saved to flash as on a board with a screen (without waiting for a screen timeout). Sounds exist only where the board has a buzzer.
- **Heltec V3 and V4: messages on the onboard OLED.** The OLED lists the newest messages first (channels and direct messages together, three at a time with sender or channel and age); the top bar shows the number of new messages, the link (`app`, `ble`, `wifi` or `--`) and the time. **First start:** until an app has connected once, the device has joined your WiFi network or a browser has signed in to the WebUI, the OLED stays on and shows the node name plus how to connect: in Bluetooth mode the **BLE PIN** in large digits, in WiFi mode the hotspot name, its password and `http://192.168.4.1` (or the WebUI address once the device is on your network). The same screen appears whenever there are no messages. The button (PRG): **click** = next message (the one shown counts as read), **double click** = open or close the message in full, **long press** = mark all messages read, **triple click** (Heltec V4 only) = switch between Bluetooth and WiFi; the OLED asks first, a click confirms and the device switches over. After that the OLED switches off 15 s after the last press and comes back with a click or a new message. **Heltec V4** starts in Bluetooth (no WiFi and no WebUI until you switch); **Heltec V3** has no Bluetooth (not enough memory next to WiFi) and starts in WiFi.
- **XIAO ESP32S3 WIO on the XIAO expansion board: messages on its OLED.** The XIAO WIO image looks for the expansion board's 0.96" OLED when it starts and every 30 seconds, so plugging the board in or out needs no restart. With the display it works like the Heltec OLED above: same screens, same button (the Wio board's user button) with click, double click, long press and triple click (the OLED asks first, a click confirms). The first press only wakes a dark display. The expansion board's own button (D1) turns the display on or off; switched on, it goes dark again 15 s after the last press like before. Without the display the button works as before: a triple click switches between Bluetooth and WiFi at once, and the status LED flashes while Bluetooth is on. The expansion board's SD card, clock and buzzer are not used yet.
- **Updates:** the online updater (**Mgmt → Update**) is hidden on these boards: the Heltec V3 has no PSRAM for it, the others are not set up for it yet. Update with the WebUI **FW upgrade** upload (**Mgmt → Global**) or over USB.
- **XIAO ESP32S3 and XIAO ESP32S3 WIO: larger storage.** Their images keep contacts, advert files and backups in a 1.4 MB storage area (it was 320 KB), so all 350 contacts fit (checked on the XIAO ESP32S3 WIO: 350 contacts saved and loaded after a restart, about 1 MB still free). The new layout comes with the first installation of the `-merged.bin` file with the full erase; a board that only gets the update file keeps its old, smaller storage area.
- **Heltec V3 (no PSRAM):** reduced limits: 100 contacts, 32 queued outgoing messages; no map tiles on the device, no MQTT observer uplink (**Mgmt → MQTT** keeps its settings and says the uplink is not available on this board), and no online update (**Mgmt → Update** is not shown, it needs PSRAM): update with the WebUI **.bin upload** or over USB. The V3 image is built **without GPS and without external I2C sensors**: **Mgmt → GPS** is not shown, **Mgmt → Sensors** shows the battery and the chip temperature. **WebUI on the V3:** the full WebUI works over the V3's hotspot and on your WiFi; at most two browsers can be signed in at the same time (the device refuses a third), one is recommended. To fit the 320 KB RAM the V3 keeps smaller histories than the other boards: the newest 16 channel and 16 direct messages, 16 raw packets, 16 direct-message threads, 12 sensor graphs, and pages load one file at a time. If the live connection drops under load the page reconnects by itself within a second.

#### LilyGO T-Display P4 (preview)

- ESP32-P4 with a 568×1232 AMOLED touchscreen; WiFi and BLE through an ESP32-C6 coprocessor (**Update ESP32-C6** on **Mgmt → Global**)
- L76K GPS, SD card, ES8311 speaker (sounds and the alarm siren) and a vibration motor (**Mgmt → UI → Vibration**)
- **Touch Calib.** on **Mgmt → UI** when taps land next to where you press
- Switching from BLE to WiFi reboots into the selected transport
- **C6 firmware:** the WiFi/BLE chip (ESP32-C6) runs ESP-Hosted. LilyGO's current original C6 firmware (the "network adapter" from the LilygoBox release, version 2.12.x) works as delivered, as does the image from **Update ESP32-C6**; an older C6 version than MC-Term's (2.11.6) keeps WiFi and Bluetooth off; the device then asks at start whether to update the C6 (**Update ESP32-C6** on **Mgmt → Global** does the same). Early boards shipped with LilyGO's ESP-AT firmware, which MC-Term cannot use: flash LilyGO's network-adapter image to the C6 once, following LilyGO's README ("Flashing the Coprocessor Network-Adapter Firmware": coprocessor download mode, then a 3.3 V USB-to-UART adapter on the C6 connector).
- **C6 link check:** the WiFi/BLE chip must run the ESP-Hosted firmware. If the link to the C6 fails, the device restarts (the WiFi driver does this itself); after two such restarts in a row the next start keeps WiFi and Bluetooth off and the boot screen shows **C6 link failed: WiFi/BLE off**. The radio, messages and all pages work as usual. Choosing a transport again on **Mgmt** (or a power cycle) tries the C6 once more. Same on the **CrowPanel 7**.

---

### 7.3 Default Radio Settings

The following defaults are applied on first boot when no saved settings exist (tuned for EU/UK ISM bands):

| Parameter | Default Value |
|-----------|--------------|
| Frequency | 869.618 MHz |
| Bandwidth | 62.5 kHz |
| Spreading Factor | 8 |
| Coding Rate | 8 |
| TX Power | 22 (all boards; on the Heltec V4 this is the radio chip's setting in front of its PA amplifier, as in the base MeshCore Heltec V4 firmware) |

For other regions, adjust these settings immediately after first boot via **Mgmt → Radio** before transmitting. Example settings for other regions:

| Region | Typical Frequency | Notes |
|--------|------------------|-------|
| Europe (EU863-870) | 869.525 MHz or 869.618 MHz | 869.4–869.65 MHz sub-band: up to 500 mW ERP and 10 % duty cycle (ERC Rec 70-03) |
| North America (US915) | 915.0 MHz | Check local SUB-GHz regulations |
| Australia (AU915) | 915.0–928.0 MHz | Channel plan varies |
| Asia (AS920-923) | 923.0 MHz | Varies by country |

---

## 8. Advanced Usage

> **This chapter is mainly for technical users.** Beginners can safely skip to [Troubleshooting](#9-troubleshooting) and [Best Practices](#10-best-practices).

### 8.1 Settings Persistence & Sync

> **In plain words:** Your settings are saved automatically on the device. If you have an SD card, a readable copy (`/MCTerm/prefs.txt`) is kept there too. To be safe, occasionally copy that file somewhere, or make a **Backup** slot (Mgmt → Backup). After changing settings, wait a moment before pulling out the SD card.

<details>
<summary>🔧 Technical details: storage layers, prefs.txt keys, Primary Disk switch</summary>

Settings use two layers:

1. **Binary prefs blob** — the authoritative `NodePrefs` store (radio, telemetry, GPS, message options, scopes, etc.) plus manual position, written by `savePrefs()` to internal flash or SD depending on **Primary Disk**.
2. **`/MCTerm/prefs.txt`** — a portable INI-style sidecar (`key=value`, one per line) on the SD card when SD is available.

On boot, the firmware compares **`sync_version`** in internal storage and in `prefs.txt` and reconciles UI-oriented fields from the newer copy. The binary blob path follows **Primary Disk** (below).

#### What is in `prefs.txt`

Besides `sync_version` and UI keys (timeouts, map toggles, region scopes, sound, WebUI flags, zoom/brightness, and similar), the file includes **every field** written by the binary prefs save — for example:

| Category | Example keys |
|----------|----------------|
| Identity / node | `node_name`, `ble_pin` |
| Radio | `freq`, `bw`, `sf`, `cr`, `tx_power_dbm`, `airtime_factor`, `duty_cycle_pct`, `multi_acks`, `rx_delay_base`, `rx_boosted_gain`, `client_repeat`, `path_hash_mode` |
| Telemetry / advert | `telemetry_mode_base`, `telemetry_mode_loc`, `telemetry_mode_env`, `advert_loc_policy`, `auto_advert_zerohop_hours`, `auto_advert_flood_hours` |
| GPS / position | `gps_enabled`, `gps_interval`, `manual_lat`, `manual_lon`, `manual_alt` |
| Contacts / messaging | `manual_add_contacts`, `autoadd_config`, `autoadd_max_hops`, `quick_send_text`, `quick_reply1_text`, `quick_reply2_text`, `msg_auto_retry`, `msg_auto_reset_path`, `msg_mark_delivered_fast`, `msg_replace_hashes` |
| Map / tracking | `map_network_tiles_enabled`, `tracking_enabled`, `tracking_distance_m` |
| Scope defaults | `default_scope_name`, `default_scope_key` |
| Other | `buzzer_quiet`, identity key lines when exported, region scope rows (`ui_rgn…`), etc. |

Whenever settings change in firmware (Mgmt edits, WebUI **Save**, GPS interval updates, and any other path that calls the internal prefs save), the sidecar is scheduled for rewrite (~**120 ms** debounce). After editing, wait briefly before removing the SD card, or leave **Mgmt** / let **autolock** run to force an immediate flush.

**Primary Disk** (**Mgmt → Global → Actions**) selects which store is authoritative for the **binary** prefs blob when SD is available:

| Primary | Behaviour |
|---------|-----------|
| Internal | Internal storage is source of truth; SD file is updated from internal when synced |
| SD Card | SD prefs file is source of truth when the card is present; switching may copy the blob between stores (watch boot log / progress UI). If the card does not answer at a start, that start runs from the internal copies and the SD choice is kept (event log: `storage choice: SD chosen but no SD at boot, running internal`); the next start with the card loads the SD again |

#### What Primary Disk switch copies

Before the switch finishes, firmware flushes every pending save, then copies the **complete** managed state — not just radio fields:

| Layer | Included |
|-------|----------|
| **Node / radio** | Full `NodePrefs` binary blob (`new_prefs`), including GPS interval, manual position, quick-send/reply text, map tiles flag, tracking, scopes, and message options |
| **UI settings** | All Mgmt/WebUI options in internal storage (timeouts, autolock, map, sound, NTP, WebUI, zoom/brightness, identity key path, etc.) |
| **Region scopes** | Region definitions and per-channel scope assignments (internal + `prefs.txt`) |
| **Mesh data** | Contacts, channels, main identity, advert path blobs, WiFi profiles |
| **Internal namespace** | Entire `meshcore` internal export (transport, GPS pin/baud overrides, boot transport, OTA flags, and other dynamic keys) |
| **Sidecars** | `/MCTerm/prefs.txt` (full key set above), advert-path sidecar (contact hop counts, `/ui-advert-paths.bin` ↔ `/MCTerm/ui-advert-paths.bin`), clipboard (per primary mode) |

Everything that can fail on the new store (copy and verify, MC-Term settings, `prefs.txt`, advert-path sidecar) runs **before** the switch commits. If one of them fails (no card, card full, write error), the switch stops: **Primary Disk stays** on the old store with all its data, the device does not restart, and the popup (WebUI: the error message) says why; the event log (`test events`) has a `storage switch failed: …` line. After a successful switch the device restarts on the new store.

A failed write to the store you are **leaving** does not stop the switch, so a full or failing store never traps you on it. From internal to SD, a failed last save to internal flash is skipped. From SD to internal, when the last save of contacts/channels or the settings export to the full or failing card fails, the switch still copies the card's data to internal and then writes the live contacts, channels, node settings and identity from memory over it (they are newer than the card), keeps the internal settings as they are instead of loading the older copy from the card, and refreshes the automatic-repair copy; the event log shows `storage switch: SD write failed (contacts=… nvs=…), RAM state goes to internal`. The card must still be readable for this. If one of these writes to internal fails, the switch stops as above.

A switch is refused with **Backup in progress** while an SD backup, restore or slot delete runs (device, WebUI and USB CLI alike); try again when it is done.

A switch to **SD Card** is refused before it starts when the card is missing (**No SD card**) or has no usable file system (**SD card needs formatting: Mgmt > Global > Format SD**). On the **SenseCAP Indicator** (RP2040 firmware build 20261106 or newer) it is also refused when the card fails (**SD card error**) and while the RP2040 link is down, right after a start or a re-link (**RP2040 link down: try again in a moment**); the device shows it as a popup instead of the confirmation, the WebUI as a notice, the USB CLI as the error. Nothing is copied or changed. With an older RP2040 image the switch itself finds a missing card (it stops as described above).

A switch to **Internal** first checks that the internal flash has room for the copied data, for the folders the advert files need (up to 16, 8 KB each on the internal flash, even for a few small files) and for a headroom of at least 64 KB (see below); if not, it is refused with **LittleFS full need … KB** and nothing switches. Folders for advert files on the internal flash (also their parent folder) exist only while they hold a file; empty ones are removed before this check and before a restore, when a contact is deleted or overwritten, and after advert files are moved to the SD card or cleared. The SenseCAP Indicator's internal flash (320 KB) is too small for the advert files (about 160 KB of data plus 8 KB per advert folder plus the headroom). When the data and the 64 KB headroom fit but the advert files do not, the switch goes ahead and the **advert files and the two automatic-repair copies stay on the SD card**: the device reads and writes them there while Internal is the Primary Disk, the internal flash keeps none of them, and **Mgmt → Global → Storage** (WebUI: Primary storage) shows **· adverts, guardian on SD**. In this mode the switch needs room for the files that go to the internal flash (in whole 4 KB flash blocks) plus the largest of them again plus 64 KB, because a save writes a new copy before it removes the old one; so at least 64 KB stay free even during the largest save (in the normal case the headroom is the largest copied file plus one 4 KB block, at least 64 KB). Without the card in this mode the automatic-repair copy is not saved (it never falls back to the internal flash). Sharing or exporting a contact needs its advert file, so it needs the card in the slot; a restore on Internal puts the slot's advert files back on the card. Switching back to SD finds them where they are. Only boards whose card sits on the co-processor (SenseCAP Indicator) have this mode; on the other boards the internal flash holds the advert files.

Advert files on the internal flash stop at a floor: when less than 72 KB are free (64 KB for the largest verified save, which writes the new copy before it removes the old one, plus 8 KB for a possible new advert folder), new advert files are not written and the event log says **advert files skipped: flash … KB free** once per start; the contact itself is kept and its advert file is written again when there is room and the contact adverts. A SenseCAP Indicator on Internal switches to **adverts on SD** by itself as soon as the card answers, before the first advert file would go to the flash (event log: **advert files now on the SD card**); advert files still on the flash from before are removed then, the card holds the live set. Empty advert folders (8 KB each) are removed at every start, and the file manager can delete an empty folder. Before v0.9.16 a board on Internal could fill its flash with advert files until every save failed.

Older firmware did not copy the advert-path sidecar on a switch to SD, so contact hop counts were missing afterwards. When SD is primary and the internal flash still has `/ui-advert-paths.bin`, the next start merges it into the SD list (SD entries win), writes the result to SD and only then deletes the flash copy (event log: `advert hops: imported old internal copy`).

When **SD Card** is primary, the saved advert files of the contacts are kept on the card only; the device never prunes them to match the internal folder, also not after a start without the card (adverts heard meanwhile are added to the card when it is back).

When **SD Card** is primary, day-to-day saves for **contacts** and **channels** go to the SD mirror paths (for example `channels2.bin` under `/MCTerm/primary_state_v2/`). Adding or joining a channel from the Msgs tab, **Mgmt → Channels**, or the WebUI persists there; you do not need a separate “apply” step beyond confirming the add/join dialog.

Progress is shown on device (**Storage switch**). Wait until it completes before removing the SD card.

`prefs.txt` is also updated from current in-memory settings whenever SD is mounted (see debounce note above). Moving an SD card between devices can transfer settings if the sync version on the card is newer. The internal clipboard is stored separately at `/clipboard.txt` on SD and is restored on boot when present.

SD **Backup** (Mgmt page 19) snapshots the stored device data to named slots on the card; it is separate from day-to-day `prefs.txt` sync (see page 19 notes above).

</details>

---

### 8.2 Map Tiles Setup

> **In plain words:** The map needs picture tiles. Easiest way: connect the device to a WiFi **with internet** (Station mode), turn on **Mgmt → Map → Network Tiles** *and* **Local Tiles**, and pan around — tiles are downloaded and saved for offline use. Alternatively copy a prepared tile folder onto an SD card. Short version: [Show a map (map tiles)](#show-a-map-map-tiles).

Map imagery uses the standard slippy-tile layout: each file is `{z}/{x}/{y}.png` (e.g. `12/2048/1365.png`). The root directory is set in **Mgmt → Map → Tiles Folder** (default `/tiles`).

You can load tiles in two ways: copy them onto the device in advance, or let the firmware download them over WiFi when **Network Tiles** is enabled.

#### Where tiles are stored (Primary Disk)

The **local tile cache** — both pre-copied tiles and tiles saved after a network download — is written to:

| **Mgmt → Global → Primary Disk** | Tile cache backend |
|----------------------------------|-------------------|
| **Internal** (default on many boards) | Device **internal flash** (LittleFS), under the path from **Tiles Folder** |
| **SD Card** | **microSD card**, under **Tiles Folder** on that card |

Switching **Primary Disk** changes where new network downloads are saved and where **Local Tiles** reads from. Use **Mgmt → Map → Tiles Folder → Open** to pick the subdirectory (e.g. `/tiles`) on whichever backend is active.

On the SenseCAP Indicator the SD card sits on its second chip (RP2040); with **Primary Disk = SD Card** the tiles are stored on that card, exactly as on the other boards.

#### Preparing tiles manually (offline copy)

1. Use a tile tool such as [MOBAC (Mobile Atlas Creator)](http://mobac.sourceforge.net), [MAPC2MAPC](https://www.the-thorns.org.uk/mapping/), or a `wget`-style slippy downloader
2. Select the same source as **Mgmt → Map → Tile Source** (or another compatible one) and your area of interest
3. Export zoom levels **8–16** (or fewer on small cards; zoom 16 grows quickly)
4. Copy the `{z}/{x}/{y}.png` tree onto the microSD card with a computer, then set **Primary Disk** to **SD Card** and **Tiles Folder** to that directory. Internal storage is filled by the network download described below.

**On-device folder selection:**

1. Set **Primary Disk** if you want internal flash vs SD card as the tile store
2. **Mgmt → Map → Tiles Folder → Open** — browse the active backend and tap **Use** on the folder that contains the zoom-level directories
3. Enable **Mgmt → Map → Local Tiles**

The map reads from that cache. A **32-tile LRU RAM cache** avoids re-reading storage on every pan frame.

#### Network tile download (WiFi)

1. Join a WiFi network **with internet** in **Station** mode (**Mgmt → WiFi**). The device's own access point has no internet, and in Bluetooth mode WiFi is off. While Network Tiles is enabled but cannot download, its row shows **No WiFi**.
2. Enable **Mgmt → Map → Network Tiles** (device or WebUI **Mgmt → Map**: the same setting)
3. Enable **Mgmt → Map → Local Tiles** — **required** if downloads should be **saved** for later offline use. With Local Tiles off and Network Tiles on, tiles are shown from the network but **not** written to storage (RAM-only for that session).
4. Pan the map to areas that are not yet cached; missing tiles are fetched from the selected **Tile Source**, displayed immediately, and written under **Tiles Folder** on **internal flash** or **SD card**, according to **Primary Disk**

Firmware checks the local cache first, then the network. After a successful download, the PNG is stored at `{Tiles Folder}/{z}/{x}/{y}.png` on the selected backend so later sessions (or **Local Tiles** only, without WiFi) can reuse it.

**Typical combinations:**

| Local Tiles | Network Tiles | WiFi | Result |
|-------------|---------------|------|--------|
| On | On | Connected | Cache first, then download and **save** missing tiles |
| On | Off | — | Offline cache only |
| Off | On | Connected | Online view only; **no** persistence to storage |
| Off | Off | — | No map imagery (grid/positions may still show) |

> **Attribution:** When using OpenStreetMap tiles, display of attribution ("© OpenStreetMap contributors") is required by the OpenStreetMap licence. The device itself does not display attribution text on the map view; if you publish screenshots or use the map data in a public context, ensure compliance with the OSM tile usage policy.

---

### 8.3 WiFi Profile Management

> **In plain words:** A profile is a saved WiFi setup (for example "Home", "Office", "Field hotspot"). Switch between them with **Mgmt → WiFi → Pick → Select**.

WiFi profiles are the primary way to manage connectivity. **Each profile is a complete WiFi configuration**, not just an SSID/password pair:

| Stored per profile | Description |
|--------------------|-------------|
| **Mode** | **Access Point** (device is the hotspot) or **Station** (device joins another network) |
| **STA SSID / password** | Used in Station mode |
| **AP SSID / password** | Used in Access Point mode |
| **IP Mode / static IP** | DHCP or static IP, subnet, gateway and DNS (Station mode) |

Examples: a profile **Field AP** (AP mode, custom SSID for deployment), a profile **Home** (STA mode, home router credentials), and a profile **Office** (STA mode, office WLAN). Tap **Pick → Select** to activate a profile; the device applies mode and credentials and restarts WiFi when WiFi transport is already running.

The WiFi passwords are stored encrypted with a key that stays on this device (switched on after the first stable minute of a new firmware, so an automatic rollback still finds them). After a downgrade to older firmware (v0.9.14 or earlier, over USB) the saved WiFi passwords can't be read: enter them again. A backup restored on another device or after a factory reset also asks for the passwords again (Mgmt → WiFi shows a notice).

#### Defaults (new or empty fields)

| Setting | Default |
|---------|---------|
| Mode (new device, no STA SSID yet) | **Access Point** |
| Mode (upgraded device with STA SSID already saved) | **Station** (preserves existing behaviour) |
| AP SSID | Device **node name** (invalid characters stripped; max 32 characters) |
| AP password | **BLE PIN** formatted as six digits plus `00` (8 characters for WPA2, e.g. PIN `123456` → password `12345600`) |
| AP DHCP | **192.168.4.1/24** on the device; up to **3** clients |

#### Creating a profile

1. **Mgmt → WiFi → New Profile → Add** (or **Pick → New Profile → Add**), enter a name. In the WebUI: **WiFi → Add a network**.
2. The editor opens with an empty **Station** profile (DHCP). Set **Mode**, SSID and password (or the AP fields) and the IP mode.
3. **Save** stores the profile and keeps the current connection, so you can add networks while you are connected over WiFi. **Connect** (WebUI: **Save & connect**) stores it and switches the WiFi to it right away. **Cancel** drops it.

The whole profile is written in one step. A name that already exists, a password outside 8–63 characters or a malformed IP address is reported and nothing is stored. Without any saved profile, the running settings are kept as an active **Default** profile when the first new profile is saved.

#### Switching profiles

1. **Mgmt → WiFi → Profile → Pick**
2. Each row shows the profile name and **AP** or **STA**
3. Tap **Select** on the desired profile
4. The main WiFi screen updates; if WiFi transport is active, settings are applied without a full device reboot when possible

#### Editing a profile

Tap the profile **name** in the picker (WebUI: **Edit**), or tap a field on **Mgmt → WiFi** to edit the active profile. Changes collect in the editor until **Save** or **Connect**: **Save** on the active profile stores it without reconnecting (the running WiFi keeps the old settings until **Connect** or **Select**); **Connect** applies it at once. Stored passwords stay unchanged unless you enter a new one (the WebUI never shows them).

#### Deleting a profile

1. Open the profile picker (**Pick**)
2. Tap **Del** on the profile row
3. Confirm deletion

If you delete the active profile, firmware selects another saved profile or clears the active name if none remain.

<details>
<summary>🔧 Legacy profiles and where profiles are stored</summary>

#### Legacy STA-only profiles

Older firmware stored only Station SSID and password per profile. On first boot with newer firmware, those files are upgraded automatically (**MWP1 → MWP2**): Station fields are kept; mode is **Station** if an SSID was set, otherwise **Access Point**. One-time global AP settings from older internal keys, if present, are merged into the active profile and removed from internal storage.

#### Profile persistence

Profiles are stored in internal flash (LittleFS) as `/state_v2/wifi_a` / `wifi_b` with a manifest (format **MWP3**, two copies so a power cut cannot lose them), mirrored on SD as `/MCTerm/primary_state_v2/wifi_profiles_*.bin`. They survive reboots and firmware updates. They are **not** part of `prefs.txt`, but they **are** included when you switch **Primary Disk** (see [§8.1](#81-settings-persistence--sync)) and in **Backup** slots.

</details>

---

### 8.4 Repeater & Room Server Administration

> **In plain words:** Manage a repeater or room server from your own device, over the mesh, if you have its admin password.

Remote administration is accessible from the contact detail view when the target contact is a repeater or room server and you have the admin credentials. Logging in with an **empty password** is allowed (device and WebUI): a repeater lets you in if you are already on its access list (with the rights you had), or as a guest if it has no guest password; a room server without a password lets you in directly.

Key workflows covered in [Section 4.4](#44-contacts-tab):
- Viewing live status and statistics
- Managing the access control list (ACL)
- Editing device name and radio parameters
- Setting advertisement intervals
- Reading and correcting the remote device clock
- Running raw CLI commands for advanced configuration

**Password security notes:**
- Admin passwords are stored per-public-key in device flash. The stored form is hashed, so the cleartext password is never persisted.
- If you forget the admin password, physical access to the repeater is required to reset it via USB.
- ACL entries set each client's permission level (Guest, RO, RW, Admin). A login with a password is checked against the admin and guest passwords; an empty password works when you are already on the ACL, and anyone gets in as guest when the guest password is empty.

---

### 8.5 Manual Contact Import

When you need to message a specific node but cannot wait for its advertisement packet — for example, before deploying two devices in different locations — use the manual contact import:

1. Obtain the target node's full 32-byte hexadecimal public key (on the target device: **Mgmt → Global → Public Key**, long-press the public-key block to copy it, then transfer it by any means)
2. On your device, go to **Mgmt → Contacts → Manual Add**
3. Paste or type the public key hex string
4. Enter a display name
5. Tap **Add**

The contact is immediately added to your list. Sending a message to this contact before an advertisement has been received will use flood routing to reach the destination, since the routing path is not yet known.

---

### 8.6 Optimisation Tips

#### Maximising Range

- Use a lower bandwidth (62.5 kHz) and higher spreading factor (SF 11–12) for maximum link budget. Be aware this significantly slows message delivery and increases airtime.
- Position repeaters at elevated locations — hilltops, rooftops, towers — with unobstructed line of sight.
- Use a quality external antenna with a gain appropriate for your deployment distance. Replace the stock antenna on devices where the connector is accessible.
- Lower coding rate (CR 5) is faster but less resilient to interference. In noisy RF environments, try CR 7 or 8.

#### Reducing Channel Congestion

- Increase advertisement intervals (Mgmt → Advert). In an established network with stable membership, a flood advert every 12–24 hours is sufficient.
- Limit auto-add by setting **AutoAdd Max Hops** to 0 or 1 in Mgmt → Contacts. This prevents distant nodes — whose messages are unlikely to reach you directly — from flooding your contact list.
- A mesh with many nodes all using SF 12 and frequent advertisements can quickly saturate the channel. Consider multiple frequency groups or reduce advertisement density.

#### Battery Life

- Set **Disp. Timeout** to 15–30 s (Screen Saver **Disabled**) and enable Autolock with a 60 s timer
- Lower the **Brightness** slider
- Disable GPS when not needed
- Disable sounds on devices with active buzzers
- Increase advertisement intervals to reduce TX events
- Use SF 7–8 (shorter messages = shorter airtime = less TX current)

#### Messaging Reliability

- Enable **Auto Retry** and **Auto Reset Path** together: failed messages will trigger a full path re-discovery and retry automatically
- Use **Ping** (contact detail → PING) to verify reachability before sending long messages
- If a contact is consistently unreachable, use **Mgmt → Advert → Scan Rpts** to list overheard repeaters and their signal quality
- Check **Stats** (Mgmt → Stats) for error events and duplicate counts. High traffic noise-floor degradation is visible in the noise floor reading on the Stats page.

---

## 9. Troubleshooting

### First checks (try these before anything else)

1. **Is the antenna attached?**
2. **Are Freq / BW / SF / CR identical** to the other devices? (**Mgmt → Radio**)
3. **Is anyone else actually in range and switched on?** Send an advert (**Mgmt → Advert**) and wait a minute or two.
4. **Is the screen locked?** Long-press for 2 seconds to unlock.
5. **Is the USB power strong enough?** (Large screens need a proper power supply.)
6. **Did you restart the device?** A reboot (**Mgmt → Global → Reboot**) solves many transient problems.

The tables are grouped by topic. Each row: what you see, the most likely cause, what to do.

### Map & GPS problems

| Symptom | Most Likely Cause | Recommended Action |
|---------|------------------|--------------------|
| Map stays black, blue **No map tiles** banner | No saved tiles, and Network Tiles off or no WiFi with internet | Follow the second banner line (also shown on WebUI **Mgmt → Map**): join a WiFi in **Station** mode with internet and enable **Mgmt → Map → Network Tiles** + **Local Tiles**, then move the map ([Show a map](#show-a-map-map-tiles)). Copied tiles: check **Primary Disk** (SD inserted if SD primary) and that **Tiles Folder** contains the zoom folders |
| Map shows "No GPS fix" | GPS module searching; no satellite signal | Move to an open area with clear sky view; allow 3–5 minutes for cold start; verify GPS is enabled in Mgmt → GPS |
| Map tiles load from network but are slow | WiFi connected via coprocessor with limited RPC bandwidth | Normal behaviour on CrowPanel 7"; tiles load in the background — panning speed improves as the RAM cache fills |

### WiFi, WebUI & app connection problems

| Symptom | Most Likely Cause | Recommended Action |
|---------|------------------|--------------------|
| WiFi won't connect | Wrong SSID or password | Re-enter credentials in Mgmt → WiFi; check that the access point is reachable and using a 2.4 GHz band (5 GHz not supported) |
| WebUI does not load | Device not on WiFi or wrong IP address | Check WiFi status (Mgmt → WiFi); **WebUI** must be Enabled and WiFi the active connection; open `http://<IP>` or `http://<devicename>.local` |
| WebUI not reachable although WiFi is connected | WebUI switched off | **Mgmt → WiFi → WebUI** on; **WebUI Server** must show **Running** |
| WebUI shows stale data after reconnecting | Browser WebSocket reconnecting | The browser reconnects automatically; wait 1–3 seconds after the page indicates "Connected" for all data to repopulate |
| BLE pairing fails | Wrong PIN entered on the connecting device | The PIN is the 6-digit **Custom PIN** in Mgmt → BLE; delete the existing pairing on the phone and pair again |
| App over USB cannot connect | **USB Companion** is off | Turn on **Mgmt → UI → USB Companion** (device or WebUI). With it off, the USB port is the debug log/CLI port. |
| No debug log or CLI on the USB port | **USB Companion** is on | Turn it off on **Mgmt → UI** (device or WebUI). The log and the CLI come back at once. |
| Device reboots during WiFi/BLE switch | Not expected: the switch is live on every board except the T-Display P4 (which reboots by design) | Report it with the serial log (or **Copy Debug Snapshot** from the WebUI help) |
| MQTT slot does not connect | No IATA code, no internet over WiFi, or not enough free memory | Set the **IATA code**, check that WiFi is in Station mode with internet; the slot status shows the error and the retry time |

### Radio, contacts & messages problems

| Symptom | Most Likely Cause | Recommended Action |
|---------|------------------|--------------------|
| No contacts appearing | No nearby nodes or wrong radio settings | Verify frequency, bandwidth, SF, CR in Mgmt → Radio; check that at least one other node is powered and on the same settings |
| Messages show `x` (not delivered) | Destination out of range, stale path, or no repeater coverage | Tap the contact → **RSTPath**; enable Auto Retry and Auto Reset Path; check the route with **Trace** |
| Repeater login fails | Wrong admin password or insufficient ACL role | Verify the password; if forgotten, reset the repeater via USB |
| Duplicate contacts appearing | Two nearby nodes generating identical public key prefix bytes | Use **Manual Add** to clarify identities; this is rare but can occur with large meshes |
| Unread badges after reading on phone only | Read state is not synced from the companion app after disconnect | Tap **Read** in the thread header, or open the thread on device; new traffic while companion is connected is marked read automatically |
| Alarm does not sound | **Alarm Seconds** is 0, trigger off, phrase/match/sender filter doesn't fit, or sounds muted | Set **Alarm Seconds** above 0; check **Trigger**, **Phrase**, **Match**, **Senders/Channels** and **Mgmt → Sound → All Sounds** / Quiet Hours; test with a message from an allowed sender (see [Page 20 — Alarm](#page-20--alarm)) |
| Airview shows only a flat quiet column | Nobody transmitting on your settings, or radio settings differ from the others | Check Freq/BW/SF/CR, send an advert and look for your red **TX** mark (see [Airview](#airview-mgmt--stats--radio--airview-device-and-webui)) |
| Stats graphs appear empty | No radio packets yet received | Wait for radio events; graphs populate on each received and transmitted packet |

### Power, storage & updates problems

| Symptom | Most Likely Cause | Recommended Action |
|---------|------------------|--------------------|
| Screen stays dark on boot | Inadequate USB power (especially CrowPanel 7") | Use a USB power supply rated for at least 10 W; try a powered USB hub |
| Device restarts, **Mgmt → Global → Reset** shows **Brownout** | Supply voltage too low (weak battery, thin cable, weak USB port) | Charge the battery, use a good cable and power supply; WiFi failures often start here because WiFi needs the most power |
| Touch not responding | Autolock is active | Long-press anywhere on the screen for 2 seconds to unlock; with a Security Lock a tap opens the PIN pad or the dots |
| SD card not detected | Card not fully seated or incompatible format | Reseat the card; ensure it is formatted as FAT32; cards larger than 32 GB may need to be reformatted |
| "Storage layout update" at the first boot after updating to v0.9.15 | One-time conversion of the saved adverts into 16 subfolders | Normal, about 1 minute; it continues after a power cut. Older backups can still be restored |
| Reboot / Shutdown says "Save failed" | A settings, mesh or contact save failed (e.g. SD card error) | The message names what failed. Fix the cause (SD card), or choose Reboot again within 15 s to restart anyway -- the unsaved changes are then lost The save part of a reboot is limited to about 15 s and is skipped at once when the contact store is already failing (event log: **reboot flush skipped** / **reboot flush over budget**), so a reboot can never hang in it. |
| WebUI firmware upload stays on "Saved - rebooting..." or ends with "Firmware saved; persistence flush failed" | The save before the restart failed: the internal flash is full or the card fails. The new image is already selected | Free space (Storage page: capacity; delete files, or on the SenseCAP let the advert files move to the card), then **Mgmt → Global → Reboot** twice within 15 s, or press reset. The device then starts the uploaded firmware. Older firmware (up to v0.9.15) could sit in this save for ever: reset the device |

### Clock & time problems

| Symptom | Most Likely Cause | Recommended Action |
|---------|------------------|--------------------|
| NTP not syncing | No WiFi connectivity or NTP server unreachable | Check WiFi status; verify the NTP server in Mgmt → Date/Time; for offline networks use GPS or manual time entry |
| **NTP Status** stuck on **Syncing...** | SNTP not completing, NTP blocked by higher prio, or interval **Once** already done | Serial: `debug clock on`; look for `[CLK] ntp configTzTime`, `sntp_cb`, `may_apply ... DENY winner=`; confirm **NTP** in **Sync Prio** and WiFi IP |
| Clock wrong by ~1 h (e.g. UK BST) | Wrong timezone or missing DST rules | Use `BST` or `UK` for UK (with DST), `CET` for Central Europe, or `UTC+2` for fixed offset; not IANA names like `Europe/London`; save TZ then confirm status bar; enable NTP + WiFi for sync |
| System clock shows wrong year | Bad GPS time or rogue NTP source | The firmware validates time against a 2020–2050 plausibility range; if GPS is providing a wildly wrong date, try disabling GPS time sync and using NTP only |

> **Something that used to be broken?** Fixed bugs (for example older problems with channels on SD, the Backup page title or the contact detail view) are listed per version in the [CHANGELOG](CHANGELOG.md). If your problem looks like one of them, update the firmware first (see [Section 6.9](#69-firmware-updates)).

---

## 10. Best Practices

### Network Deployment

- **Place repeaters high.** The single most effective way to extend a MeshCore mesh is putting at least one repeater at elevation (a rooftop, hill, or tower) with clear line of sight to as many participants as possible.
- **One frequency, one mesh.** All nodes in a communicating group must use identical radio settings. Document the agreed settings before deploying devices in the field.
- **Use dedicated repeater hardware.** Running a companion-radio device as a relay is not recommended; it does not forward packets. Use repeater firmware on dedicated hardware for infrastructure nodes.
- **Plan your hop budget.** Each additional hop adds latency and consumes channel bandwidth. Design the network so that most nodes need at most 2–3 hops to reach any destination.

### Security

- **Set a strong admin password** on all repeater and room server nodes before deployment. An empty or default admin password allows anyone on the mesh to reconfigure or reboot the hardware.
- **Use PSK-protected channels** for any communication that should not be readable by all participants. The Public channel is visible to every node on the frequency.
- **Do not share admin credentials over mesh messages.** The admin password should be distributed out-of-band (in person or via encrypted link).
- **Disable telemetry sharing** (TPERM) for contacts you do not trust with your location data.
- **Rotate PSKs** for private channels periodically, especially after a member leaves the group.

### Everyday Operation

- **Name your device clearly.** Use a name that uniquely identifies you within your group (e.g. your callsign or first name + last initial). Generic names cause confusion on the contact list.
- **Use Favourites.** Star the contacts you communicate with most often and activate the Favs Only filter for a clean, focused contact view during an event.
- **Keep SD tiles updated.** Before a field event, download fresh map tiles for the target area and copy them to the SD card. OSM data improves continually — tiles from 6+ months ago may be noticeably outdated in actively mapped regions.
- **Check Stats before an event.** Review Mgmt → Stats → noise floor and last RSSI/SNR after deploying to verify you are on a clean frequency with adequate signal margins.
- **Use Ping to verify routes.** Before relying on a contact for communications, send a Ping from the contact detail view. The measured round-trip time gives a realistic indication of whether messages will get through reliably.
- **Back up your settings.** Periodically copy `/MCTerm/prefs.txt` to a safe location. It lists UI preferences plus the full radio/node field set (see §8.1). For a full device image including contacts and message stores, use **Mgmt → Backup** slots in addition to keeping `prefs.txt`.

---

*MeshCore is open-source software released under the MIT licence. Contributions, bug reports, and device support requests are welcome via the project repository.*

