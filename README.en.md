# C-Host · User guide

[Deutsch](README.md) · **English** · [Español](README.es.md) · [Italiano](README.it.md)

**Firmware 0.2.186** · [SilentServer](https://silentserver.eu/chost/)

C-Host opens a Carrera HYBRID lobby and records lap times. Drive your car with the Carrera app. Use a browser on a phone, tablet or computer to run the race.

[Setup](#setup) · [Your first race](#your-first-race) · [Race formats and scoring](#race-formats-and-scoring) · [Track and sectors](#track-and-sectors) · [Cars and pit stops](#cars-and-pit-stops) · [During a run](#during-a-run) · [Timing and online racing](#timing-and-online-racing) · [Results and updates](#results-and-updates) · [Troubleshooting](#troubleshooting)

## Setup

**Already set up?** Join the same network as C-Host. Open the address shown during setup and bookmark it. The top of the page shows the installed firmware and the language selector.

1. For a first installation, connect a supported ESP32 (for example, an ESP32-C5 with 8 MB of flash memory) to your computer with a USB data cable. Open the [installer](https://silentserver.eu/chost/) in a browser with Web Serial support, such as Chrome or Edge. Sign in to SilentServer and accept the terms of use.
2. For a new device, choose the initial setup option (**Neu einrichten** in German). Grant access to the USB port, check the device shown and follow the instructions. Keep C-Host connected until the installer confirms that it has started.
3. Choose your home or club network, enter the Wi-Fi password and open the address shown. Connect the drivers’ phones to the same local network.
4. To protect the control panel, open **Wi-Fi** and select **Manage host password**. In **Club details** you can give your local lobby a name that drivers will recognise.

If no saved network is available, C-Host creates a setup network. In a trusted location, join `Carrera-Host-…` and open `http://192.168.4.1`. Set up Wi-Fi, then switch back to the network you chose.

## Your first race

For a three-lap test, you need C-Host, the app and at least one car ready to drive.

1. Keep the lobby empty for now. In **Operating mode**, select **Standalone**. Changing the mode restarts C-Host.
2. Open **Track**, choose **Modular track**, enter your track code and select **Save**. For a single finish line on a mat, select **Free track** with one target per lap.
3. In **Race settings**, choose **Race with authorized start** and **Lap race**. Set the race to three laps and save.
4. Select **Open lobby** if the lobby is closed. In the Carrera app, join a race by selecting the lobby name or entering the **RaceCode** shown on C-Host. Each driver selects a car and confirms they are ready.
5. Check drivers and cars in **Race control**. To change the grid, use ↑ and ↓ in **Race Monitor**. Then select **Authorize start** in race control. All participating cars must be ready.
6. Follow the race in **Race Monitor**. After the finish, open **Runs** for the results.

> **Important** · **Close lobby** disconnects the drivers. Finish the run before clearing the lobby to change settings.

## Race formats and scoring

| Start procedure | When to use it |
| --- | --- |
| **Practice · free start** | Drivers can start independently. The quickest valid lap wins, including any penalty on that lap. |
| **Race with authorized start** | Everyone starts together. Set a lap count or a duration in whole minutes. This format also supports computer opponents. |
| **Race · individual starts** | Each driver starts after confirming readiness and connecting their car, then receives an individual result. |

In a race, completed laps take priority. Setting the fastest lap alone does not win the race. The first crossing may start the clock. Check the counted laps on the monitor.

In a timed race, a lap started before time runs out can still count. Wait for the cars to report that they have finished. If external race control ends the session immediately, laps reported afterwards no longer count.

**Grand Prix example** · Run Q1, Q2 and Q3 as separate heats. Select **Timed race** for one or two minutes each. Use external timing to rank each car by its best valid lap in that heat and track eliminations. Adjust the field before each start. Bring everyone back for the final and set the grid in the monitor before authorising the start. C-Host has no automatic qualifying sequence or grid import yet.

## Track and sectors

Enter the pieces in the direction of travel. `3db3da` means three right bends, one straight, three right bends and the start/finish line. A number before a letter repeats that piece. You can also enter comma-separated module numbers or use **Add a track section**.

| Code | Number | Track section |
| --- | ---: | --- |
| `a` | 1 | Start/finish |
| `b` | 2 | Straight |
| `c` | 3 | 60° left curve |
| `d` | 4 | 60° right curve |
| `e` | 5 | Left hairpin (180°) |
| `f` | 6 | Right hairpin (180°) |
| `g` | 14 | Pit entry |
| `h` | 8 | Long 30° left curve |
| `i` | 9 | Long 30° right curve |
| `j` | 10 | Chicane |
| `k` | 12 | Short 30° left curve |
| `l` | 13 | Short 30° right curve |
| `m` | 15 | Pit exit |
| `n` | 17 | Cleaning section |

Use `gm` or `14,15` for the pit lane. Check the preview. To record a split, tap the corresponding piece on the diagram and save the track with its timing points. The start/finish line is included automatically.

On a free track, count all targets, including the finish line. Multiple targets and minimum distance are experimental. A minimum lap time of zero disables the time filter. If a car crosses too early, the clock keeps running until its next valid crossing.

## Cars and pit stops

- **Driving** · In **Driving settings**, choose the driving mode, assists and consumption settings. With **Allow individual driving settings**, drivers can set up their cars in the app. A loaded profile takes effect when you select **Save**. Saving changed driving settings disconnects drivers. They can rejoin immediately.
- **Computer opponents** · Before authorising the start, open **NPC** on the C-Host that created the lobby. Select a connected phone, an available car and an opponent. Repeat for each additional car. The phone controls the opponents and must stay connected. [Capacity depends on the phone](https://carrera-toys.com/en-eu/pages/overview-page-hybrid-overview). You can save the assignments as a profile.
- **Pit stops** · Computer opponents need a pit lane, compatible car firmware and either tyre wear or fuel consumption enabled. The [Carrera app](https://carrera-toys.com/en-uk/pages/landing-page-hybrid-app) manages stops and blocks them under a yellow flag. External race control can set consumption but cannot trigger an individual stop.

If you are the only human driver and get eliminated, keep your phone connected. A car that started a timed race with a valid vehicle identifier can appear in the results with zero laps. If the app does not signal that it has finished, C-Host waits. Test this on your phone before the event.

## During a run

In **Race Monitor**, select **Yellow flag**. The race clock keeps running. Select **Clear yellow flag** to resume immediately or after the optional restart lights. Configure the lights in **Race settings** before the race.

In **Audio**, test the voice, announcements and tones. On the device that should play them, select **Enable sound**. If your browser blocks playback, select **Allow sound**. An audio test alone does not switch on live announcements.

## Timing and online racing

- **Local timing** · In **Standalone** mode, C-Host records laps and calculates results.
- **Bluetooth** · The **Bluetooth timing loop** sends finish and sector crossings to a compatible timing system. The Carrera app runs a 999-lap practice session in this mode. Find the device name under **Bluetooth**.
- **External timing** · Select **External timing** and connect your authorised timing system using the host address shown. Starting and controlling races requires race control permission. [Developer guide](https://github.com/DasSam441/Chost-Dev-Paket/blob/main/README.en.md)
- **Multiple venues** · In **Online multiplayer**, select **Create room**, then **Copy invitation**. Share the complete invitation privately with the other organiser. They paste it into their C-Host and select **Connect**. Each phone stays connected to its local host. The RaceCode is local only. The host that created the room directs and records the race.

Before changing operating mode, finish the run, clear the lobby, disconnect any online hosts and wait for saving to finish.

## Results and updates

Open a completed run under **Runs** to review laps, best times and penalties. Select **Download CSV** for further analysis. **Save as PDF** opens your browser’s print dialog. Choose PDF as the destination. After confirmation, **Delete local copy** removes the file from C-Host. A copy already archived at NanoTimer remains available.

Select **Update** when the host is idle. Leave it powered on throughout installation and restart. Check the firmware version at the top afterwards. For USB maintenance, open the [installer](https://silentserver.eu/chost/).

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The host page will not open | Look up the current IP address via USB management and open it from the same network. |
| The app cannot find the lobby | Is the lobby open? Can devices on the Wi-Fi network reach each other? Check the app’s local network permission and try the RaceCode. |
| The start is on hold | Check start authorisation, each driver’s readiness and the connection to every car, including computer opponents. |
| NPC is greyed out | Choose a race with an authorised start before joining. Connect a phone with an available car. |
| The host is still saving | Wait until the control is available and press Start again. C-Host does not queue a blocked request. |
| Forgotten host password | Connect C-Host via USB and confirm the host password reset in device management. |
