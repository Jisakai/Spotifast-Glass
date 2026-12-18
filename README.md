# Spotifast Glass

An unofficial Windows 11 x64 build of [Spotifast 0.18.0](https://github.com/crmne/spotifast/tree/v0.18.0) by Carmine Paolino. It adds a dark acrylic window, a neutral silver palette and a single row of custom window controls.

## Start here

1. Download **Spotifast-Glass-Windows-x64.zip** from [Releases](https://github.com/Jisakai/Spotifast-Glass/releases/latest) and extract it to a new folder.
2. If Spotifast is running, quit it from the system tray. Closing its window may leave it running.
3. Open **spotifast.exe**. The build is unsigned. It uses the normal Spotifast profile on your PC.
4. Choose **System** with no custom palette for the built-in glass appearance. Enable **Custom title bar** in Appearance for the round controls. Press **F11** to toggle borderless fullscreen or **Esc** to leave it.

Leave **Transparency effects** enabled in Windows Settings → Personalization → Colors. For a selectable preset, copy **Ember Glass.json** into `%APPDATA%\paolino\spotifast\config\themes` and restart. The JSON alone cannot enable acrylic in stock Spotifast.

This build omits MilkDrop and Soloist native visualization capture. To switch back, quit Glass from the tray and open the original app.

## Build from source

Start with the upstream v0.18.0 source. Apply **glass.patch** from the root with `git apply`, then copy **Ember Glass.json** to **assets/ember-glass.json**. With the upstream Windows build prerequisites installed, run `cargo build --release --locked --no-default-features --bin spotifast`. The patch and theme are MIT licensed. See LICENSE.txt for the original notice.
