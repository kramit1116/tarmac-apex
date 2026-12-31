<p align="center"><img src="pictures/logo.png" width="620" alt="Tarmac Apex"></p>

An arcade racing game with drifts, nitro, barrel rolls and 360 spins, for Windows, Linux and Android. Race your friends online or play the career alone. Free to play, no ads, and no internet needed except for online races.

## Download

| System | File |
|---|---|
| Windows 10 or 11, 64-bit | [TarmacApex-windows-v1.0.0.zip](https://github.com/kramit1116/tarmac-apex/releases/download/v1.0.0/TarmacApex-windows-v1.0.0.zip) |
| Linux, 64-bit | [TarmacApex-linux-v1.0.0.tar.gz](https://github.com/kramit1116/tarmac-apex/releases/download/v1.0.0/TarmacApex-linux-v1.0.0.tar.gz) |
| Android, 64-bit and 32-bit ARM | [TarmacApex-android-v1.0.0.apk](https://github.com/kramit1116/tarmac-apex/releases/download/v1.0.0/TarmacApex-android-v1.0.0.apk) |

- **Windows:** unpack the zip, then start `TarmacApex.exe`. Windows may warn about an unknown publisher, because the file is not signed: click "More info", then "Run anyway".
- **Linux:** unpack the archive, then run `./TarmacApex.x86_64`.
- **No more searching for the file:** at the first start, press "Add to the desktop" on the main page (Windows: desktop and Start menu) or "Add to your apps" (Linux: list of apps). Settings > Game takes it away again. Unpack the game to a place where it can stay before you do that.
- **Android:** open the APK and allow your browser or file manager to install apps when asked. It installs over an older version.

The first start prepares the graphics and takes longer than the next ones. The main page shows when a new version is out. Version 0.16.0 fetches 1.0.0 by itself (Settings > Updates, about 6 MB), older versions have to be replaced by a file from here. Money, cars and lap times stay, the career begins anew.

Too slow? Choose a lower level in Settings > Picture, and start the game again after changing to Low. If the game hangs or closes itself, open it again: it notices, and then draws in another way. The loading screen names the way in use (Vulkan, OpenGL or a careful mode).

![A race on Ember Island](pictures/1.jpg)

| | |
|---|---|
| ![Shockwave nitro on Neon River](pictures/2.jpg) | ![An avalanche on Snowline Pass](pictures/3.jpg) |
| ![Police helicopter on Red Mesa Highway](pictures/7.jpg) | ![Jump on Ember Island](pictures/6.jpg) |
| ![Bullet train on Sakura Express](pictures/8.jpg) | ![Volcano Escape](pictures/9.jpg) |
| ![Career](pictures/4.jpg) | ![The Koenigsegg Jesko in the garage](pictures/5.jpg) |

## In the game

- Seven tracks of 5 to 10.5 km: Sunset Coast, Neon River (Shanghai at night), Snowline Pass (Himalaya), Red Mesa Highway (a desert canyon), Ember Island (a jungle volcano), Volcano Escape (from the crater to the harbour) and Sakura Express (Japan in spring)
- Two or three roads side by side in many places, and roads in the sky that you reach with a jump. Steer in the air to choose where you land
- An avalanche, collapsing bridges, a falling tower of rock, an eruption and a bullet train, just as you arrive
- Fifteen real cars from BMW, Lamborghini, Ferrari, Koenigsegg, Bugatti and Ultima, ranked by their real top speeds, with upgrades, visible damage and their own engine sounds. Paint, finish, designs and numbers are yours to choose
- Four kinds of races: classic, ghost, slipstream and ghost slipstream
- Police chases, if you want them: cars that push and block, and a helicopter whose rockets you have to dodge
- A career in seven chapters with 56 events on every map: races, ghost and slipstream races, time trials, knockdowns, test drives, getaways and police hunts. Each chapter ends with a duel, and the prize is the boss's car
- Online races for up to ten players
- Seven opponents, three difficulty levels, 1 to 5 laps
- Your own music from any folder, next to the songs of the game
- Keyboard, gamepad and touch controls, with adjustable steering

## Playing online

Press ONLINE and write your name. One of you creates a room and sends the four-letter code to the others, who enter it and press JOIN. Everybody needs the same version of the game. The server sleeps when nobody plays, so the first one to connect may wait up to a minute.

The host chooses the track and whether the police takes part. The server passes on names, cars and positions during a race and stores nothing. Its code is at [tarmac-apex-server](https://github.com/kramit1116/tarmac-apex-server).

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Accelerate | by itself (Settings > Driving), or W or Up | the same, or right trigger |
| Steer | A D or Left Right | Left stick |
| Brake | S or Down | Left trigger |
| Drift (fills nitro) | hold S and steer | left trigger + stick |
| 360 spin | tap S twice | tap left trigger twice |
| Nitro | Space | A |
| Roll in the air | Shift and steer | X + stick |
| Change the camera | C | |
| Pause | Esc | Start |

On a phone the car accelerates by itself; steer, drift and nitro are on the screen.

## State of this version

Version 1.0 has been played on Windows, Linux and Android, also online. Gamepads and phones with little memory are the least tested parts, so please report problems under Issues.

Music, sounds and textures by others are listed in [CREDITS.md](CREDITS.md), and the licences of the software in the game in [LICENCES.txt](LICENCES.txt). The source code is not part of this repository.
