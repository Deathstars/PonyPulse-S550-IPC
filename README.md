# PonyPulse · Mustang S550 digital instrument cluster

**PonyPulse** is custom firmware for the Mustang S550 digital instrument cluster. Choose a layout, select the gauges you want to see and switch between live readings, navigation and media from the steering wheel.

[Download Beta 3](https://github.com/Deathstars/PonyPulse-S550-IPC/releases/tag/beta-3) · [Five firmware files](Firmware/) · [Watch the full demo](Videos/Sprinted%20Beta%203.mp4) · [Card clips](Videos/Cards/) · [FORScan and speed signs](#speed-limit-signs-and-forscan) · [Cluster configuration](Cluster_Config.Md) · [Checksums](Firmware/SHA256SUMS)

![Twin Cowl Wide showing RPM, third gear, digital speed, three live gauges and the road inset](Screens/Twin-Cowl-Wide.png)

## Features

- **[Ten instrument layouts](#choosing-a-layout)** range from Ford’s original Normal, Sport and Track views to Twin Cowl Wide, Fox Body and Ford GT.
- **[Drive modes and MyColor](#drive-modes-and-mycolor)** bring animated mode selectors, colored gauge sweeps and custom trim colors to supported layouts.
- **[MyGauges and steering-wheel cards](#cards-and-steering-wheel-controls)** let you choose up to three live gauges, track minimum and maximum readings, check steering angle and review your last four shifts.
- **[Road and navigation](#assistance-navigation-and-media)** show lane status, following distance, blind-spot alerts, [speed-limit signs](#speed-limit-signs-and-forscan) and turn directions when the vehicle supplies them.
- **[Now Playing](Videos/Cards/Now%20Playing.mp4)** shows the audio source, song title and matching artist, with support for English and Hebrew titles.
- **[Battery voltage](#battery-voltage)** shows live readings to one decimal place across the cluster, including the gauges, detail pages and MyGauges Memory.

## Watch the cluster

The **1 min 59 s** video shows the cluster running in QNX with simulated vehicle inputs. The first six chapters cover acceleration and drive modes. The remaining 16 are also available as individual clips.

| Video | What to look for |
| --- | --- |
| [Complete demonstration](Videos/Sprinted%20Beta%203.mp4) · [Chapter times](Videos/Sprinted%20Beta%203.csv) | Acceleration, then the mode selectors, then the cards. Use the chapter list in a compatible player to jump to any view. |
| [Acceleration and drive modes](Videos/Acceleration%20and%20drive%20modes.mp4) | Twin Cowl Wide, Fox Body and Ford GT follow the same 12–154 km/h ramp. Watch the RPM drop at each shift from first to fourth and the speed continue to climb. Each selector then steps through seven modes. |
| [Card tour](Videos/Card%20tour.mp4) · [Individual clips](Videos/Cards/) | The standard gauge pages, the four Ford GT positions, battery signal loss and recovery, both trip computers and tire pressure. |

The native 1920 × 720 instrument panel sits inside a 1080p frame. Titles and the progress line are outside the display. Playback uses presentation order with brief holds and slower card sequences for readability. The videos are silent. Timing in the edit does not measure vehicle acceleration, display latency or frame rate in a car. Some synthetic fields, including trip totals and the other Gauge Detail rows, stay at zero.

## Choosing a layout

Open **Pony → Cluster Appearance**. Highlight a row and press **OK** to apply it. Twin Cowl and Twin Cowl Wide have separate saved choices. The appearance sets the instrument design. The car's drive-mode control selects the driving mode.

| Layout | Instrument design | Preview |
| --- | --- | --- |
| Ford Normal | Two round instruments with a central information page, gear in the tach and digital speed in the speedometer. | [View](Screens/Ford-Normal.png) |
| Ford Sport | A sweeping tach across the left and top, round speedometer at right, gear and gauges below the arc. | [View](Screens/Ford-Sport.png) |
| Ford Track | Horizontal RPM bar above large, separate speed and gear readouts. | [View](Screens/Ford-Track.png) |
| Twin Cowl | Left tach with digital RPM and gear, center cards and a right speedometer with compact Road. | [View](Screens/Twin-Cowl.png) |
| Twin Cowl Wide | Deeper illuminated sweeps around both dials, with the same center cards and traffic position. | [View](Screens/Twin-Cowl-Wide.png) |
| Fox Body | Heritage round instruments with large speed digits, circular assistance view and a central drive-mode dial. | [View](Screens/Fox-Body.png) |
| S650 Track | Wide racing tach across the top, speed and gear in the middle, compact Road and a separate gauge panel. | [View](Screens/S650-Track.png) |
| Afterglow | Angled center panel for speed and gear, three instruments on the left and a rising RPM scale on the right. | [View](Screens/Afterglow.png) |
| Red Sector | Round left tach, red accents, center speed with traffic below it and right-side gauges. | [View](Screens/Red-Sector.png) |
| Ford GT | Rising dotted tachometer, prominent gear, speed and RPM, live readings and a dedicated four-position card area. | [View](Screens/Ford-GT.png) |

These simulator previews illustrate the layouts. Available features depend on the vehicle, its configuration and the data it supplies.

### Drive modes and MyColor

The demonstration cycles through **Normal, Sport, Sport+, Track, Drag Strip, Snow/Wet and MyMode**. The vehicle determines which choices are available.

| Selector | Behavior |
| --- | --- |
| [Twin Cowl and Twin Cowl Wide](Screens/Cowl-Track.png) | A chrome pony gallops above sliding mode symbols. Each change restarts a 24-pose, 480 ms stride. |
| [Fox Body](Screens/Fox-Track.png) | Symbols rotate through the center dial inside a MyColor Secondary ring. |
| [Ford GT](Screens/GT-Track.png) | A rolling letter selector expands to show the focused mode. A rapid second input during opening can produce a brief jump. |

Both Cowls and Fox Body temporarily give the center page to the selector. Guidance stays above it and Road can shrink to a compact view. Closing the selector brings the selected page back. Other appearances retain their own Ford presentation.

**MyColor** changes the primary sweep or glow and secondary trim where supported. Twin Cowl uses both colors, Fox retains its heritage dial artwork, and Ford GT uses Primary for the active tach outline, mode surround and pressure sweep. The white pointer, redline and warning colors remain independent.

## Cards and steering-wheel controls

In **Pony → Gauges → Configure MyGauges**, select up to three instruments. Open **Show Gauges** and use **Down** to move through the available cards. **Up** goes the other way. The nine layouts outside Ford GT share this group. Navigation can temporarily take priority.

| Card | What it does |
| --- | --- |
| [Road](Videos/Cards/Road.mp4) | Combines the blue Mustang, lane status, following traffic, gap setting, blind spots, speed limit and turn guidance. |
| [MyGauges](Videos/Cards/MyGauges.mp4) | Presents the selected instruments in Ford order. With no choices it shows the configuration path. |
| [Steering Angle](Videos/Cards/Steering%20Angle.mp4) | Shows signed steering angle and the furthest movement on each side. Hold **OK** for two seconds to clear both peaks and keep the live reading. |
| [Now Playing](Videos/Cards/Now%20Playing.mp4) | Shows the current source, track title and matching artist. The source and disc follow MyColor Secondary. |
| [Shift Recap](Videos/Cards/Shift%20Recap.mp4) | Lists the four most recent gear changes, newest first, including RPM and the difference from the shift marker active at the time. |
| [MyGauges Memory](Videos/Cards/MyGauges%20Memory.mp4) | Tracks Min, Now and Max for the selected instruments. Hold **OK** for two seconds to restart each range at its current valid sample. |
| [Gauge Detail](Videos/Cards/Gauge%20Detail.mp4) | Shows up to five numeric readings, including the live voltage when configured. The list makes room for early guidance. |
| [Accelerometer](Videos/Cards/Accelerometer.mp4) | Displays the factory G-force view where fitted. Its reset is independent of Steering Angle and Memory. |

Releasing **OK** early or scrolling off the page cancels a reset. Memory waits for a valid reading if a sensor is unavailable. The recorder sees samples sent to the display and can miss brief peaks. Fast numerical updates use the existing 250 ms refresh path.

**Instrument choices** include air/fuel ratio, axle oil temperature, cylinder-head temperature, engine oil pressure, engine oil temperature, inlet air temperature, transmission fluid temperature, combined vacuum/boost, vacuum and battery voltage. Equipment controls availability. Metric and imperial displays use the cluster's existing unit selection.

**Other information pages** include [Trip 1](Videos/Cards/Trip%201.mp4), [Trip 2](Videos/Cards/Trip%202.mp4) and [Tire Pressure](Videos/Cards/Tire%20Pressure.mp4). The two trip computers keep independent consumption, distance and time statistics. Tire pressure uses four wheel readings. These pages keep their Ford controls and sit outside the Show Gauges cycle.

### Battery voltage

PonyPulse displays the filtered gauge reading to one decimal place without rounding up. For example, **12.59 V** appears as **12.5 V** and **13 V** appears as **13.0 V**. The header, dial, detail pages, Ford GT and MyGauges Memory all use the same rule. The number clears when the signal is unavailable or outside the valid range and returns with the next valid reading.

The gauge uses an 8–18 V scale with 100 counts per volt. For counts 1 through 999, the value in tenths is `80 + floor(count / 10)`. Accuracy depends on the vehicle's sensor and filtering. The display reads the existing signal without affecting charging, battery management or warning thresholds.

[Watch the signal disappear and recover](Videos/Cards/Battery%20voltage.mp4) · [Inspect all voltage cases](Evidence/Voltage.csv)

### Ford GT

![Ford GT with its dotted tach, large gear display, speed and gauge column](Screens/Ford-GT.png)

**Down** cycles through **Vacuum → Boost → Blank → Road**. **Up** reverses the order. A GT starts on Vacuum and an EcoBoost starts on Boost. The choice survives switching layouts during the same display session.

| Position | Behavior |
| --- | --- |
| [Vacuum](Videos/Cards/Vacuum.mp4) | Standalone vacuum gauge with compact traffic indications. |
| [Boost](Videos/Cards/Boost.mp4) | Combined vacuum and positive pressure on a shared dial. The replay supplies synthetic pressure to demonstrate the full sweep. |
| [Blank](Videos/Cards/Blank.mp4) | Clears the pressure instrument and keeps the compact traffic display when active. |
| [Road](Videos/Cards/Ford%20GT%20Road.mp4) | Replaces the pressure dial with the larger assistance view. The compact copy disappears. |

- The dotted tach has a MyColor outline, white marker and red dotted limit zone. The GT artwork starts red at 7,500 RPM and EcoBoost at 6,400 RPM. The configurable performance shift indicator stays separate. These are display markings.
- Speed, gear and RPM share the face with the track title, outside temperature, cylinder-head temperature and three configured readings. The Pony menu keeps speed, units and the live gauge column visible.
- The lower area carries fuel, coolant, odometer, distance to empty and, on automatics, PRNDS. Paddle prompts use the Ford animation. Frost, launch control and its RPM setting, steering, cruise and active exhaust follow the vehicle's status and equipment. The four exhaust rings distinguish Quiet, Normal, Sport and Track where active exhaust is fitted.

### Assistance, navigation and media

| Input | Display response |
| --- | --- |
| Lane assistance | Each side follows its own status. Gray indicates active tracking, green a locked lane, pulsing green a steering request and red a warning. |
| Lead vehicle and adaptive cruise | Seven distance bands move and scale the lead car. The driver's selected interval uses one to four blue bars. These inputs can change independently. Regular cruise, set speed and cancellation retain their own indicators. |
| Blind spots | The two sides operate independently. In the compact Ford GT view a detected vehicle is gray. An alert alternates amber and gray every 250 ms, with waves pointing outward from the Mustang. The compact view yields to BRAKE and full Road. |
| Speed limit | A single live camera sign follows the Road card. See [placement and camera settings](#speed-limit-signs-and-forscan) below. |
| SYNC guidance | Early prompts leave space for the selected card. An imminent turn can temporarily take over the page and hold wheel navigation. The selected view resumes when the prompt clears. |
| Media | The presenter matches title and artist from Bluetooth, USB or the matching Control Mirror pair, then checks the second SYNC text field. An early pair can wait up to 1.5 seconds for a matching title. Title changes and source changes clear stale matches. English and Hebrew titles are supported. |

**Nothing Playing** means the audio source is off. **No track info** means there is an active source without a title. A title-only source cannot supply an artist. A paused song can retain its title. Live Android Auto metadata still needs a dedicated vehicle check.

## Speed-limit signs and FORScan

The forward camera module (**IPMA**, address `706`) recognizes signs. The instrument cluster (**IPC**, address `720`) displays the reported limit and its unit. Changing the speedometer unit alone does not enable sign recognition.

![A single 90 km/h speed-limit sign on the right shoulder of the Twin Cowl Road card](Screens/Speed-Limit.png)

**Where to look.** Road puts one sign to the right of the blue Mustang. Compact views use a smaller sign. The original Ford Normal, Sport and Track views place a current camera limit near the speedometer on other cards, adapting to lane indications and secondary speed. The sign carries its own km/h or mph label. It clears when withdrawn or after 3.5 seconds without a fresh report. Native map fallback still needs a hardware check. Follow posted signs. A camera can miss or misread a sign, as [Ford explains in its recognition guidance](https://www.fordservicecontent.com/Ford_Content/Catalog/owner_information/2025_MustangS650_OM_ENG_version1.pdf#page=250).

### IPMA settings for camera recognition

The owner confirmed camera-only speed-limit recognition on a US-market **2021 Mustang GT** with the IPMA region set to **Europe**. The 2 December 2026 road test used the corrected R16 cluster and the settings below. The camera reported `F1F1 = 03` and already supported European circular signs. The car kept its US SYNC 3 maps, camera firmware and original IPC region, menu and chime configuration.

Use **FORScan → IPMA Module configuration (AS BUILT format)** to read the camera configuration. Store a backup before editing. This is a record of one vehicle's complete rows, including checksums. Match the camera, original fields and region to the vehicle before applying any change. Do not copy the entire rows across vehicles. Verify the saved rows by reading them back.

| IPMA row | Original GT | Working GT | Effect |
| --- | --- | --- | --- |
| `706-01-01` | `0906 99C9 A929` | **`0906 99D3 A933`** | Selects camera-only operation and enables speed-limit information (SLIF). |
| `706-01-02` | `2075 5535 6493` | **`1015 5535 6423`** | Sets the IPMA region to **Europe** and the country field to **Rest of World**. |
| `706-02-03` | `0000 0800 001A` | `0000 0800 001A` | Unchanged. No extra vehicle or personal-profile setting was required in that test. |

The intermediate `0906 99D1 A931` selected camera-only mode while leaving recognition disabled. The final `D3` selection enabled ordinary speed-limit reporting. The separate `D2` overtaking experiment and wrong-way settings have no confirmed road result in this configuration. The table makes no compatibility claim for other markets, cameras or the 2018 EcoBoost.

### IPC settings for transmission and primary speed units

**These settings were traced directly inside the Beta 3 firmware.** The JF companion reads the As-Built values and sends the resulting settings to the JD display application. The [full Cluster_Config.Md reference](Cluster_Config.Md) records the lookup entries, diagnostic blocks, internal messages and display variables.

Open **FORScan → IPC Module configuration (AS BUILT format)** and save the original data. Count data bytes from the left, starting at one. Bit zero is the least significant bit. Change only the indicated bit, preserve the other fields, and validate the row checksum and readback. The last byte of each row is its checksum.

| IPC row | Data byte and mask | Bit clear | Bit set | Example data byte |
| --- | --- | --- | --- | --- |
| `720-03-02` | First byte, bit 1, `0x02` | Automatic | Manual | `D8` for automatic or `DA` for manual |
| `720-04-02` | Third byte, bit 7, `0x80` | MPH | km/h | `12` for MPH or `92` for km/h |

The transmission field tells the cluster which gearbox is installed. It does not change the physical transmission or its programming. The unit field selects the factory speedometer calibration and primary digital speed unit. The secondary readout uses the opposite unit. The full-scale range has a separate setting.

The saved manual GT rows were `DA18 001E` and `5553 9267`. Both checksums validate. The automatic and MPH alternatives come from code inspection. No settings were written as part of this review.

## Inside the instrument cluster

The project targets the S550 digital IPC in the **2021 Mach 1 firmware family**. Ford describes the optional [12-inch LCD cluster](https://media.ford.com/content/dam/fordmedia/North%20America/US/product/2018/mustang/18-mustang.pdf#page=2). The board details below come from the project firmware, boot output and lab traces. The exact board revision, fitted RAM, clock rates and memory part numbers in the two road-tested cars have not been measured.

| Part | Role and evidence |
| --- | --- |
| Vehicle companion | The PowerPC-side firmware handles vehicle data. The QNX gateway exchanges framed messages with the companion over the i.MX6 ECSPI3 interface. The simulator injects synthetic vehicle, menu and sensor data into that path. |
| Application processor | The QNX startup targets the NXP i.MX6Dual family with ARM Cortex-A9 cores. [NXP's automotive data sheet](https://www.nxp.com/docs/en/data-sheet/IMX6DQAEC.pdf) describes the processor family. The project's normal replay exposes a single core to the guest. |
| Software | QNX runs the vehicle gateway, diagnostic and power services and the native display application. The Kanzi bundle identifies version 3.2.12 and supplies the scenes, instrument bindings, textures, fonts and animations. |
| Graphics and panel | The application renders through the Vivante graphics stack. The lab models a GC2000-class engine. QNX Screen, WFD and the i.MX6 image processing unit handle presentation to the 1920 × 720 panel. The bezel restricts usable space at the top and both edges. |
| RAM | The standard lab guest has **512 MiB**. Its Vivante driver maps an **80 MiB** graphics pool. Both figures describe the test configuration. The graphics pool should not be added to the RAM total. |

### Why responsiveness took work

The Cortex-A9 has little spare CPU time when the cluster redraws several instruments, reshapes moving text, changes pages and processes new vehicle data together. A burst of work can skip visible intermediate readings or delay health reports. In early experiments, repeated missed reports triggered watchdog resets.

The display also has a tight memory budget. A single 32-bit 1920 × 720 surface takes **5.27 MiB**. Three such surfaces use **15.82 MiB** before decoded art, glyph caches, temporary transition images, scene objects and other processes. Earlier warm-start experiments sometimes left only **14–15 MiB** free in the 512 MiB guest. Those historical observations do not establish the cause of every reset.

An earlier GT19C replay illustrates the cost of drawing more information. With guidance off, Ford GT Blank averaged **54.1 draws and 10.13 ms of display CPU** per update. Ford GT Road averaged **64.1 draws and 10.30 ms**. These measurements describe that emulator comparison. The [Beta 3 replay table](Evidence/Replay%20timing.csv) records draw counts and host elapsed time for this release. Host time includes emulation overhead.

The three Beta 3 acceleration runs used the same 166 presentations per layout. Fox Body averaged **58.64 draws** per presentation, Twin Cowl Wide **66.36** and Ford GT **66.77**. A draw count measures the amount of rendering submitted. It cannot establish the percentage of CPU time used in a car.

PonyPulse limits repeated work by combining static trim with existing artwork, reusing animation poses and sharing instruments between pages. The display publishes the latest samples on its UI thread. The compact and full Road views take turns. Live battery voltage reuses an existing signal slot and requires no additional timer or resource IDs.

## Firmware and verification

### Vehicle testing

The owner road-tested **GT22T**, an internal development build, in a **2021 Mustang GT with a manual transmission** and a **2018 Mustang EcoBoost with an automatic**. They reported a highly responsive, stable cluster and very good overall functionality in both cars.

**Beta 3 has been checked offline.** The live voltage display still needs an in-car comparison with a matching diagnostic reading.

### Firmware files

The package contains five files with their original Ford part identifiers. Keep the JD application and KD graphics together. Compared with the internal build used for vehicle testing, the unpacked display application is 32 bytes larger and the scene is 8,368 bytes larger.

| Firmware | Comparison with the road-test build |
| --- | --- |
| [MR3T-14C088-JD.VBF](Firmware/MR3T-14C088-JD.VBF) | Display application. One of 59 blocks changed at `0x30000000`. |
| [MR3T-14C088-KD.VBF](Firmware/MR3T-14C088-KD.VBF) | Graphics and voltage text bindings. One of 85 blocks changed at `0x30000000`. |
| [JR3T-14C025-JA.vbf](Firmware/JR3T-14C025-JA.vbf) | Identical. |
| [MR3T-14C026-JF.VBF](Firmware/MR3T-14C026-JF.VBF) | Identical. |
| [MR3T-14C026-KD.VBF](Firmware/MR3T-14C026-KD.VBF) | Identical. |

[Internal build comparison](GT22T%20to%20Beta%203.csv) · [SHA256SUMS](Firmware/SHA256SUMS) · [QNX session health](Evidence/Health.csv)

The complete **Beta 3.zip** has SHA-256 `d2a2cf8a3b7fab872c96d2034e4557ba54caa80f1699a0524474d8527840475d`. Its five payloads match the individual VBFs. All 166 original block addresses and both changed QNX image checksums were verified. A clean rebuild from staged inputs reproduced the same ZIP.

| Offline check | Result |
| --- | --- |
| Compiled voltage expressions | 8,024 checks across eight output paths, covering 999 valid values and four unavailable or clamped inputs per path. |
| ARM application | 245 display checks across ten layouts and eight media checks passed. |
| Display logic | 1,728 selector, 13,824 Road, 3,456 information-page and 147 blind-spot checks passed. |
| Completed QNX replays | Five completed sessions, 267 checkpoints and 2,094 monitored panels. Each started once, with no resets, fatal errors, missing service reports or unexpected dimming in those sessions. |

The completed sessions logged eight diagnostic status warnings, eight invalid thread-ID warnings and one glyph-cache recycle. Ford GT recorded four of each warning during guidance. Twin Cowl recorded four thread warnings during Gauge Detail and two diagnostic warnings with the turn prompt. Ford Normal recorded two diagnostic warnings during Trip 1 guidance. Fox Body and Twin Cowl Wide recorded none. The warning causes remain open.

**Open test case.** Two additional Twin Cowl runs ended in guest watchdog resets when an early navigation prompt appeared over the accelerometer. The host graphics emulator stopped drawing. It rejected a 16 × 36 pixel fill per pipe on the first run. A repeat verified both fills, then encountered an unsupported render target. These runs leave that combination unresolved on hardware. The clip shows the accelerometer on its own. Gauge Detail and Road demonstrate navigation separately. The firmware and watchdog stayed unchanged. The health CSV lists completed replays only.

The firmware is tied to this project's base images. Vehicle compatibility and hardware programming are outside these offline results. Before treating Beta 3 as road-tested, check the live voltage against diagnostic data, page changes, sleep and wake, and warning priority on matching hardware.
