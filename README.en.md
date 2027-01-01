# C-Host · User guide

[Deutsch](README.md) · **English** · [Español](README.es.md) · [Italiano](README.it.md)

**Firmware 0.2.190** · [SilentServer](https://silentserver.eu/chost/)

C-Host opens a Carrera HYBRID lobby and records lap times. Drive your car with the Carrera app. Use a browser on a phone, tablet or computer to run the race.

[Setup](#setup) · [Your first race](#your-first-race) · [Race formats and scoring](#race-formats-and-scoring) · [Track and sectors](#track-and-sectors) · [Cars and pit stops](#cars-and-pit-stops) · [During a run](#during-a-run) · [Timing and online racing](#timing-and-online-racing) · [Results and updates](#results-and-updates) · [Troubleshooting](#troubleshooting)

## Setup

**Already set up?** Join the same network as C-Host. Open the address shown during setup and bookmark it. The top of the page shows the installed firmware and the language selector.

1. For a first installation, connect a supported ESP32 (for example, an ESP32-C5 with 8 MB of flash memory) to your computer with a USB data cable. Open the [installer](https://silentserver.eu/chost/) in a browser with Web Serial support, such as Chrome or Edge. Sign in to SilentServer and accept the terms of use.
2. For a new device, choose the initial setup option (**Neu einrichten** in German). Grant access to the USB port, check the device shown and follow the instructions. Keep C-Host connected until the installer confirms that it has started.
3. Choose your home or club network, enter the Wi-Fi password and open the address shown. Connect the drivers’ phones to the same local network.
4. To protect the control panel, open **Wi-Fi** and select **Manage host password**. In **Club details** you can give your local lobby a name that drivers will recognise.

If no saved network is available, C-Host creates a setup network. In a trusted location, join `Carrera-Host-…` and open `http://192.168.4.1`.

Select your Wi-Fi network or enter the **Network name** manually. If the scan fails or finds no networks, the host automatically tries again once. Use **Scan again** to refresh the list. Selecting a different network clears the password field.

For a protected network, enter the **Wi-Fi password**. For an open network, select **Open network without a password**. Selecting an open network from the list checks this option automatically. The host password is separate. Tap **Connect** and switch back to the chosen network once the connection is confirmed.

During USB or setup network configuration, the host saves a network only after connecting and obtaining a usable IPv4 address. If no address arrives within eight seconds of joining, it requests one again once. The check takes up to 30 seconds in total. A failed check leaves saved networks intact.

If the Wi-Fi list is less than 30 seconds old, the C-Host tries the channel with the strongest matching signal first. This helps when several access points share the same Wi-Fi name, as in a mesh network. The host can still connect to a different access point. It does not keep scanning for a stronger signal while the connection is stable.

If it loses its IPv4 address while still connected to Wi-Fi, it requests a new address once after eight seconds. If it still has no address after 20 seconds, it tries to reconnect to a saved network.

If IPv6 was enabled, C-Host automatically requests it again when it reconnects to Wi-Fi. You can still use the local IPv4 address. The network determines whether a global IPv6 address is available. Once the two hosts are connected, check **Online multiplayer → Host diagnostics → Network path** to see whether they use IPv4 or IPv6.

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
| **Race · Start automatically when everyone is ready** | For shared lap and timed races without manual start authorisation. |
| **Race · individual starts** | Each driver starts after confirming readiness and connecting their car, then receives an individual result. |

With the lobby empty, choose the automatic start under **Race settings → Start procedure** and save. Wait until everyone you want to race with has joined before you tap Ready. The grid forms as soon as all drivers in the lobby are ready. One driver is enough. Drivers who leave no longer count. On both modular and free tracks, all participating cars must confirm readiness. The clock starts on green or, with the lights off, when the last car confirms.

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

- **Driving** · In **Driving settings**, choose the driving mode, assists and consumption settings. With **Allow individual driving settings**, drivers can set up their cars in the app. A loaded profile takes effect when you select **Save**. Saving changed driving settings disconnects drivers. They can rejoin immediately. For a challenge with the same settings for everyone, turn off **Allow individual driving settings** and save the required assists. The switch is off by default. An authorised external race director can change it with an empty lobby or queue the change until the host is idle. The setting survives a restart.
- **Computer opponents** · Before authorising the start, open **NPC** on the C-Host that created the lobby. Select a connected phone, an available car and an opponent. Repeat for each additional car. The phone controls the opponents and must stay connected. [Capacity depends on the phone](https://carrera-toys.com/en-eu/pages/overview-page-hybrid-overview). You can save the assignments as a profile.
- **Pit stops** · Computer opponents need a pit lane, compatible car firmware and either tyre wear or fuel consumption enabled. The [Carrera app](https://carrera-toys.com/en-uk/pages/landing-page-hybrid-app) manages stops and blocks them under a yellow flag. External race control can set consumption but cannot trigger an individual stop.

If you are the only human driver and get eliminated, keep your phone connected. A car that started a timed race with a valid vehicle identifier can appear in the results with zero laps. If the app does not signal that it has finished, C-Host waits. Test this on your phone before the event.

## During a run

In **Race Monitor**, select **Yellow flag**. The race clock keeps running. Select **Clear yellow flag** to resume immediately or after the optional restart lights. Configure the lights in **Race settings** before the race.

Select a driver’s row in **Race Monitor** to open the **Cockpit** below the table. It shows position, the difference between the last lap and the driver’s best lap, race time, lap and gaps ahead and behind. Practice gaps compare best laps. A dash means no value is available. Use **Compact** or **Expand** to resize the cockpit. Select another driver to switch. Select the same row, × or Esc to close it.

In **Audio**, test the voice, announcements and tones. On the device that should play them, select **Enable sound**. If your browser blocks playback, select **Allow sound**. An audio test alone does not switch on live announcements.

Open one of the six sections in **Audio**. In **Audio profiles**, choose **Default**, **Practice** or **Race with NPCs**. Switch between profiles to edit each one separately. **Save** stores all changes and the selected profile in this browser. Your previous settings are in **Default**.

- In **Voice and volume**, use the slider or − and + to change speech rate from 0.50× to 1.50× in steps of 0.01. Available voices depend on the browser.
- In **Race announcements and start lights**, enable the start, halfway, last lap or minute, finish, podium, yellow and green flags separately. Green follows the actual restart. The podium announcement reads out the official top three once. Adjust the start sound separately.
- In **Lap times and best laps**, choose every lap, personal bests, race bests or your personal bests plus race bests by all drivers. NPCs count towards the fastest lap.
- In **Positions and gaps**, set your position, gap ahead and lead over the car behind independently to off, every lap or every 5, 10, 15, 20, 25 or 30 laps. In shared-start lap and timed races, times are compared at the same finish line crossing. The lead announcement may come later. Position changes and confirmed lapping have separate switches.
- For lap times, position changes, lapping and events in **Penalties and track warnings**, set tones and speech separately for your cars and other cars. Your cars are those driven by humans on this host. NPCs always count as other cars. With speech enabled, open the announcement text to select the driver’s or vehicle’s name.

### Wi-Fi start lights

**WLAN-Startampel** supports one C5 start light unit with acknowledgements. The times shown measure the Wi-Fi response. They do not tell you when the light visibly changes colour.

**Build your own lights** · [UDP commands and replies](https://github.com/DasSam441/Chost-Dev-Paket/blob/main/README.en.md) · [ESP32 example](https://github.com/DasSam441/Chost-Dev-Paket/blob/main/ChostAmpel/ChostAmpel.ino)

Connect the C-Host and the C5 Ampel to the same trusted home network. Open `/track-light` on the C-Host. Enter the displayed C-Host address under **WLAN → C-Host · Startampel** on the C5 Ampel. Save the C5 Ampel’s IPv4 address on the C-Host. Both devices remember the settings. If the router changes an address, update it on the other device. Save an empty address to disable the connection.

Under **Timing → WLAN-Startampel**, select **Rot → Gelb → Grün testen** with the lobby empty to test red, yellow and green. The test stops on green. Select **Aus** to turn the light off. The assigned lights follow the profile on the C5 unit. With multiple lights, the acknowledgement refers to the first accepted target. C-Host controls the start.

**Schnelltest · 100 ms** sends red, yellow and green once at 100 ms intervals after connecting. Each colour is sent without waiting for the previous reply. A dash means confirmation was still pending at the next change. Race timing stays unchanged.

### Wi-Fi unicast for multiple receivers

With an empty lobby, open **Timing → Wi-Fi unicast** (`/unicast`) to save up to four destinations. For each row enter an IPv4 address on the same private Wi-Fi subnet, the receiver’s UDP port (default `5017`) and a profile. Clear the IP address and save to disable that row.

- **Light only** sends the colour, start phase and yellow flag status. You can distinguish yellow during the start from a yellow flag.
- **Display with light and race data** also sends race status, driver names, vehicles, lap times and live events. Use a trusted network. The data is unencrypted.

Use each address and port combination only once, including the dedicated start light. Keep using `/track-light` for its colour test and acknowledgements. The new destinations receive changes and regular state updates even with the browser closed. The counters show packets accepted by the network stack and send errors. They cannot confirm delivery.

## Timing and online racing

- **Local timing** · In **Standalone** mode, C-Host records laps and calculates results.
- **Bluetooth** · The **Bluetooth timing loop** sends finish and sector crossings to a compatible timing system. By default the Carrera app runs a 999-lap practice session. Find the device name under **Bluetooth**.
- **External timing** · Select **External timing** and connect your authorised timing system using the host address shown. Starting and controlling races requires race control permission. [Developer guide](https://github.com/DasSam441/Chost-Dev-Paket/blob/main/README.en.md)
- **Multiple venues** · In **Online multiplayer**, select **Create room**, then **Copy invitation**. Share the complete invitation privately with the other organiser. They paste it into their C-Host and select **Connect**. Each phone stays connected to its local host. The RaceCode is local only. The host that created the room directs and records the race.

Before changing operating mode, finish the run, clear the lobby, disconnect any online hosts and wait for saving to finish.

### SmartRace on local Wi-Fi

Experimental. We have yet to verify whether the SmartRace app sends the race format in time for the automatic lobby. Check reception before the first race.

1. Select **Bluetooth timing loop** and open **Timing → SmartRace**. Enable SmartRace with the lobby empty. Choose Mini Race Challenge under Connection in SmartRace and restart the app. If needed, change the host Bluetooth name to “MRC chost”. Assign the cars to controllers.
2. Reveal the private address on the host and copy it to the [SmartRace data interface](https://www.smartrace.de/anleitung/datenschnittstelle/). Enable Event. This requires SmartRace Champions Club. Use the same local Wi-Fi network. Share the address only with your SmartRace device. Copy it again if the host IP changes.
3. Open the empty lobby on the host once. Select **Automatic lobby from SmartRace** and **Enable automatic lobbies**. Confirm the event format in SmartRace. Wait before pressing START. Drivers can find the matching lobby in Carrera HYBRID as soon as the format arrives.
4. Check how many drivers have joined. More drivers can join after the first one is ready. Press START in SmartRace only when everyone expected has joined and the host shows readiness and Bluetooth connectivity. Admission closes at countdown. The host releases the race at green. SmartRace can start its lights independently of the host.
5. A suspension shows yellow. The Carrera clock keeps running. A local yellow set before the suspension stays on after resuming. Once the event ends and the drivers leave, the host waits for the next event automatically. For free practice choose **Disable automatic lobbies**. Confirming disconnects all drivers. Restarting, closing the lobby or losing Wi-Fi ends automatic mode. **Disable SmartRace** revokes the address.

**If the format arrives too late**, end the attempt in SmartRace. An early countdown blocks release even if drivers become ready during the countdown. Disable automatic lobbies, select the matching lap count, duration in seconds or qualifying and choose **Prepare event**. The manual preset is valid for one event for 15 minutes. SmartRace must send the matching format before green.

**Check SmartRace reception** shows the last eight notifications since activation or restart. Test with the lobby open and empty and automatic lobbies disabled. Start and end a test race only in SmartRace. Check whether the format (event.start) arrives on confirmation, before the countdown (starting). “Received only” is correct for this test. Check Bluetooth separately with a crossing in practice.

If a Bluetooth warning appears, check the timing reader connection. If you miss the start or the green signal arrives more than five seconds late, close the event and prepare it again. Make sure both devices have the correct time.

Practice and qualifying use the best valid lap including that lap’s penalty. The first crossing sets the timing reference. Positions change only after a counted lap. SmartRace scores Bluetooth crossings independently. Timing delays, penalties and interruptions can produce different results. Additional SmartRace checkpoints are not configured.

## Results and updates

Open a completed run under **Runs** to review laps, best times and penalties. Select **Download CSV** for further analysis. **Save as PDF** opens your browser’s print dialog. Choose PDF as the destination. After confirmation, **Delete local copy** removes the file from C-Host. A copy already archived at NanoTimer remains available.

An update may be available even if the header already shows **0.2.190**. The revised 0.2.190 (internal sequence 392) includes the IPv6 fix. If you update from the original 0.2.190, the displayed version number stays the same. To check for the fix, open `/firmware` on your C-Host. In the revised 0.2.190, the `sequence` field reads `392`.

Select **Update** when the host is idle. Leave it powered on throughout installation and restart. Check the firmware version at the top afterwards. For USB maintenance, open the [installer](https://silentserver.eu/chost/).

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The host page will not open | Look up the current IP address in USB management. From the same network, open the address prefixed with `http://`. If only the `.local` name fails, you can use the IP address directly. On a mesh network, check that devices on different access points can communicate. |
| The app cannot find the lobby | Is the lobby open? Can devices on the Wi-Fi network reach each other? Check the app’s local network permission and try the RaceCode. |
| The start is on hold | Check that every driver is ready and every car is connected. For “Race with authorized start”, the race director must also authorise the start. |
| NPC is greyed out | Choose a race with an authorised start before joining. Connect a phone with an available car. |
| The host is still saving | Wait until the control is available and press Start again. C-Host does not queue a blocked request. |
| Forgotten host password | Connect C-Host via USB and confirm the host password reset in device management. |
