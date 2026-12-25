# Flash your S550 digital cluster with PonyPulse Web

<h1 align="center"><a href="https://mustangflasher.web.app/">👉 Open the PonyPulse Web flasher</a></h1>

[Check compatibility](README.md#compatibility) · [In-car Android video](#in-car-android-video) · [Trouble codes](#read-or-clear-trouble-codes) · [Interrupted flash](#if-programming-stops)

For **2018–2023 Mustangs with Ford’s original digital cluster**, the current PonyPulse beta installs entirely in your browser. You don’t need to install a flashing program, buy a software license or unpack a ZIP. PonyPulse downloads and verifies the five matching files for you.

> [!WARNING]
> Flash at your own risk. Programming erases and rewrites the instrument cluster (IPC). Losing power or disconnecting USB can leave it unusable. If you’re unsure how to recover a cluster, get help before starting.

## Before you start

- **Vehicle** — Park safely. Connect a 12 V battery charger that can maintain **above 12.6 V** throughout the flash. Turn the ignition **ON** and leave the engine **OFF**.
- **Adapter** — We recommend the **wired vLinker FS USB adapter**. Close FORScan, Torque and any other app that might be using it.
- **Windows or macOS** — Open Chrome or Edge, plug your laptop into power and disable sleep.
- **Android with USB OTG** — Use Chrome with a fully charged phone. Turn off battery saver, keep Chrome visible and leave the phone unlocked. **Android flashing is experimental.**
- **Internet** — Stay online. Allow enough time for the estimate shown after the download.

*These screenshots show the real web interface with a test account, simulated vLinker FS, cluster and firmware. “Demo,” file sizes and transfer times are examples. Use the version and estimate on your own screen. On Windows and macOS, Firmware is on the left and Connection is on the right. Click any screenshot to enlarge it. [Using Android? See the phone screens.](#android-screenshots)*

## Sign in and download the firmware

1. Open [PonyPulse Web](https://mustangflasher.web.app/), read the warnings and select **Continue → Sign in → Sign in with Google**. Your first sign-in creates your account and assigns the default release automatically.
2. Leave **Normal** selected. Open **Firmware**, check the version next to the heading and choose **Download firmware**. The first download is about 52 MB.
3. Wait for **5/5 verified**. Keep **Full firmware** selected. If any file fails verification, stop here.

| Sign in with Google | Download firmware |
| :---: | :---: |
| ![Desktop account dialog for a new Google user](Screens/Web/desktop-01-sign-in.png) | ![Desktop Normal mode and Download firmware button](Screens/Web/desktop-02-download.png) |

## Connect the vLinker FS and review the plan

4. Plug the vLinker FS into the car’s OBD-II port and your computer or phone. Open **Connection → Connect vLinker FS**. Choose the adapter’s FTDI USB serial port on desktop or allow Chrome to use the vLinker FS over USB on Android.
5. Look for **Cluster identified** and **Ready to flash**. Check the cluster details, **3 Mbps**, **Engine OFF (0 RPM)** and **above 12.6 V**. The gauge picture is a reference image. Use the readings below it.
6. Choose **Review & Flash** within 60 seconds of identification. If the check expires, reconnect. Review the version, all five files and the target cluster. Only when the power and connection requirements are met, tick the box, type `FLASH` and select **Start flash**.

| Verify all five files | Check the vLinker FS connection |
| :---: | :---: |
| ![Desktop full package with 5/5 verified and Connect vLinker FS](Screens/Web/desktop-03-verified.png) | ![Desktop showing Cluster identified, 3 Mbps, 13.1 V, 0 RPM and Review & Flash](Screens/Web/desktop-04-connected.png) |

## Wait for the cluster to reboot

| Confirm the flash plan | Monitor the transfer |
| :---: | :---: |
| ![Desktop confirmation with FLASH entered and Start flash enabled](Screens/Web/desktop-05-review.png) | ![Desktop programming progress, active file and verified blocks](Screens/Web/desktop-06-flashing.png) |

7. Keep the tab in front and the screen awake. Stay online. Leave the ignition on, engine off, charger connected and USB cable in place.
8. **Wait for Reboot verified**, even after the transfer reaches 100%. Use **Export report** to save a copy. On Android, PonyPulse removes the downloaded files after a verified reboot.
9. Choose **Done** or open **Read & Clear Post-Flash DTCs** to check for codes. Opening the panel doesn’t clear anything.

| Wait for Reboot verified | Optional diagnostics |
| :---: | :---: |
| ![Desktop Flash complete with Reboot verified and report export](Screens/Web/desktop-07-complete.png) | ![Desktop diagnostics with separate read and clear controls](Screens/Web/desktop-08-diagnostics.png) |

## Read or clear trouble codes

You can use **Connection → DTCs** without signing in or flashing. **Read DTCs** scans supported modules for diagnostic trouble codes, including codes behind the check-engine light. Save the results with **Export JSON** before clearing. Check reports for your VIN before sharing.

Use **Clear all DTCs** only when you intend to clear supported codes across modules. Follow any confirmation prompt and check the new scan. Clearing a code doesn’t fix the fault. [Permanent emissions codes](https://www.bar.ca.gov/arsc/newsletters/newsletter/fall-2019/permanent-diagnostic-trouble-codes) clear only after the vehicle verifies the repair.

## If programming stops

If you see **Flash unconfirmed**, keep 12 V power connected and export the report. Programming won’t resume automatically. Follow the on-screen **Recovery** instructions for an interrupted flash. Recovery uses the full five-file package and requires a fresh connection check. If you’re unsure of the cluster’s state, [ask for help](https://github.com/Deathstars/PonyPulse-S550-IPC-Firmware/issues/new) before trying again.

## In-car Android video

Filmed inside the Mustang, this 16-second clip shows PonyPulse Web on an Android phone writing the second of five firmware files to the digital instrument cluster (IPC). The clip ends while the transfer is still in progress. Keep power and USB connected until **Reboot verified** appears.

https://github.com/user-attachments/assets/35db3ef5-bc87-4ca3-94c9-234ba11ba3d8

[Download the original MP4 (3.1 MB)](https://github.com/Deathstars/PonyPulse-S550-IPC-Firmware/raw/refs/heads/main/Videos/Android-IPC-flash.mp4)

## Android screenshots

On Android with USB OTG, use Chrome and switch between the **Firmware** and **Connection** tabs. Leave the phone unlocked and Chrome visible throughout. Android flashing is experimental.

<details>
<summary>Show the same steps on Android</summary>

| 1 · Sign in | 2 · Download firmware | 3 · Verify all five files |
| :---: | :---: | :---: |
| ![Google sign-in prompt for a new account](Screens/Web/01-sign-in.png) | ![Download firmware button in Normal mode](Screens/Web/02-download.png) | ![Full firmware selected with 5/5 verified](Screens/Web/03-verified.png) |

| 4 · Connect the adapter | 5 · Check the readings | 6 · Confirm the plan |
| :---: | :---: | :---: |
| ![Connection tab with Connect vLinker FS](Screens/Web/04-connect.png) | ![Simulated cluster identified at 3 Mbps, 13.1 V and 0 RPM](Screens/Web/05-ready.png) | ![Normal flash plan with the acknowledgement, FLASH and Start flash](Screens/Web/06-review.png) |

| 7 · Programming | 8 · Reboot verified | 9 · Optional diagnostics |
| :---: | :---: | :---: |
| ![Transfer progress with the screen awake](Screens/Web/07-flashing.png) | ![Successful simulated reboot and Export report button](Screens/Web/08-complete.png) | ![Read DTCs and Clear all DTCs are separate actions](Screens/Web/09-diagnostics.png) |

</details>

[Back to the README](README.md) · [Open PonyPulse Web](https://mustangflasher.web.app/)
