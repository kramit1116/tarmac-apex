<p align="center"><img src="pictures/logo.png" width="620" alt="Tarmac Apex"></p>

An arcade racing game with drifts, nitro, barrel rolls and 360 spins, for Windows, Linux and Android. Race your friends online or play the career alone. Free to play, no ads, and no internet needed except for online races.

## Download

| System | File |
|---|---|
| Windows 10 or 11, 64-bit | [TarmacApex-windows-v0.11.0.zip](https://github.com/kramit1116/tarmac-apex/releases/download/v0.11.0/TarmacApex-windows-v0.11.0.zip) |
| Linux, 64-bit | [TarmacApex-linux-v0.11.0.tar.gz](https://github.com/kramit1116/tarmac-apex/releases/download/v0.11.0/TarmacApex-linux-v0.11.0.tar.gz) |
| Android, 64-bit ARM | [TarmacApex-android-v0.11.0.apk](https://github.com/kramit1116/tarmac-apex/releases/download/v0.11.0/TarmacApex-android-v0.11.0.apk) |

- **Windows:** unpack the zip, then start `TarmacApex.exe`. Windows may warn about an unknown publisher, because the file is not signed: click "More info", then "Run anyway".
- **Linux:** unpack the archive, then run `./TarmacApex.x86_64`.
- **Android:** open the APK and allow your browser or file manager to install apps when asked. It installs over an older version and keeps your progress.

The first start prepares the graphics and takes longer than the next ones. Later versions are downloaded inside the game: the main page shows when one is out, and Settings > Updates looks for one at any time.

Computers need a graphics card that supports Vulkan. Too slow? Choose a lower level in Settings > Graphics, and start the game again after changing to Low.

![Nitro on Sunset Coast](pictures/1.jpg)

| | |
|---|---|
| ![Police chase on Red Mesa Highway](pictures/7.jpg) | ![Red Mesa Highway](pictures/8.jpg) |
| ![Neon River at night](pictures/2.jpg) | ![Snowline Pass](pictures/3.jpg) |
| ![Career](pictures/4.jpg) | ![Garage](pictures/5.jpg) |

## In the game

- Four tracks: Sunset Coast, Neon River (Shanghai on a rainy night) and Snowline Pass (Himalaya) with three side routes each, and Red Mesa Highway, a 10.5 km canyon with twelve
- Police chases, if you want them: cars that push and block, and a helicopter whose rockets you have to dodge
- Online races for up to ten players, and a career with 30 events: races, time trials and knockdowns
- Twelve cars with upgrades, visible damage and their own engine sounds
- Seven opponents, three difficulty levels, 1 to 5 laps
- Your own music from any folder, next to the songs of the game
- Keyboard, gamepad and touch controls, with adjustable steering

## Playing online

Press ONLINE and write your name. One of you creates a room and sends the four-letter code to the others, who enter it and press JOIN. Everybody needs the same version of the game. The server sleeps when nobody plays, so the first one to connect may wait up to a minute.

The host chooses the track and whether the police takes part. The server passes on names, cars and positions during a race and stores nothing. Its code is at [tarmac-apex-server](https://github.com/kramit1116/tarmac-apex-server).

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Accelerate | W or Up | Right trigger |
| Steer | A D or Left Right | Left stick |
| Brake | S or Down | Left trigger |
| Drift (fills nitro) | hold S and steer, keep W | left trigger + stick |
| 360 spin | tap S twice | tap left trigger twice |
| Nitro | Space | A |
| Roll in the air | Shift and steer | X + stick |
| Change the camera | C | |
| Pause | Esc | Start |

On a phone the car accelerates by itself; steer, drift and nitro are on the screen.

## State of this version

This is an early version. It has been played on Linux and Android, also online. The Windows file and the gamepad controls are the least tested parts, so please report problems under Issues.

Made with Godot 4.8. Music, sounds and textures by others are listed in [CREDITS.md](CREDITS.md), and the licences of the engine in [LICENCES.txt](LICENCES.txt). The source code is not part of this repository.
