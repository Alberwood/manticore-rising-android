<h1 align="center">Galaxy on Fire – Manticore RISING · Android</h1>

<p align="center">
  The Apple TV–exclusive prequel to Galaxy on Fire 3, running natively on Android phones and tablets.
</p>

<p align="center">
  <a href="https://discord.gg/the-kaamo-club-galaxy-on-fire-226528541368385536"><img src="https://img.shields.io/badge/Discord-The%20Kaamo%20Club-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/Alberwood/manticore-rising-android/releases"><img src="https://img.shields.io/github/downloads/Alberwood/manticore-rising-android/total?color=brightgreen" alt="Downloads"></a>
  <a href="https://github.com/Alberwood/manticore-rising-android/releases/latest"><img src="https://img.shields.io/github/v/release/Alberwood/manticore-rising-android" alt="Release"></a>
</p>

<p align="center">
  <b><a href="https://github.com/Alberwood/manticore-rising-android/releases/latest">⬇ Download the latest release</a></b>
</p>

> 🇧🇷 Versão em português: [LEIAME.md](LEIAME.md)

About
----------------

**Galaxy on Fire – Manticore RISING** was released by Deep Silver FISHLABS only for Apple TV. This project is a **loader**:
an Android app that runs the original Apple TV version of the game on your device, with sound, music, videos, subtitles,
saves and touch controls.

**The APK does not contain the game.** You need your own, legally obtained copy of the Apple TV app (version 1.0.17)
and its game data files (see [Installation](#installation)).

Features
----------------

### Gameplay
- Story chapters and Survival mode, from the menus to the missions.
- Videos (intro and cutscenes) with subtitles.
- Progress saved on the device.
- **60 fps** in the missions (30 fps optional, as on the Apple TV); no slow motion when the frame rate drops.
- **Slower enemy ships** (half of the original speed by default, adjustable), in the story and in Survival, so they are
  easier to follow and hit.

### Controls
- **Joystick** mode (default): on-screen controls in the style of Galaxy on Fire 3, shown only during flight.
- **Siri Remote** mode (default on Android TV): tilt the device to steer, swipe for boost, brake and rolls, as on the Apple TV.
- Bluetooth/USB controllers work.
- Touch the game's own buttons and lists in the menus.
- Steering tuned for the on-screen stick (separately at 60 and 30 fps) and for physical controllers.
- On-screen **Back** button in the menus; Android's Back key works too.

### Extras
- Game languages: English, Deutsch, Français, Italiano, Español and an unofficial **Brazilian Portuguese** translation.
- Screenshots in Action Freeze, saved to your gallery.
- Missions load faster after the first time, and the game uses much less memory than a direct port would.
- Music and videos pause when you leave the app and continue when you come back.
- On 64-bit Android TV devices the game appears on the TV home screen with its own banner.

Requirements
----------------

- Android 8.0 or newer.
- **64-bit Android on ARM** (`arm64-v8a` among the supported ABIs). Devices without 32-bit support are fine.
  A 64-bit processor is not enough: many TV sticks and boxes run 32-bit Android (for example the Xiaomi TV Stick 4K)
  and the APK reports that it is not compatible. Check with an app such as AIDA64 (Processor → Supported ABIs) or with
  `adb shell getprop ro.product.cpu.abilist`.
- Free space for the extracted game plus a few hundred MB of caches (during the first start, the zipped and
  extracted copies exist at the same time).
- Your own copy of the game files:
  - the Apple TV app **1.0.17** (`gofmanticore.app`, as a `.zip` or a folder), or a complete `.ipa`;
  - the resource pack **`asset_pack01.tin`** (ships, scenery and cutscenes; about 351 MB);
  - the game database **`data.tin`** (missing from some copies of the app).

Installation
----------------

1. Download the APK from the [latest release](https://github.com/Alberwood/manticore-rising-android/releases/latest) and install it.
2. Create the folder `ManticoreRising` in your device's internal storage and copy the game files into it
   (zipped or loose).
3. Open the app and allow access to files.
4. The first start extracts the files, which can take a few minutes. After a complete extraction, the `.zip`/`.ipa`
   files are **deleted** to free space, so keep a backup elsewhere.
5. The first time each mission loads takes about 20 seconds; after that, about 8 seconds.

Settings
----------------

**Long-press the app icon → Settings.**

| Option | What it does | Default |
|---|---|---|
| Game language | Automatic (follows the system), English, Deutsch, Français, Italiano, Español, Português (Brasil) | Automatic |
| Controls | Joystick or Siri Remote | Joystick (Siri Remote on Android TV) |
| Frame rate | 60 or 30 fps in the missions (the outer menus always run at 30) | 60 fps |
| Debug | Saves a log to report problems | Off |

### Advanced options (`ManticoreRising/config.txt`)

| Option | What it does | Default |
|---|---|---|
| `enemy_speed` | Enemy ship speed, from `0.5` to `1.0` (`1` = original) | `0.50` |
| `stick_curve`, `stick_smooth` | On-screen stick response curve and smoothing (seconds) at 60 fps | `1.50`, `0.10` |
| `stick_smooth_30fps`, `stick_gain_30fps` | On-screen stick smoothing and maximum turn rate at 30 fps | `0.15`, `0.75` |
| `pad_curve`, `pad_smooth`, `pad_gain` | The same for physical controllers | `2.20`, `0.15`, `0.85` |

Controls
----------------

### Joystick mode (on-screen)

| Where | Action |
|---|---|
| Left half of the screen | Steer (the stick appears where you touch) |
| Right half, tap | Fire |
| Right half, hold and drag | Up = boost, down = brake, left/right = rolls |
| Item button | Use the current item |
| Pause button (top left) | Pause menu |
| Back (bottom left) | Back in the menus; exit the game on the main menu |
| Action Freeze | Back and screenshot buttons |

### With a controller

| Button | Action |
|---|---|
| Left stick | Steer |
| RT or A | Fire |
| LT or B | Use item |
| Right stick | Up = boost, down = brake, left/right = rolls |
| Start | Pause |
| Select/Options | Screenshot (Action Freeze) |

Folders
----------------

| Folder | Contents |
|---|---|
| `ManticoreRising/` | Put the game files here. |
| `ManticoreRising/app/` | The extracted game. |
| `ManticoreRising/config.txt` | Loader settings. |
| `ManticoreRising/userdefaults.txt` | Your progress. **Back it up** to keep your save. |
| `ManticoreRising/logs/` | Logs (only with Debug on). |
| `Pictures/Manticore RISING/` | Screenshots. |

**Clear data** in Android's app settings only removes the caches (they are rebuilt on the next loads); your progress
stays in `userdefaults.txt`.

Known limitations
----------------

- Game Center, achievements and leaderboards do not work (the button is hidden).
- Voices are in English only.
- On a Snapdragon 865 the heaviest Survival waves run at about 45–50 fps at the 60 fps setting.
- Not tested yet on Android TV devices, low-RAM devices or other aspect ratios.

Reporting bugs
----------------

Open an [issue](https://github.com/Alberwood/manticore-rising-android/issues) or ask on the Discord server, and include:

- device model and Android version;
- loader version;
- what happened and how to repeat it (screenshots help);
- the log: turn on **Settings → Debug**, repeat the problem and send the newest file from `ManticoreRising/logs`.

Credits
----------------

- **Deep Silver FISHLABS**, for Galaxy on Fire – Manticore RISING.
- The **Galaxy on Fire community on Discord** — [The Kaamo Club](https://discord.gg/the-kaamo-club-galaxy-on-fire-226528541368385536) — for the support and testing.
- **Eight**, for providing the game for study.
- **Alberwood**, author of the loader.

---

<sub>Galaxy on Fire and Manticore are trademarks of Deep Silver FISHLABS / Koch Media GmbH. This project is not affiliated
with, endorsed by or sponsored by them, and it does not distribute any game file. The authors do not promote or condone
piracy: use your own, legally obtained copy of the game.</sub>
