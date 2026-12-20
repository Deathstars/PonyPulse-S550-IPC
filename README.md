# PonyPulse

PonyPulse is custom firmware for the Mustang S550 digital instrument cluster.

[Download Beta 3](https://github.com/Deathstars/PonyPulse-S550-IPC/releases/tag/beta-3) · [Installation](#installation) · [Watch the demo](Videos/Sprinted%20Beta%203.mp4) · [FORScan](#speed-limit-signs-and-forscan) · [Checksums](Firmware/SHA256SUMS)

![Twin Cowl Wide with three gauges and compact Road](Screens/Twin-Cowl-Wide.png)

![Twin Cowl Road card with a lead car, four following-distance bars and cars in both blind spots](Screens/Speed-Limit.png)

![Twin Cowl Steering Angle card showing −60° with peaks of −94° and +118°](Screens/Twin-Cowl-Steering-Angle.png)

## Features

- Ten layouts with MyColor, animated drive modes and live gauges.
- Steering-wheel cards for vehicle data, shift history, navigation and media.
- Camera speed limits, lane guidance, blind-spot alerts and adaptive cruise displays.

**QNX demos** use simulated inputs. [Acceleration and drive modes](Videos/Acceleration%20and%20drive%20modes.mp4) · [Card tour](Videos/Card%20tour.mp4) · [16 individual clips](Videos/Cards/) · [Chapter times](Videos/Sprinted%20Beta%203.csv)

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

| Twin Cowl header · Quiet | Road card · Quiet |
| :---: | :---: |
| ![Four green exhaust rings in the Twin Cowl header](Screens/Exhaust-Header.png) | ![Four green exhaust tips below the Mustang’s rear bumper](Screens/Exhaust-Tips.png) |

### Cards and steering-wheel controls

Select up to three gauges in **Pony → Gauges → Configure MyGauges**. Open **Show Gauges** and use **Up/Down** to switch cards. [Ford GT](#ford-gt) has its own controls.

| Card | Display |
| --- | --- |
| [Road](Videos/Cards/Road.mp4) | Lanes, lead vehicle, cruise gap, blind spots and turns |
| [MyGauges](Videos/Cards/MyGauges.mp4) | Up to three selected instruments |
| [Steering Angle](Videos/Cards/Steering%20Angle.mp4) | Live angle and left/right peaks |
| [Now Playing](Videos/Cards/Now%20Playing.mp4) | Source, title and artist, including Hebrew text |
| [Shift Recap](Videos/Cards/Shift%20Recap.mp4) | Last four shifts, RPM and difference from the shift marker |
| [MyGauges Memory](Videos/Cards/MyGauges%20Memory.mp4) | Minimum, current and maximum readings |
| [Gauge Detail](Videos/Cards/Gauge%20Detail.mp4) | Up to five numeric readings |
| [Accelerometer](Videos/Cards/Accelerometer.mp4) | G-force with independent reset, where fitted |

Hold **OK for two seconds** on Steering Angle or Memory to reset that card’s peaks. Brief peaks between samples can be missed.

Gauge choices include air/fuel ratio, axle oil temperature, cylinder-head temperature, engine oil pressure and temperature, inlet air temperature, transmission fluid temperature, vacuum/boost, vacuum and voltage.

[Trip 1](Videos/Cards/Trip%201.mp4), [Trip 2](Videos/Cards/Trip%202.mp4) and [Tire Pressure](Videos/Cards/Tire%20Pressure.mp4) use the separate Trip/Fuel menu.

### Battery voltage

The filtered reading displays one decimal without rounding up. **12.59 V** appears as **12.5 V** and **13 V** as **13.0 V**. Invalid readings clear until the signal returns. [Demo](Videos/Cards/Battery%20voltage.mp4)

### Ford GT

![Ford GT with dotted tach and gear display](Screens/Ford-GT.png)

**Down** cycles through [Vacuum](Videos/Cards/Vacuum.mp4) → [Boost](Videos/Cards/Boost.mp4) → [Blank](Videos/Cards/Blank.mp4) → [Road](Videos/Cards/Ford%20GT%20Road.mp4). **Up** reverses the order. GT starts on Vacuum and EcoBoost on Boost.

The red zone starts at 7,500 RPM for GT and 6,400 RPM for EcoBoost. The shift marker is separate. PRNDS, paddles, launch control and active exhaust appear where equipped.

### Assistance, navigation and media

- **Lanes** show gray for tracking, green for lock, pulsing green for a steering request and red for a warning.
- **Adaptive cruise** shows lead distance in seven steps and the selected gap as one to four blue bars.
- **Blind spots** work independently. Ford GT’s compact view flashes amber and gray for alerts.
- **SYNC** can temporarily replace a card with turn guidance. Media shows a matching artist when available.

## Installation

> [!WARNING]
> **Flashing and using this firmware is at your own risk.** Do not proceed if you are unsure how to flash the instrument cluster. The author accepts no responsibility for damage or loss resulting from installation or use.

To flash the cluster, use one of the two setups we tested. Other tools may work, but we haven’t tested them.

| Software | Adapter |
| --- | --- |
| FORScan 2.4 beta | vLinker FS |
| UCDS | UCDS V5 |

Compatibility depends on your original firmware. Keep the [JD application](Firmware/MR3T-14C088-JD.VBF) and [KD graphics](Firmware/MR3T-14C088-KD.VBF) together.

[Five firmware files](Firmware/) · [SHA-256 checksums](Firmware/SHA256SUMS)

## Speed-limit signs and FORScan

**Traffic Sign Recognition (TSR)** for speed limits is confirmed on **2021–2023 Mustangs**. It remains unverified on **2018–2020 models**.

The camera module (**IPMA**) reports the limit and its unit. A [single sign](Screens/Speed-Limit.png) appears beside Road or near the speedometer on other Ford cards. It clears after 3.5 seconds without updates. [Cameras can misread signs](https://www.fordservicecontent.com/Ford_Content/Catalog/owner_information/2025_MustangS650_OM_ENG_version1.pdf#page=250). Follow posted limits.

### IPMA settings for camera recognition

The owner confirmed camera-only recognition on a US-market 2021 GT with the **Europe** region, camera `F1F1 = 03` and the corrected R16 test build.

**FORScan → IPMA Module configuration (AS BUILT format)**. Back up the original data. These rows include checksums and apply to the tested GT only. Preserve other fields and verify readback.

| IPMA row | Original | Tested | Setting |
| --- | --- | --- | --- |
| `706-01-01` | `0906 99C9 A929` | `0906 99D3 A933` | Camera-only recognition enabled |
| `706-01-02` | `2075 5535 6493` | `1015 5535 6423` | Europe / Rest of World |
| `706-02-03` | `0000 0800 001A` | `0000 0800 001A` | Profile preferences unchanged |

`D1` leaves recognition off. Overtaking and wrong-way alerts remain unverified.

### IPC settings for transmission and primary speed units

The [firmware-derived FORScan guide](Cluster_Config.Md) covers transmission (`720-03-02`) and primary speed units (`720-04-02`). Changing the speedometer unit alone does not enable sign recognition.

## Inside the instrument cluster

The 2021 Mach 1 firmware targets a [12-inch LCD](https://media.ford.com/content/dam/fordmedia/North%20America/US/product/2018/mustang/18-mustang.pdf#page=2) at 1920 × 720. A PowerPC companion sends vehicle data over SPI to an [NXP i.MX6Dual](https://www.nxp.com/docs/en/data-sheet/IMX6DQAEC.pdf) running QNX, Kanzi 3.2.12 and Vivante graphics.

The emulator uses one Cortex-A9 core and **512 MiB RAM**, including an 80 MiB graphics pool. Vehicle RAM and clock speeds remain unmeasured.

## Performance

We tested different combinations of analog dials, digital readouts and graphics. With more than a few live gauges updating at once, animations became choppy and the cluster lagged badly.

We reduced CPU load by combining static artwork, reusing animation frames and skipping updates for unchanged readings. When several samples arrive between frames, the gauges show the latest value. This keeps all ten layouts responsive while preserving the gauges, live data and animations.

[QNX replay measurements](Evidence/Replay%20timing.csv)

## Verification

**Road tests.** The owner tested Beta 3 on a **2021 Mustang GT (manual)** and a **2018 Mustang EcoBoost (automatic)**.

**Simulation.** Five [QNX sessions](Evidence/Health.csv) completed 267 checkpoints without resets. Diagnostic and thread warnings remain unresolved.

Two additional simulations reset when the graphics emulator stopped drawing during turn guidance over the accelerometer. That specific combination remains unverified in the car.
