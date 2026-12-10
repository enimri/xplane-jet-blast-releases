# Jet Blast for X-Plane 12

Jet blast and prop wash from **online and plugin traffic**: VATSIM and IVAO (through xPilot or swift), LiveTraffic, and anything else that uses X-Plane's TCAS traffic API.

X-Plane 12 already gives this traffic a wake in the air, but nothing comes out of its engines on the ground. With Jet Blast, if you taxi or line up too close behind an aircraft that's breaking away or taking off, its exhaust pushes your aircraft sideways, rolls it and swings it around.

**[⬇ Download the latest release](https://github.com/enimri/xplane-jet-blast-releases/releases/latest)**

Jet Blast is published by its author, **enimri**, on GitHub (this page) and on **x-plane.to** (X-Plane Mods, uploaded by *enimri*). Both are official; any other upload is not.

## Features
- Works with any traffic shown through the TCAS API. X-Plane's own AI aircraft are included too (you can turn that off).
- Thrust is estimated from each aircraft's motion: idle, breakaway, takeoff, reverse thrust after landing, and engines off when the beacon is off.
- **With LiveTraffic**, its real flight phase is used instead (take-off roll, landing roll with reversers...), so blast starts and stops at the right moment.
- **Settings per aircraft:** for example full blast in the C172, gentle in the A320, switched automatically when you load the aircraft.
- Engine data for 451 aircraft types, from the C172 to the A380, including props, rear-engine jets, bizjets, military types and 41 helicopters. The list updates itself from GitHub, so new types arrive without a new plugin version.
- Jet blast reach calibrated against ICAO published distances (see *Accuracy* below).
- One-click presets: **Realistic**, **Gentle**, **Event mode** for crowded VATSIM/IVAO events, and **Off**.
- **Auto Event mode:** switches to Event behaviour by itself when a crowd builds up around you, and back when it clears.
- **Jet blast warning:** X-Plane's voice says "Caution, jet blast" and a banner names the aircraft and where the blast comes from ("42 kt from 7 o'clock") when strong blast reaches you.
- **VR:** all Jet Blast windows open inside your headset.
- **Helicopter downwash:** hovering, landing and departing helicopters blow you around with their rotor wash, from a gentle R44 to a Mi-26 hurricane.
- **Wake turbulence:** airborne traffic leaves wingtip vortices that roll and bump you if you fly too close behind or below it, on approach and after take-off. They sink, drift with the wind and die away after a minute or two.
- Blast that hugs the ground, with random gusts, and bends downwind in a crosswind.
- **Near-miss log:** your strongest blast encounters (peak speed, push in g, source, nearest airport) in the debug window and the bug report, and saved to `jetblast_blastlog.csv`.
- Debug window listing every aircraft blowing on you, with its estimated thrust and the blast speed in knots, and where the blast at you comes from ("18 kt from NW").
- Settings window inside X-Plane, a bug report that fills in the GitHub form for you, and an update check.

## Install
**Windows, the easy way:** download `JetBlast-vX.Y.Z-setup.exe` from [Releases](https://github.com/enimri/xplane-jet-blast-releases/releases) and run it. It finds your X-Plane 12 (Steam included; pick one if you have several), installs Jet Blast into its plugins folder and adds an uninstaller under Windows *Apps*. Windows may say *Windows protected your PC* because the installer isn't signed: click **More info ▸ Run anyway**. If X-Plane is in `Program Files`, right-click the installer and choose *Run as administrator*. To update, run the newer installer.

**macOS, the easy way:** quit X-Plane, download `JetBlast-vX.Y.Z-mac.pkg` and open it. It installs Jet Blast into the X-Plane 12 you started last (it reads where from X-Plane's own preferences; Steam included) and clears macOS's download flag, so X-Plane loads the plugin straight away. The package isn't signed by Apple, so the first time macOS says it can't be opened: go to **System Settings ▸ Privacy & Security**, click **Open Anyway** next to the Jet Blast message and open it again. Installer asks for your Mac password because it installs from the system. To remove Jet Blast, delete `X-Plane 12/Resources/plugins/JetBlast`. With several X-Plane 12 installs, start the one you want once before installing, or use the zip.

**Linux, the easy way:** quit X-Plane, download `JetBlast-vX.Y.Z-linux.sh` and run it in a terminal:
```
sh JetBlast-vX.Y.Z-linux.sh
```
It finds your X-Plane 12 (asks which one if you have several), and installs Jet Blast into its plugins folder. Options: `--dir "/path/to/X-Plane 12"` to choose the folder, `--uninstall` to remove Jet Blast, `--yes` to skip the questions.

All three installers keep your settings.

**By hand (Windows, Mac, Linux):**

1. Download `JetBlast-vX.Y.Z.zip` from [Releases](https://github.com/enimri/xplane-jet-blast-releases/releases).
2. Unzip it into `X-Plane 12/Resources/plugins/`, so you get:
   ```
   plugins/JetBlast/win_x64/JetBlast.xpl   (Windows)
   plugins/JetBlast/mac_x64/JetBlast.xpl   (macOS, Intel and Apple Silicon)
   plugins/JetBlast/lin_x64/JetBlast.xpl   (Linux)
   ```
   X-Plane picks the right one for your system automatically. On its first start Jet Blast writes `jetblast.ini` (settings) and `jetblast_types.csv` (your own aircraft types) next to them.
3. Start X-Plane 12. The menu is **Plugins ▸ Jet Blast**.

Requirements: X-Plane 12 on Windows 64-bit, macOS 11 or newer, or 64-bit Linux. Nothing else needs installing.

**macOS, installed from the zip:** the plugin isn't signed with a paid Apple certificate, so macOS may block it the first time (the macOS installer avoids this). If X-Plane says the plugin couldn't load, open Terminal and run this once (adjust the path to your X-Plane folder):
```
xattr -dr com.apple.quarantine "/Applications/X-Plane 12/Resources/plugins/JetBlast"
```

## Settings
Open **Plugins ▸ Jet Blast ▸ Settings...** in X-Plane. Click **−** / **+** or **ON/OFF** to change a setting; it takes effect immediately. Then keep it:

- **Save for this aircraft:** used automatically whenever you fly this aircraft, for example full blast in the C172 and Gentle in the A320.
- **Save as default:** used for every aircraft that has no settings of its own.
- **Use default settings** (shown when the aircraft has its own): forget this aircraft's settings.

The window shows which settings are active. Per-aircraft settings cover strength, blast reach, gustiness, range, the idle-traffic filter and your aircraft's size. Everything else is the same for all aircraft. They're stored in `jetblast_profiles.ini`, one section per aircraft. Updates never touch that file.

**Presets** (top row of the Settings window):

| Preset | What it does |
|---|---|
| **Realistic** | Full calibrated blast (the default) |
| **Gentle** | Half strength, less gusty, 1 km range |
| **Event mode** | For crowded VATSIM/IVAO events: 40 % strength, 600 m range, and aircraft at idle are ignored, so a busy holding point stays flyable while breakaway and takeoff blast still count |
| **Off** | Switches Jet Blast off |

Change any value by hand and the preset shows as *custom*.

**Auto Event mode** (on by default): when **15 or more aircraft** are within 2 km of you for 10 seconds, as at a busy VATSIM/IVAO event, Jet Blast switches to Event-mode behaviour by itself. It switches back once fewer than 10 remain for 30 seconds, and those delays stop it flickering in a fluctuating crowd.

- It only ever makes the blast **gentler**: each value becomes the weaker of your own setting and Event mode's.
- It never changes your saved settings.
- The Settings and debug windows show whether it's active and how many aircraft are around you.
- Change the crowd size or switch it off in Settings (*Auto Event mode in crowds*, *Crowd size*).

You can also edit `jetblast.ini` directly, then choose **Plugins ▸ Jet Blast ▸ Reload settings**.

| Setting | What it does |
|---|---|
| `intensity` | Strength of all forces on your aircraft (1.0 = normal) |
| `jet_constant` | How far the blast reaches (7 = default; 8–9 = further) |
| `gustiness` | How much the blast gusts (0 = steady) |
| `max_range_m` | Ignore traffic farther away than this |
| `min_thrust` | Ignore traffic below this thrust (0 = none; Event mode uses 0.15) |
| `include_xplane_ai` | Also use X-Plane's own AI traffic |
| `user_span_m`, `user_length_m` | Your aircraft size if auto-detection is wrong (0 = auto, ini file only) |
| `check_updates` | Check for a newer Jet Blast version when X-Plane starts |
| `heli_downwash` | Helicopters push you with their rotor downwash (1 = on) |
| `wake_turbulence`, `wake_strength` | Wake vortices of airborne traffic on/off, and their strength (1.0 = calibrated) |
| `use_livetraffic` | Use LiveTraffic's flight phase for its aircraft (1 = on) |
| `auto_event`, `auto_event_count` | Auto Event mode on/off, and how many aircraft within 2 km count as a crowd (15) |

## LiveTraffic
If [LiveTraffic](https://forums.x-plane.org/files/file/49749-livetraffic/) is running, Jet Blast reads each aircraft's flight phase from it: parked, taxi, take-off roll, climb, approach, landing roll, plus how far the reversers are open. That replaces the guess from motion:

- **Take-off blast starts as the roll begins**, not seconds later once the aircraft has visibly sped up.
- **Reverse thrust after landing** is picked up from the reversers, so the blast is thrown forward during the roll-out.
- **Taxiing aircraft** never produce take-off blast.

The debug window marks these aircraft with **LT**. No setup is needed; turn it off with *Use LiveTraffic flight phase* in Settings. Online-network traffic (VATSIM/IVAO) doesn't publish flight phases, so it keeps the motion-based estimate.

## Updates
**From inside X-Plane (Windows, Mac, Linux):** when an update is out, the menu says *Jet Blast (update available)*. Click **Install update** in Settings (or *Install update...* in the Jet Blast menu): Jet Blast downloads the update from GitHub, checks it against GitHub's checksum, and installs it as soon as you quit X-Plane. Your settings are kept. Windows downloads the installer; Mac downloads the zip and Linux the `.sh` installer, and Jet Blast updates its own folder, so no password is needed. If the Jet Blast folder isn't writable for you (for example after installing with `sudo`), the button opens the download page instead.

**With SkunkCrafts Updater (easiest):** if you use the [SkunkCrafts Updater](https://forums.x-plane.org/files/file/76763-skunkcrafts-updater/) plugin, Jet Blast appears in its list automatically from v1.3.2 on. Click update there and it fetches the new version for you. Your `jetblast.ini` and `jetblast_types.csv` are never overwritten. If you installed an older version, install v1.3.2 or newer by hand once; after that SkunkCrafts takes over.

**Your settings are backed up.** Jet Blast keeps a copy of `jetblast.ini`, `jetblast_profiles.ini` (settings per aircraft) and `jetblast_types.csv` in `X-Plane 12/Output/preferences/JetBlast/`. If an update or a fresh install removes them from the plugin folder, Jet Blast puts them back at the next start and tells you so. To start over with default settings, use the presets in Settings, or delete the file in both places.

**After an update**, a small *What's new* window opens once, a few seconds after X-Plane starts, listing what changed. Reopen it any time with **Plugins ▸ Jet Blast ▸ What's new**.

**Without SkunkCrafts:** when X-Plane starts, Jet Blast asks GitHub once whether a newer version exists. If there is one, the menu changes to **Jet Blast (update available)** and the Settings window shows where to download it. Nothing is installed automatically.

At the same time it downloads the latest **aircraft data** (the type list). A newer list is checked for damage, saved as `jetblast_typedb_latest.csv` and used straight away, and the *What's new* window tells you once which types were added. That's the only thing updated automatically, and it's only data, never program code.

Both checks send no personal data; turn them off in Settings or with `check_updates = 0`.

## For add-on makers: datarefs
Jet Blast publishes what it computes at your aircraft as read-only datarefs, for FlyWithLua scripts, sound packs, home cockpits or Air Manager. They work with every traffic source Jet Blast uses (VATSIM, IVAO, LiveTraffic, X-Plane AI) and show up in DataRefTool.

| Dataref | Type | Meaning |
|---|---|---|
| `jetblast/blast_kt` | float | Blast speed at your aircraft, knots |
| `jetblast/blast_from_deg` | float | True bearing the blast comes from (0–360), −1 = none |
| `jetblast/blast_clock` | int | Clock position relative to your nose (1–12), 0 = none |
| `jetblast/push_g` | float | Horizontal push on your aircraft, in g |
| `jetblast/source_icao` | byte[] | Strongest source's ICAO type, e.g. `B77W` |
| `jetblast/source_callsign` | byte[] | Strongest source's callsign, e.g. `BAW123` |
| `jetblast/source_rotor` | int | 1 if the strongest source is a helicopter |
| `jetblast/sources` | int | Number of aircraft whose blast reaches you |
| `jetblast/warning` | int | 1 for 5 s after the "Caution, jet blast" warning |
| `jetblast/enabled` | int | 1 while Jet Blast is switched on |
| `jetblast/event_mode` | int | 1 while Auto Event mode is active |

Example FlyWithLua script, showing the blast on screen:
```lua
dataref("jb_kt", "jetblast/blast_kt")
dataref("jb_clock", "jetblast/blast_clock")
function jb_show()
    if jb_kt > 15 then
        draw_string(50, 600, string.format("Jet blast %.0f kt from %d o'clock", jb_kt, jb_clock), "red")
    end
end
do_every_draw("jb_show()")
```

## Aircraft data
`jetblast_typedb.csv` holds size, weight, thrust and engine layout for 451 types. Don't edit it; your changes would be replaced by updates. To add or fix a type, put a row in `jetblast_types.csv` instead (the format is explained inside the file). Your rows always win over the database.

## Accuracy
Blast reach for jets is calibrated against the distances behind the tail at which the blast falls to 56 km/h (35 mph), as listed in ICAO Doc 9157 *Aerodrome Design Manual* Part 2, Table A2-1, for idle, breakaway and takeoff thrust:

| | Idle | Breakaway | Takeoff |
|---|---|---|---|
| A320 | 17.5 m | 48 m | 380 m |
| 737-8 | 19 m | 56 m | 334 m |
| 777-300ER | 43 m | 99 m | 689 m |
| 747-8 | 22 m | 98 m | 789 m |
| MD-11 | 65 m | 160 m | 564 m |
| A380 | 45 m | 88 m | 429 m |

These six match to within about 1 %. All other jets use a curve fitted to these six by total thrust, so expect roughly ±30–50 % for them. Helicopter downwash uses rotor momentum theory: hovering, a Black Hawk gives about 30 kt one rotor width away and about 17 kt at 50 m, in line with published rotorwash surveys. Wake turbulence uses the classic vortex-pair model: circulation from the generator's weight, speed and span, vortices sinking at about 2 m/s behind a 777, levelling off and spreading apart near the ground, and decaying after about two of their own time scales (a minute or two). Behind a 777 on approach, an A320 that flies into a vortex core 3 NM back is rolled harder than full aileron can stop, as in real encounters; on the glide path 5 NM back it passes well above the wake. Propeller wash is not calibrated (there's no equivalent published table), and the aircraft dimensions and thrust figures are rounded public values. Thrust is still estimated from how each aircraft moves, so real-world accuracy also depends on that guess.

## Known limitations
- Networks don't send engine data, so thrust is estimated from motion. A static run-up on the brakes isn't detected unless the traffic source sends throttle data.
- Blast affects your aircraft only. Other traffic isn't pushed.
- The macOS and Linux versions are new and have only been build-tested so far. Reports from Mac and Linux users are especially welcome.

## Problems or ideas?
Right after the problem happens, choose **Plugins ▸ Jet Blast ▸ Send bug report...** (or *Send bug report* in Settings). Your browser opens the **[bug report form](https://github.com/enimri/xplane-jet-blast-releases/issues/new?template=bug_report.yml)** with the report and your computer type already filled in: describe what happened and press **Submit**. You need a free GitHub account. You can also reply in the forum thread instead.

The report contains your Jet Blast version and settings, your aircraft type, the traffic around you, your strongest blast encounters and recent Jet Blast log lines. It never includes your name, account, location or files. It's also saved as `jetblast_bugreport.txt` in the plugin folder and copied to the clipboard, so if the browser doesn't open you can paste it into the form, a forum reply or Discord.

## License
Freeware: free to download and use, closed source. Official downloads: this GitHub page and x-plane.to (uploaded by enimri). Jet Blast works with VATSIM, IVAO and LiveTraffic traffic but is not affiliated with or endorsed by them. See [LICENSE.txt](LICENSE.txt). Jet Blast includes LiveTraffic's LTAPI (MIT licence); see `THIRD_PARTY_NOTICES.txt`.
