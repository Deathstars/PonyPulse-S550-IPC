# PonyPulse for the S550 Mustang

<h1 align="center"><a href="https://mustangflasher.web.app/">👉 Open the PonyPulse Web flasher</a></h1>

**Install the current beta with a USB vLinker FS.** The entire flash runs in your browser. There’s no flashing software to install or license to buy.

PonyPulse is custom firmware for Ford’s digital instrument cluster. It offers ten layouts, live gauges and cards you control from the steering wheel.

[Installation](#installation) · [Step-by-step screenshots](INSTALLATION.md) · [Layouts](#choosing-a-layout) · [Card order](#cards-and-steering-wheel-controls) · [Speed-limit signs](#speed-limit-signs-and-forscan) · [Mustang6G](https://www.mustang6g.com/forums/threads/digital-ipc-mod-for-the-s550-new-layouts-tsr-support-and-more.236097/) · [Reddit](https://www.reddit.com/r/Mustang/comments/1ye0c6k/four_new_layouts_and_camerabased_speed_signs_on/)

> [!IMPORTANT]
> **Beta 3c is a prerelease.** Hardware testing of this build is pending. Check the version shown beside **Firmware** in the flasher before you start.

## What's new in Beta 3c

### Gauge and page memory

Leave the cluster on **Show Gauges** with three instruments selected. When the cluster wakes with its memory intact, it now returns to that screen with all three gauges. In [Beta 3b](https://github.com/Deathstars/PonyPulse-S550-IPC-Firmware/releases/tag/beta-3b), it could fall back to **Trip / Fuel Info** or show empty gauge slots.

- **Configure MyGauges** remembers up to three choices, including a deliberate empty selection. The checkmarks stay visible while the cluster waits for live readings.
- **Ford GT** remembers its own card. For example, you can leave Ford GT on **Road** and the other layouts on **Now Playing**. Each resumes its own selection.
- **Trip / Fuel Info** still opens if you chose it. A delayed startup message can no longer overwrite a newer page choice.

The cluster stores these choices in RAM during sleep. A full reset restores **Trip 1**, clears the gauges and returns Cluster Appearance to **Change with drive mode**. Overnight retention still needs a physical test.

### Display fixes

- **Fox Body** moves the compass heading 60 pixels to the right so it clears the outside temperature. We checked [13° and N](Screens/Fox-Body-Compass.png), 113° and NW, and −40° and SW.
- **S650 Track** keeps the rising section of the tachometer and levels the bar from 4,000 RPM to the right edge on GT and EcoBoost. The RPM readout lines up with the bar. Calibration, shift points and warning thresholds are unchanged.
- **S650 Track** now has matching curves around the coolant and fuel scales. The blue background follows the labels on both sides and meets a straight lower edge beneath the media title, temperature and compass.

![S650 Track with a level tachometer, three selected gauges and matching curves around the coolant and fuel scales](Screens/S650-Track.png)

### Also included from Beta 3b

The [Last Call opening screen](Screens/Last-Call.png) replaces the Pony emblem with a blue Mustang GT. The Mach 1 opening remains available. If the cluster retains its settings, **Appearance Memory** restores your chosen layout after the opening finishes.

**Show Gauges** puts Now Playing and Road directly after the three gauges. **Ford GT** adds [Now Playing](#ford-gt) between Boost and Blank.

![Ford GT](Screens/Ford-GT.png)

![Twin Cowl Road card with a lead car, four following-distance bars and cars in both blind spots](Screens/Speed-Limit.png)

![Fox Body Steering Angle card showing −60° with peaks of −94° and +118°](Screens/Fox-Body-Steering-Angle.png)

## Custom firmware requests

We’ve spent many hours reverse engineering Ford’s cluster firmware, developing PonyPulse and testing it on the road.

For a **nominal fee**, we can build custom firmware with a layout of your choice. We can also feature your own Mustang in the startup animation and on the Road card.

Have something else in mind? [Share your idea on GitHub](https://github.com/Deathstars/PonyPulse-S550-IPC-Firmware/issues/new).

## Features

- All original Ford layouts and drive modes remain available.
- Ten layouts with MyColor, animated drive modes and live gauges.
- Steering-wheel cards for vehicle data, shift history, navigation and media.
- Camera speed limits, lane guidance, blind-spot alerts and adaptive cruise displays.

**Beta 3 demo archive** · [Full demo](Videos/Sprinted%20Beta%203.mp4) · [Acceleration and drive modes](Videos/Acceleration%20and%20drive%20modes.mp4) · [Card tour](Videos/Card%20tour.mp4) · [Chapter times](Videos/Sprinted%20Beta%203.csv)

These earlier QNX recordings use simulated inputs and show the previous card order.

### Choosing a layout

Open **Pony → Cluster Appearance**, select a layout and press **OK**.

| Layout | Instruments | Preview |
| --- | --- | --- |
| Ford Normal | Twin dials, center card | [View](Screens/Ford-Normal.png) |
| Ford Sport | Sweeping tach, round speedometer | [View](Screens/Ford-Sport.png) |
| Ford Track | Horizontal tach, large speed and gear | [View](Screens/Ford-Track.png) |
| Twin Cowl | Digital RPM, center gauges, compact Road | [View](Screens/Twin-Cowl.png) |
| Twin Cowl Wide | Deeper illuminated dial sweeps | [View](Screens/Twin-Cowl-Wide.png) |
| Fox Body | Heritage dials, circular Road view | [View](Screens/Fox-Body.png) |
| S650 Track | Wide racing tach, central speed and gear | [View](Screens/S650-Track.png) |
| Afterglow | Angled center panel, rising tach | [View](Screens/Afterglow.png) |
| Red Sector | Left tach, central speed, red trim | [View](Screens/Red-Sector.png) |
| Ford GT | Dotted tach, large gear, live gauge column | [View](Screens/Ford-GT.png) |

### Drive modes and MyColor

Available modes depend on the car. The demo shows Normal, Sport, Sport+, Track, Drag Strip, Snow/Wet and MyMode.

[Both Cowls](Screens/Cowl-Track.png) show a galloping pony. [Fox Body](Screens/Fox-Track.png) uses a center dial. [Ford GT](Screens/GT-Track.png) scrolls through mode initials. MyColor adjusts sweeps and trim while warning colors stay fixed.

### Active exhaust

On equipped cars, the Twin Cowl header shows **green for Quiet**, **white for Normal**, **amber for Sport** and **red for Track**. The Road card highlights only Quiet (green) and Track (red) on the car’s exhaust tips.

| Twin Cowl header · Quiet | Road card · Track |
| :---: | :---: |
| ![Four green exhaust rings in the Twin Cowl header](Screens/Exhaust-Header.png) | ![Four red exhaust tips below the Mustang’s rear bumper in Track mode](Screens/Exhaust-Tips.png) |

### Cards and steering-wheel controls

Select up to three gauges in **Pony → Gauges → Configure MyGauges**. Open **Pony → Gauges → Show Gauges**. Press **Down** to move through the table in order or **Up** to go back. [Ford GT](#ford-gt) has its own sequence.

| Down | Card | Display |
| ---: | --- | --- |
| 1 | 3 Gauges (MyGauges) | Up to three selected instruments |
| 2 | Now Playing | Source, title and artist, including Hebrew text |
| 3 | Road | Lanes, lead vehicle, cruise gap, blind spots and turns |
| 4 | Shift Recap | Last four shifts, RPM and difference from the shift marker |
| 5 | Steering Angle | Live angle and left/right peaks |
| 6 | MyGauges Memory | Minimum, current and maximum readings |
| 7 | Accelerometer | G-force with independent reset |
| 8 | Gauge Detail | Up to five numeric readings |

After the last card, **Down** returns to **3 Gauges**. The cluster skips Accelerometer or Gauge Detail if either is unavailable.

Hold **OK for two seconds** on Steering Angle or Memory to reset that card’s peaks. Brief peaks between samples can be missed.

Gauge choices include air/fuel ratio, axle oil temperature, cylinder-head temperature, engine oil pressure and temperature, inlet air temperature, transmission fluid temperature, vacuum/boost, vacuum and voltage.

Trip 1, Trip 2 and Tire Pressure use the separate Trip/Fuel menu.

### Live gauge values

PonyPulse adds live readings above the temperature and battery voltage dials on Ford’s original **MyGauges** page.

![Ford MyGauges close-up showing 35 °C above the inlet air temperature dial and 12.5 V above the battery voltage dial](Screens/Ford-MyGauges.png)

### Battery voltage

The filtered reading displays one decimal without rounding up. **12.59 V** appears as **12.5 V** and **13 V** as **13.0 V**. Invalid readings clear until the signal returns.

### Ford GT

![Ford GT showing the Now Playing card beside the gear indicator and the compact road on the left](Screens/Ford-GT-Now-Playing.png)

**Down** cycles through Vacuum → Boost → **Now Playing** → Blank → Road → Vacuum. **Up** reverses the order. GT starts on Vacuum and EcoBoost on Boost.

Now Playing shows the source, track title and artist when available. Switching audio off clears the track information and shows **Nothing Playing**.

The red zone starts at 7,500 RPM for GT and 6,400 RPM for EcoBoost. The shift marker is separate. PRNDS, paddles, launch control and active exhaust appear where equipped.

### Assistance, navigation and media

- **Lanes** show gray for tracking, green for lock, pulsing green for a steering request and red for a warning.
- **Adaptive cruise** shows lead distance in seven steps and the selected gap as one to four blue bars.
- **Blind spots** work independently. Ford GT’s compact view flashes amber and gray for alerts.
- **SYNC** can temporarily replace a card with turn guidance. Media shows a matching artist when available.

## Compatibility

PonyPulse is designed for **2018–2023 Mustangs** with Ford’s original digital instrument cluster.

## Installation

**[Open PonyPulse Web](https://mustangflasher.web.app/)** · **[Follow the illustrated installation guide](INSTALLATION.md)** · **[▶ Watch the in-car Android flash](#android-flashing-proof-of-concept)**

We recommend the **wired vLinker FS USB adapter** for flashing your Mustang’s digital cluster with PonyPulse Web.

We’ve tested the flasher on **Windows**, **macOS** and **Android with USB OTG**. Use Chrome or Edge on a computer, or Chrome on Android. Android flashing is experimental. You don’t need FORScan, UCDS, a separate software license or a separate ZIP download for this installation.

> [!WARNING]
> **Flashing and using this firmware is at your own risk.** Do not proceed if you are unsure how to flash the instrument cluster. The author accepts no responsibility for damage or loss resulting from installation or use.
>
> Park the car. Keep the ignition **ON** and the engine **OFF**. Use a 12 V charger to hold the battery **above 12.6 V** throughout programming. An interruption can leave the cluster unusable.

1. Choose **Continue → Sign in → Sign in with Google**. New accounts get the default release automatically.
2. In **Normal** mode, select **Download firmware**. Leave **Full firmware** selected and wait for **5/5 verified**.
3. Plug the **vLinker FS** into the OBD-II port and your device. Close other apps using the adapter. Choose **Connect vLinker FS** and select it in the browser.
4. Check the cluster, voltage and engine status. Within 60 seconds, choose **Review & Flash**. Check the plan, confirm the power requirements, type `FLASH` and select **Start flash**.
5. Keep the tab visible, the device awake and online, and the USB cable connected until **Reboot verified**.

![PonyPulse Web on desktop with Download firmware and Connect vLinker FS side by side](Screens/Web/desktop-02-download.png)

*Desktop demo with a test account. The [desktop walkthrough](INSTALLATION.md) shows each step through the final reboot check. [Android screenshots](INSTALLATION.md#android-screenshots) are available too.*

### Android flashing proof of concept

Filmed inside the Mustang, this 16-second clip shows PonyPulse Web on an Android phone writing the second of five firmware files to the digital instrument cluster (IPC). The clip ends while the transfer is still in progress. Keep power and USB connected until **Reboot verified** appears.

https://github.com/user-attachments/assets/35db3ef5-bc87-4ca3-94c9-234ba11ba3d8

[Download the original MP4 (3.1 MB)](https://github.com/Deathstars/PonyPulse-S550-IPC-Firmware/raw/refs/heads/main/Videos/Android-IPC-flash.mp4)

### Diagnostics and feature requests

Open **Connection → DTCs** without signing in to read or clear supported diagnostic trouble codes, including check-engine codes. Save the report before clearing. Codes can return if the underlying fault remains.

We’re considering **mph ↔ km/h** switching and **260 or 300 km/h** speedometer scales inspired by the Mach 1, Bullitt and Shelby. These would change the display only. They aren’t available in the web flasher yet. [Request a feature](https://github.com/Deathstars/PonyPulse-S550-IPC-Firmware/issues/new) and tell us your model year, trim and what you’d like to change.

[Beta 3c release notes](https://github.com/Deathstars/PonyPulse-S550-IPC-Firmware/releases/tag/beta-3c) · [Archived firmware files](Firmware/) · [SHA-256 checksums](Firmware/SHA256SUMS)

## Speed-limit signs and FORScan

**Traffic Sign Recognition (TSR)** displayed speed limits with **`D2` on a 2018 EcoBoost** and **`D3` on a 2021 GT**. Earlier tests confirmed speed-limit recognition on 2021–2023 Mustangs. We haven’t verified it on 2019–2020 models.

The camera module (**IPMA**) reports the limit and its unit. A [single sign](Screens/Speed-Limit.png) appears beside Road or near the speedometer on other Ford cards. It clears after 3.5 seconds without updates. [Cameras can misread signs](https://www.fordservicecontent.com/Ford_Content/Catalog/owner_information/2025_MustangS650_OM_ENG_version1.pdf#page=250). Follow posted limits.

### IPMA settings for camera recognition

The 2018 EcoBoost and 2021 GT used camera-only recognition in Israel. Both had **Europe / Rest of World** selected and returned `F1F1 = 03`. Check the IPMA part number before comparing settings.

In **FORScan → IPMA Module configuration (AS BUILT format)**, save a backup first. These examples include checksums. Preserve your car’s other fields and verify the readback. Don’t copy complete rows between cars.

#### 2018 EcoBoost · `JR3T-19H406-CF`

With `D3`, the cluster showed no sign. The camera reported 30, 50 and 70 km/h but marked all three limits as outdated. The owner confirmed that speed limits appeared after switching to `D2` in `706-01-01`.

| IPMA row | Before | With `D2` | Setting |
| --- | --- | --- | --- |
| `706-01-01` | `0906 99D3 A933` | **`0906 99D2 A932`** | Camera-only mode, `D3` → `D2` |
| `706-01-02` | `1015 5535 601F` | `1015 5535 601F` | Europe / Rest of World, unchanged |
| `706-02-03` | `0000 0000 0012` | `0000 0000 0012` | Profile preferences unchanged |

The `D2` example includes the calculated checksum (`32`). We don’t have a FORScan readback or CAN log after the change.

#### 2021 GT (US market) · `MR3T-19H406-CE`

| IPMA row | Original | Tested | Setting |
| --- | --- | --- | --- |
| `706-01-01` | `0906 99C9 A929` | `0906 99D3 A933` | Camera-only recognition enabled |
| `706-01-02` | `2075 5535 6493` | `1015 5535 6423` | Europe / Rest of World |
| `706-02-03` | `0000 0800 001A` | `0000 0800 001A` | Profile preferences unchanged |

`D1` leaves recognition off. Overtaking and wrong-way alerts remain unverified.

### IPC settings for transmission and primary speed units

The [firmware-derived FORScan guide](Cluster_Config.Md) covers transmission (`720-03-02`) and primary speed units (`720-04-02`).

## Inside the instrument cluster

The Mustang digital cluster firmware targets a 12-inch LCD at 1920 × 720. A PowerPC companion sends vehicle data over SPI to an [NXP i.MX6Dual](https://www.nxp.com/docs/en/data-sheet/IMX6DQAEC.pdf) running QNX, Kanzi 3.2.12 and Vivante graphics.

## Performance

We tested different combinations of analog dials, digital readouts and graphics. With more than a few live gauges updating at once, animations became choppy and the cluster lagged badly.

We reduced CPU load by combining static artwork, reusing animation frames and skipping updates for unchanged readings. When several samples arrive between frames, the gauges show the latest value. This keeps all ten layouts responsive while preserving the gauges, live data and animations.

## Verification

We checked all 166 firmware blocks and reproduced the **Beta 3c** ZIP byte for byte. In the final QNX simulation, the S650 Track display passed five screen checks. The run completed 116 display updates without warnings or resets.

During development, we tested the same JF and JD files across 40 simulated display starts and all 130 combinations of zero to three gauges. We checked compass spacing across ten layouts and the S650 Track tachometer on both GT and EcoBoost. Some earlier simulations logged diagnostics warnings.

An earlier Beta 2 simulation recorded a display reset near 5,800 RPM on S650 Track. Two repeat runs passed. This still needs a check on a spare cluster.

We road-tested **Beta 3** on a **2021 Mustang GT (manual)** and a **2018 Mustang EcoBoost (automatic)**.
