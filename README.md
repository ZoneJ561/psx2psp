# PSX2PSP

<img src="logo.png" alt="PSX2PSP logo" width="480">

PSX2PSP is a native PSP homebrew app that packs your PlayStation 1 BIN/CUE disc images into an EBOOT.PBP directly on the PlayStation Portable.

## Download

[Download PSX2PSP v0.2.4 for PSP](https://github.com/ZoneJ561/psx2psp/releases/download/v0.2.4/PSX2PSP-PSP-install.zip)

The ZIP contains the app, artwork lookup indexes, HTTPS certificates, and license notices. It does not contain games or a `BASE.PBP`.

## Built-in App Updates

PSX2PSP can update itself over PSP WiFi. Open **Update App**, choose a saved network profile, and press Cross. After an update finishes, exit to the XMB and relaunch the app. The previous EBOOT is kept as `EBOOT.PBP.bak`.

## About PSX2PSP

PSX2PSP reads BIN/CUE images on the PSP, detects the game ID and title when possible, and writes a compressed PS1 EBOOT to `<selected output folder>/<GAME_ID>/`. It supports one to five discs in a selected order.

A compatible `BASE.PBP` is required to supply PS1 boot resources. The app does not include one.

## Features

### Disc Packing

- One to five CUE sheets, with disc reordering before conversion.
- Multi-file BIN/CUE input with data and audio tracks.
- Compression levels 0, 1, 5, and 9, with streaming conversion to limit RAM use.
- Output folder picker with folder creation on the PSP.
- Existing output EBOOTs are protected from overwrite.

### Titles And Artwork

- Detects the game ID from the disc and looks up a title in the bundled PS1 index.
- Lets you edit the game ID and title before conversion.
- Supports custom `ICON0.PNG` and `PIC1.PNG` files.
- Can look up and download matching artwork over WiFi after a disc is selected.

### PSP Hardware

- Native PSP application for PSP-2000, PSP-3000, and PSP Go with suitable custom firmware.
- Browses Memory Stick (`ms0:/`) and PSP Go internal storage (`ef0:/`).
- Uses expanded memory where supported by the custom firmware.
- Checks downloaded app updates before replacing the installed EBOOT.

## Getting Started

1. Download the PSP install ZIP above and extract it.
2. Copy `PSP/GAME/PSX2PSP/` to the same path on your Memory Stick, or to `ef0:/PSP/GAME/PSX2PSP/` on PSP Go.
3. Put a compatible, unencrypted, already converted single-disc custom PS1 EBOOT beside the app as `BASE.PBP`. Use a file you are authorized to use.
4. Put your BIN/CUE files on PSP storage, then launch PSX2PSP from the XMB Game menu.
5. Choose **Discs / order**, check the detected title and ID, select artwork and compression, then open **Output folder**. Press Start to use the displayed parent folder.
6. Choose **CONVERT**. PSX2PSP creates a game ID folder inside your selected output folder.

## Important Notes

- Supply your own game images, artwork, and compatible `BASE.PBP`. No game data is distributed here.
- A repaired multi-disc EBOOT launched on PSP hardware. Multi-disc output produced entirely by the app still needs hardware testing.
- The output folder picker has been reported working on PSP hardware. Choose `PSP/GAME/` or a compatible category folder if the converted game should appear in the XMB.
- The app updater has been reported working on PSP hardware. Online artwork depends on a compatible WiFi connection and a matching game entry.
- PSX2PSP is independent homebrew and is not affiliated with Sony.

## Project Updates And Support

- Follow the creator on Instagram: [@god1ynigga](https://www.instagram.com/god1ynigga/)
- Support development: [Venmo](https://venmo.com/u/godlynigga)

## About This Repository

This public repository hosts PSX2PSP release downloads and the small manifest used by the PSP updater. The source code is maintained in a separate private repository.

The disc format compatibility work uses values from [pop-fe](https://github.com/sahlberg/pop-fe) under LGPL-2.1; its license notice is included in the install ZIP. Artwork lookup uses data from the [LaunchBox Games Database](https://gamesdb.launchbox-app.com/), with its bundled license notice included in the ZIP.
