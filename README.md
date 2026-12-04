# A2O Vita — Audition 2 (offline) for PS Vita

A from-scratch-buildable PS Vita port with the pixel-exact PC Audition 2 UI skin
(title, song select, **settings**, and results all use the real Au2 textures).

## Build it on GitHub (no toolchain on your PC)

1. Create a new, empty GitHub repo.
2. Drop **everything in this folder** into the repo root and push (or upload via the web UI).
3. Open the **Actions** tab. The `build-vita` workflow runs automatically on push.
4. When it finishes, open the run → **Artifacts** → download **A2OVita** → unzip to get
   `A2OVita.vpk`.

The build runs inside the official `vitasdk/vitasdk` container, so it needs nothing installed
locally. To rebuild on demand later, use **Actions → build-vita → Run workflow**.

### Building locally instead (optional)
Needs the [VitaSDK](https://vitasdk.org) toolchain plus `vitaGL vitashark math-neon sdl2` via `vdpm`.
```
export VITASDK=/usr/local/vitasdk
cd vita && mkdir build && cd build
cmake .. && make -j
# -> A2OVita.vpk
```

## Install on the Vita

1. Copy `A2OVita.vpk` to the Vita and install it with **VitaShell** (it appears on the LiveArea).
2. Create the data folder `ux0:data/A2V/` and put your game data there:
   - `songs/` (your `.ogg` tracks), plus `songs.txt`, `stages/`, `stages.txt`,
     `avatar_power/`, `hud/`, `sfx/` — the same layout the game expects.
   - **`au2/`** — copy the `au2/` folder from this repo into `ux0:data/A2V/au2/`.
     This is what makes the UI pixel-exact. Without it, the game falls back to the
     built-in Frutiger-Aero UI (still fully playable).

So the final layout on the Vita is:
```
ux0:data/A2V/
  songs/ ...            your tracks
  stages/  stages.txt
  avatar_power/  hud/  sfx/
  au2/
    login_background.dds   (title splash)
    window_13.dds          (song-select table)
    popup_21.dds           (settings dialog)
    window_08.dds          (results / SCORE table)
  settings.txt             (auto-created on first run; see below)
```

## Settings (no rebuild needed)

The game writes `ux0:data/A2V/settings.txt` on first run. Edit it in any text editor:
```
cel 1       # 1 = toon shading on,  0 = off
outline 1   # 1 = toon outline on,  0 = off
```
The in-game **Options** screen (the purple "Game Settings" dialog) also flips these — tap the
Toon / Outline rows, or press Square (toon) / X (outline). Both routes save to the same file.

## What's in this repo
- `src/` — the whole engine (`a2v.c`) + stb libs, bundled font and victory jingle.
- `vita/` — `CMakeLists.txt` and the LiveArea assets (icon, background, startup).
- `au2/` — the four real PC Au2 UI textures.
- `.github/workflows/build-vita.yml` — the GitHub Actions build.

## Credits
Au2 UI textures are from Audition 2 and belong to their respective owners; included here for
personal offline use.
