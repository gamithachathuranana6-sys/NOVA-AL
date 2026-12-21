# [NOVA A/L](https://github.com/gamithachathuranana6-sys/NOVA-AL)

**Three Worlds · Skyline • Study planner for Sri Lankan A/L students • Windows x64 • Version 8.4**

[**Download for Windows x64**](https://github.com/gamithachathuranana6-sys/NOVA-AL/releases/latest/download/NOVA_Living_Earth.exe) · [Watch the Sinhala Short](https://youtube.com/shorts/QAQFP__MfxM) · [3D tour (MP4)](https://github.com/gamithachathuranana6-sys/NOVA-AL/releases/download/v8.4-skyline/NOVA_Skyline_Tour.mp4) · [Release notes and checksums](https://github.com/gamithachathuranana6-sys/NOVA-AL/releases/latest)

[![Aurelia at sunset in Skyline’s Level 6 preview, with twin towers, a bridge and a waterfront](https://github.com/user-attachments/assets/5753db93-0a1b-4c9f-b973-73d502d5c40a)](https://youtube.com/shorts/QAQFP__MfxM)

Plan a week of Combined Maths, Physics and Chemistry. Start a focus session, record the paper you worked on and put missed questions back on your revision schedule. NOVA keeps this work on your device.

## Three Worlds · Skyline

Open **Worlds** to see what your study sessions have built. Each subject starts with a landmark. As you earn points, empty plots fill in and bridges connect the islands.

| Subject | Island | What to look for |
| --- | --- | --- |
| Combined Maths | Aurelia | Twin towers, an observation wheel and a marina |
| Physics | Kepler Point | A rocket, launch tower and solar arrays |
| Chemistry | Verdant Bay | Glass research domes, a lighthouse and wind turbines |

Earn one point for every five minutes of study recorded for a subject. Completed lessons and past papers add points too. A bridge lights up when both islands reach level one.

Choose **Preview cities** to visit all three islands at level six without changing your records. Pick a subject, then try **Waterfront** for a closer look or **Cinema** for a slow orbit. Select **My progress** to return to your own map. The 3D view uses WebGL. Choose **Eco** to reduce graphics load.

## Starlight Isle

[Watch the 20-second preview](https://youtube.com/shorts/5ACo49-H_GU)

Open the **Liquid Glass Pro** dashboard and look for **Lake signal**. Save study time for Combined Maths, Physics and Chemistry using **Focus Timer** or **Log Offline Study**. Existing entries count, even across different days. No seven-day streak is required.

When all three stars light up, choose **Trace the stars**. Tap the stars in any order and watch the water. The golden beacon opens a seven-day chart. Choose a date to see how much time you spent on each subject.

## Get started

1. Open [Releases](https://github.com/gamithachathuranana6-sys/NOVA-AL/releases/latest) and download **NOVA_Living_Earth.exe** and **SHA256SUMS.txt** from the same release. The filename stays the same for existing download links. The repository archive contains documentation and images.
2. Use a Windows x64 PC with a current Edge or Chrome browser. The executable is unsigned and has not been tested on Windows hardware. Verify the file hash before opening. Follow your device’s security guidance.
3. Run the executable. The launcher opens NOVA locally. Use the same browser profile each time and keep the launcher open while studying.
4. Open **Weekly Planner**, add a task, then use **Focus Timer** to start your first session.

To print the download's SHA-256 digest, run this in PowerShell in the download folder and compare the result with the matching entry in SHA256SUMS.txt.

```powershell
Get-FileHash .\NOVA_Living_Earth.exe -Algorithm SHA256
```

### Upgrading from Living Earth or an earlier build

Save an encrypted backup with Vault files in the old version if available. Otherwise export JSON and keep the original attachments separately. Close the older app and launcher. Run the newly downloaded executable with the same Windows account, browser and profile. Check that the browser tab says **Three Worlds · Skyline**. Allow the first launch to finish updating the offline cache before closing it. Confirm your records and open an attachment. If the workspace looks empty, check the profile first. Keep the original backup.

## Twelve study views

| Goal | Where to work |
| --- | --- |
| Plan the week | Dashboard, Weekly Planner, Missed Work |
| Build a study habit | Focus Timer, Weekly Line Chart |
| Prepare for papers | Lessons & Past Papers, Syllabus Mastery Map, Mock Exam Centre, Class Paper Marks |
| Revisit hard questions | Mistake Book, Smart Revision, Resource Vault |

## A day on the lake

![The first sunlight across the water in NOVA's Alpine Lake scene](sunrise.jpg)

[Watch the Alpine Lake video (44 seconds)](https://github.com/gamithachathuranana6-sys/NOVA-AL/releases/latest/download/NOVA_Living_Earth.mp4)

| Noon | Sunset | Night |
| --- | --- | --- |
| ![Blue sky and lake](noon.jpg) | ![Late sunlight on the peaks](sunset.jpg) | ![Moonlight on the water](night.jpg) |

Choose a city in **Glass**. Colombo is the default. Sunrise and sunset are estimates for that city and date. NOVA uses the computer clock without asking for GPS. The dashboard greeting follows the selected city even when you preview a different hour. Study schedules retain the device clock. The scenery and events are artistic and do not depend on live weather.

Open **Lake view** from the mountain button. Choose **Play day** for a 32-second tour, drag the time slider to explore a particular moment or try **Fish jump**. **Live** returns to the clock. This preview leaves your study timer alone.

The morning fog lifts from the lake as the sun climbs. Look for waterbirds coming in to land and, occasionally, a deer drinking at the shore. Fireflies appear around dusk. On some nights you might see a meteor or the northern lights. Events arrive on their own. Completing a focus session or finishing the day’s planned work can also change what you see back on the dashboard.

### Personalize the lake

| In Glass settings | What it changes |
| --- | --- |
| Lake surface | Still is the default. Try Gentle ripples or Flowing water to add motion. |
| Sky & wildlife | Natural and Gentle vary the motion. Off pauses ambient animation. |
| Lake ambience → Weather | Daily variation follows a local simulation. Choose Clear skies, Cloudy or Rain showers for a fixed atmosphere. |
| Lake ambience → Power | Auto scales back when battery status is available and the device is unplugged. Power saver works manually too. |
| Nature sounds | Turn on a synthesized stereo soundscape and adjust its volume. It starts muted each time. |

Focus reduces movement, quiets the soundscape and holds wildlife events until a break. Background tabs pause animation. For lower load, choose **Eco**, **Power saver** and **Still**. Power saver caps ordinary scene updates at 8 fps and active focus at 6 fps. Actual frame rate and power use vary by device. The application does not read temperatures or select a physical graphics card.

The 44-second release video shows a time-compressed sample from the scene renderer with an illustrative stereo soundtrack. The live sequence and sound timing vary.

## How it works

NOVA estimates daily sunrise and sunset from the date and selected city. A cached mountain backdrop and a ridge mask keep the sky behind the peaks. Canvas draws cloud layers from repeating noise textures, moves the mist and animates the birds. A WebAssembly module handles solar calculations, optional water rendering and parts of the revision schedule. The clock preview runs independently of study sessions. Web Audio synthesizes wind, birds, insects, rain and distant thunder locally. Records stay in local browser storage, with file attachments in IndexedDB.

## Keep a private copy

- From the shield, open **Privacy & data → Backup**. Use a unique passphrase of at least 12 characters. Keep it safe separately. There is no password recovery service.
- Encrypted **.nova** backups include Vault files by default, subject to a 128 MiB limit. For a larger library, keep the original attachments separately and deselect **Include Vault files** for a records-only backup.
- In **Restore**, select a trusted backup, review its contents and confirm. Back up current work before replacing any records.
- An optional screen lock hides the workspace after inactivity. The working browser records, local recovery copies and JSON exports remain unencrypted. A browser profile is local to a device. Clearing its site data can remove your work.

## About this repository

This repository distributes release information and artwork. The Windows build is provided through Releases. Development sources are maintained privately. The executable includes client code required to run the app. See [third-party notices](https://github.com/gamithachathuranana6-sys/NOVA-AL/releases/latest/download/NOTICE.txt) for component credits.

For help, include the version, browser, Windows version and the steps you tried. Remove student names, marks, attachments and any private information before sharing screenshots or reports.
