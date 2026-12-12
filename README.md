# 🔭 OpenSLAM
### DIY Architectural & Surveying LiDAR SLAM Scanner

> Compact open-source 3D scanner for **architectural and surveying work** built with **Livox Mid-360** and **NanoPi Zero 2**.
> Scan any space and get a full 3D point cloud — built with the free in-house **[A2 mapper](https://github.com/Werdna0107/A2-slam)**,
> with Share Studio kept as a fallback.

<img src="images/hero.png" width="100%"/>

📣 **Questions & support → [Telegram @a2blog](https://t.me/a2blog)**

---

## 📋 Table of Contents
- [What's New](#-whats-new)
- [What is this?](#-what-is-this)
- [Components](#-components)
- [3D Printed Parts](#-3d-printed-parts)
- [Assembly](#-assembly)
- [Software & Setup](#-software--setup)
- [How Scanning Works](#-how-scanning-works)
- [Panorama Color & Tours](#-panorama-color--tours)
- [Previous Version](#-previous-versions)
- [Roadmap](#️-roadmap)

---

## 🆕 What's New

- **New hardware revision.** Redesigned printed parts, V-mount battery and updated assembly instructions. Example component links and point clouds are included below.

- **Own SLAM engine is released: [A2 mapper](https://github.com/Werdna0107/A2-slam).** The point cloud is now built in-house, with no third-party software in the chain. The free **A2 mapper** for Windows and Android reads the scanner's `.bin` recordings directly and writes a `.las` point cloud plus a trajectory. It can also pull the trajectory onto surveyed **control points** (GCP / RTK) and output the cloud in their coordinates. Share Studio stays supported as a **fallback** route (see [Software & Setup](#-software--setup)).
- **Storage: eMMC → microSD.** The board no longer needs a special eMMC-equipped NanoPi. Any regular NanoPi Zero 2 works — scans are written to a plain microSD card (**64GB+, U3/V30 or faster**). Cheaper board, easier to source, and the card itself is now a swappable, off-the-shelf part.
- **App rewritten.** The Monitor screen now draws a **live point cloud + trajectory in plan view** while you walk, shows scanning-quality metrics, and — the thing everyone actually wants to know in the field — **how much recording time is left**, in hours and minutes, based on free space. Files got multi-select copy/delete. Settings got lidar model switching, setting the board's clock from your phone, and updating the scanner's onboard software right from the app (see below).
- **Converter takes a whole folder now.** `A2 Bin to ShareStudio.exe` accepts **multiple `.bin` files at once**, and can now trim **both the start and the end** of a recording (previously only the start).
- **Remote setup got its own tool.** If you go with Option A (contact us for setup), we now flash and configure your SD card in a **remote session with a dedicated installer** — faster and more consistent than manual steps over chat.
- **Panorama integration is done.** Insta360 camera support is complete and working well — point clouds get their real color, and full panoramic tours build cleanly. Demo: **[tour.a2-lab.ru/dtyevqr7nd7a](https://tour.a2-lab.ru/dtyevqr7nd7a/)**. A separate repo update is coming for Insta360-based **E57 panorama generation**, in addition to point-cloud coloring — see [Panorama Color & Tours](#-panorama-color--tours).

Older hardware (eMMC board) and the previous app/converter are **not deleted** — see [Previous Version](#-previous-versions).

---

## 💡 What is this?

A handheld SLAM scanner designed for **architects, surveyors, and construction professionals** — capture spatial datasets and build point clouds from them with the free **[A2 mapper](https://github.com/Werdna0107/A2-slam)**. **Share Studio** remains available as a fallback processing route.

The scanner is **open hardware**: source the components, 3D-print the parts, and assemble it yourself. For software, you can either handle the dataset conversion workflow on your own or contact us for setup and support.

---

## 📦 Components

The product links below are **examples** to show what to look for. Choose the seller yourself and check the specifications before ordering.

<img src="images/components-main.png" width="100%"/>

<img src="images/components-small.png" width="100%"/>

| Part | Specification / notes | Example |
|------|-----------------------|---------|
| **LiDAR** | Livox Mid-360 or Mid-360S | [Example](https://ali.click/hn7ft1a) |
| **LiDAR cable** | 20 cm | [Example](https://ali.click/ei7ft1a) |
| **NanoPi Zero 2 (plate)** | 2 GB RAM, without eMMC | [Example](https://ali.click/rzleu1z) |
| **Battery** |  | [Example](https://ali.click/g67ft1f) |
| **USB-C cable** | At least one right-angle connector; the other may be straight or right-angle. Prefer 25 cm; maximum 50 cm. | [Example](https://ali.click/ms8ft1c) |
| **Fixator** |  | [Example](https://ali.click/9oleu1q) |
| **V-mount** |  | [Example](https://ali.click/dt6ft1o) |
| **D-Tap connector** |  | [Example](https://ali.click/yqleu14) |
| **XT30 female cable** |  | [Example](https://ali.click/huleu1j) |
| **Wi-Fi module** | Not needed separately if included with the NanoPi kit. | [Example](https://ali.click/fyleu1o) |
| **M2.5 × 10 screws** |  | [Example](https://ali.click/08meu1o) |
| **M3 × 6 screws** |  | [Example](https://ali.click/l9meu1k) |
| **microSD card** | 64–128 GB, V30. Choose carefully: counterfeit cards are common. | [Example](https://ali.click/yemeu14) |
| **1/4-inch screw** | 1 pc; optional and not shown in the component collages. Used to attach the stand to the battery in the build below. | [Example](https://ali.click/wgoeu1b) |

> 💬 **Not sure which components to pick?** Ask in our chat — **[t.me/a2blogchat](https://t.me/a2blogchat)**

---

## 🖨️ 3D Printed Parts

<img src="images/components_printed.png" width="100%"/>

| Part | Material | Quantity | STL |
|------|----------|----------|-----|
| stand | PETG | 1 | [`stand.stl`](stl/stand.stl) |
| cover | PETG | 1 | [`cover.stl`](stl/cover.stl) |
| head main | PETG | 1 | [`head main.stl`](stl/head%20main.stl) |
| head secondary | PETG | 1 | [`head secondary.stl`](stl/head%20secondary.stl) |
| embedded big | TPU | 2 | [`embedded big.stl`](stl/embedded%20big.stl) |
| embedded small | TPU | 4 | [`embedded small.stl`](stl/embedded%20small.stl) |

---

## 🔧 Assembly

▶️ [Scanner overview (YouTube Shorts)](https://youtube.com/shorts/82K1nmpbCYk?is=v_bA4Zt3C38s0R2G)

1. Print stand, cover, head main and head secondary in PETG (one of each).
2. Print two embedded big and four embedded small parts in TPU.
3. Cut the XT30 female cable in half. Keep the half with the XT30 connector and solder a D-Tap connector to its free end. Check polarity before connecting power.
4. Attach the stand to the battery with the 1/4-inch screw, if using this mounting method.
5. Open the NanoPi case and remove the board. Install the Wi-Fi module in its M.2 connector. Unstick the antenna leads taped to the bottom of the case and connect them to the Wi-Fi module. Reinstall the board and replace the case cover; do not tighten the cover screws yet.
6. Connect the 20 cm LiDAR cable to the LiDAR.
7. Attach the V-mounts and fixators to the top and bottom faces of head main. Use the small holes for the anti-twist screws and the large holes for the 1/4-inch screws. Place each V-mount on the outside; from the inside, thread the 1/4-inch screw into the fixator and tighten.
8. Place the LiDAR against head main with its cable inside the housing. Align the holes and secure the LiDAR through the base of head main with M3 × 6 screws. Close the holes in the underside with the embedded small parts.
9. Connect the LiDAR cable's RJ45 connector to the NanoPi Ethernet port. Connect the right-angle end of the USB-C cable to the NanoPi. Carefully place the NanoPi inside head main, align its mounting holes with those at the rear of the housing, and secure it with M2.5 × 10 screws. Route the other end of the USB-C cable out through the opening in the side of head main.
10. Insert the XT30 cable from the outside through the opening in head secondary. Route it to the LiDAR cable and connect the two XT30 connectors.
11. Make one cut in each embedded big part, from an outer edge to the centre. Pass the USB-C cable through one and the XT30 cable through the other. Insert the parts into the large openings in head main.
12. Carefully snap head secondary into head main without forcing it. Adjust the cable lengths on both sides of the scanner.
13. Attach the mating half of one V-mount, with its anti-twist screw, to the battery. The mating half of the second V-mount is intended for an Insta360 panoramic camera.
14. Snap the battery onto head main using the V-mount. Place the cover over the scanner's hemisphere. The scanner is ready.

---

## 💻 Software & Setup

The repository includes ready-to-use software in the [`/software`](software/) folder:

| File | Description |
|------|-------------|
| **A2 mapper v5** — [Windows EXE](software/A2-mapper-v5.exe) · [Android APK](software/A2-mapper_v5.apk) · [documentation](https://github.com/Werdna0107/A2-slam) | **Recommended.** Builds the point cloud (`.las`) and the trajectory straight from the scanner's `.bin` recordings, with optional control-point (RTK / GCP) correction. Free to use under its own freeware license — see the [A2-slam](https://github.com/Werdna0107/A2-slam) repository. |
| Share Studio **v2.2.4** *(fallback · not included, third-party)* | Point cloud processing software by SHARE3DCAM — an alternative way to generate the final point cloud from the converted scan. The converter is built for **v2.2.4**; newer versions (2.6.x) are not compatible yet. Download v2.2.4 from the official SHARE website: *Support → Software → SHARE PointClouds Studio → Version History*. Having trouble? Message me on Telegram [@Al_And_Leon](https://t.me/Al_And_Leon). |
| [`AtlasScanner.apk`](software/AtlasScanner.apk) | Android app — connect to the scanner, watch the live map and metrics, manage files, update the scanner's software |
| [`A2 Bin to ShareStudio.exe`](software/A2%20Bin%20to%20ShareStudio.exe) | *Fallback route:* converts scan output to Share Studio format. Takes multiple `.bin` files at once, trims start **and end** |
| [`A2 SD Card Installer.exe`](software/A2%20SD%20Card%20Installer.exe) | Flashes and configures a microSD card — used for remote setup (Option A below) |

### App screens

<img src="images/app-monitor.jpg" width="100%"/>

**Monitor** — before connecting, after connecting, and during a scan. While scanning it draws a live plan-view point cloud with your walked trajectory, four quality metrics (angular rate, vibration, point quality, return rate), and **how much recording time is left**, in hours and minutes, based on free space on the card.

<img src="images/app-files.jpg" width="100%"/>

**Files** — the scan list with free space at a glance, multi-select **Copy** (to USB or straight to your phone) and **Delete** with a confirmation.

<img src="images/app-settings.jpg" width="100%"/>

**Settings** — pick the lidar model config (Mid-360 / Mid-360S), set the board's clock from your phone, and update the scanner's onboard software right from the app. **New scanner updates will be delivered this way going forward** — no more separate tools or manual flashing for software-only changes.

### Converter & remote installer

<img src="images/converter-installer.jpg" width="100%"/>

The converter now accepts a **batch of `.bin` files** in one go, and can trim both the **start** and the **end** of a recording. The installer is what we use to remotely flash and configure your microSD card (Option A).

### Option A — Contact us for setup (recommended)

We flash the card, configure everything, and the software above works out of the box. Setup now happens in a short **remote session** using the SD Card Installer tool above — quick and consistent.

**→ [Write us on Telegram @a2blog](https://t.me/a2blog)**

### Option B — DIY setup

If you want to configure everything yourself, here's what needs to be done on the NanoPi Zero 2:

1. [Install ROS](https://www.ros.org/blog/getting-started/)
2. [Install Livox SDK](https://github.com/Livox-SDK/livox_ros_driver)
3. [Install Livox ROS Driver 2](https://github.com/Livox-SDK/livox_ros_driver2)
4. Write a script for automatic scan start/stop
5. Configure and broadcast a Wi-Fi access point on the board
6. Develop a smartphone app to control start/stop over Wi-Fi
7. Process the recordings: [A2 mapper](https://github.com/Werdna0107/A2-slam) reads the A2 `.bin` format and ROS1 bags with the `/livox/lidar` and `/livox/imu` topics, or you can develop your own converter to a Share Studio-compatible format

> This is a non-trivial setup. If you're not sure — [just ask us](https://t.me/a2blog), it's faster.

> You can prepare your own recordings yourself using ROS — the list above is only an outline. To process them with [A2 mapper](https://github.com/Werdna0107/A2-slam), see the recording requirements in that repository.

---

## 📡 How Scanning Works

▶️ [Full process — from power-on to point cloud (YouTube Shorts)](https://youtube.com/shorts/bw-Ms9yZcY4?si=9ZZbCUVC4t5Bi-bY)

> The section below applies to the **our setup** version (APK + converter). If you configured everything yourself — you have your own pipeline.

### Starting a scan

1. Connect the battery — scanning starts automatically
2. Wait **5 seconds** with the scanner still and flat before picking it up
3. Slowly lift it and start walking through the space
4. To stop: use the **app** or simply disconnect the power

> 💡 **For the best result with A2 mapper:** stand still for about **10 seconds** at the start, walk the route, **come back to the exact spot you started from**, and stand still for about **10 seconds** again before you stop. The start and the finish are then tied together and the loop is closed.

### Connecting the app

1. Disable VPN and mobile data on your phone
2. Connect to Wi-Fi network **A2-scanner**, password `12345678`
3. Open the app — once the LiDAR is powered on you'll see a live map of the space, quality metrics, and recording time left
4. The app also shows scanning recommendations during capture

▶️ [App interface and scanning tips (YouTube Shorts)](https://youtube.com/shorts/_l46X66WYL8?si=aoAQ2SCx_Rhjt1gZ) *(recorded on an earlier app version — the flow is the same, the screens now show more)*

### Getting your data

1. Copy the scan straight from the app — to a **USB drive** plugged into the NanoPi, or **directly to your phone**
2. Open the `.bin` file(s) in **[A2 mapper](https://github.com/Werdna0107/A2-slam)** and press **Build** — you get a `.las` point cloud and a trajectory (the repository explains the optional control-point correction)
3. *Fallback:* if you prefer Share Studio, run `A2 Bin to ShareStudio.exe` on your PC to convert the file(s) — a whole folder at once if you like — and import them into **Share Studio** to build the point cloud there

### Accuracy vs total station

▶️ [SLAM scanner vs total station — measurement accuracy comparison (YouTube)](https://youtu.be/1wsdnFhcVqg?si=2cW65tGUr027HEWM)

Independent comparison of OpenSLAM point cloud data against total station survey measurements — useful if you're evaluating the scanner for surveying applications.

---

## 🎨 Panorama Color & Tours

Insta360 camera integration is **complete** — mount a panorama camera on the optional V-mount plate, and the pipeline colors the point cloud from the 360° footage and builds a full panoramic tour.

Example point clouds: [colored](https://drive.google.com/file/d/1MuYPb2aaKWZ3yW0itXUSNs9wt5p9z5ZE/view?usp=sharing) · [uncolored](https://drive.google.com/file/d/1NvgK6UNGX4RHYU6Bg1Qwi8ZiGJBbWHhA/view?usp=sharing)

▶️ **[Live demo — colorized point cloud + panoramic tour](https://tour.a2-lab.ru/dtyevqr7nd7a/)**

A separate repository update is coming for Insta360-based **E57 panorama generation**, in addition to the point-cloud coloring shown above.

---

## 🗄️ Previous Versions

- [Previous hardware and software revision](https://github.com/Werdna0107/OpenSLAM/releases/tag/pre-redesign-2026-12) — preserved at its last commit before the redesign.
- [Legacy eMMC release](https://github.com/Werdna0107/OpenSLAM/releases/tag/legacy-emmc-2026-09) — the earlier eMMC-based revision.

---

## 📁 Repository Structure

- [`stl/`](stl/) — six current print files
- [`software/`](software/) — A2 mapper v5 for Windows and Android, scanner app, converter and SD card installer
- [`images/`](images/) — hardware and software illustrations
- [`docs/`](docs/) — project website

---

## 🛣️ Roadmap

This is not a finished project — it's an actively evolving platform.

Point clouds are colored, panorama tours work end to end, and the in-house SLAM engine — [A2 mapper](https://github.com/Werdna0107/A2-slam) — is released. Here is where everything stands:

| Feature | Status | What it gives you |
|---------|--------|-------------------|
| **GNSS integration** | ✅ Implemented | Geo-referenced point clouds placed directly into world coordinate systems |
| **Ground control points (GCP)** | ✅ Implemented | Mark surveyed reference points during a scan; A2 mapper corrects the drift between them |
| **Own SLAM engine** | ✅ Implemented | [A2 mapper](https://github.com/Werdna0107/A2-slam) — an end-to-end in-house pipeline from the scanner's `.bin` to the point cloud. Share Studio stays as a fallback |
| **3D Gaussian Splatting (3DGS)** | 🔄 In progress | Photorealistic, navigable scenes built from scan data |
| **Web service for cloud uploads** | 📅 Planned | Upload point clouds — including colored, panorama-tagged ones — straight from the field |

> 📣 Follow updates in our Telegram — **[t.me/a2blog](https://t.me/a2blog)**

---

## 📄 License

MIT License — free to use, modify, and share. See [`LICENSE`](LICENSE).

The software built on the scanner's data, [A2 mapper](https://github.com/Werdna0107/A2-slam), is distributed separately under its own freeware license.

---

## 💬 Contact

**[Telegram @a2blog](https://t.me/a2blog)** — questions, setup requests, feedback.

**Commercial inquiries** (board setup, scanner assembly, custom builds) — [a2-pik@yandex.com](mailto:a2-pik@yandex.com)

If this helped you, give the repo a ⭐

---

*OpenSLAM is an independent project and is not affiliated with SHARE3DCAM. "SHARE" and "PointClouds Studio" are trademarks of their respective owners.*
