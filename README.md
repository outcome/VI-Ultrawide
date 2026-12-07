# VI-Ultrawide

A drop-in `dxgi.dll` that brings ultrawide and any-resolution support to GTA VI (v1.0.2.1), with a properly scaled HUD. It is made for VIctory and its forks and changes nothing in VIctory itself.

<p align="center">
  <img src="docs/21x9-hud.jpg" width="100%" alt="21:9, 3440x1440, first person at the wheel with the HUD">
  <img src="docs/32x9-hud.jpg" width="100%" alt="32:9, 5120x1440, first person at the wheel with the HUD">
  <br>
  <sub>3440x1440 (v0.1.4) &amp; 5120x1440 (v0.1.5) · 7900XTX, 9950X3D · run on <a href="https://git.disroot.org/bonaza/breakwater-victory-7900xtx">bonaza/breakwater-victory-7900xtx</a> · unreleased first-person mod, 1.5x FOV</sub>
</p>

<details>
<summary><b>21:9 Previews</b></summary>
<br>

<p align="center">
  <img src="docs/21x9-boat.jpg" width="100%" alt="21:9, 3440x1440, driving the boat">
</p>
<p align="center">
  <img src="docs/21x9-dpad.jpg" width="100%" alt="21:9 D-pad held">
</p>
<p align="center">
  <img src="docs/21x9-pause.jpg" width="100%" alt="21:9 pause menu">
</p>
<p align="center">
  <img src="docs/21x9-settings.jpg" width="100%" alt="21:9 settings">
</p>
<p align="center">
  <img src="docs/21x9-help.jpg" width="100%" alt="21:9 help">
</p>
<p align="center">
  <img src="docs/21x9-cutscene.jpg" width="100%" alt="21:9 cutscene">
</p>
<p align="center"><sub>3440x1440 · 7900XTX, 9950X3D · run on <a href="https://git.disroot.org/bonaza/breakwater-victory-7900xtx">bonaza/breakwater-victory-7900xtx</a> · v0.1.2</sub></p>

</details>

<details>
<summary><b>32:9 Previews</b></summary>
<br>

<p align="center">
  <img src="docs/32x9-boat.jpg" width="100%" alt="32:9, 3840x1080, driving the boat">
</p>
<p align="center">
  <img src="docs/32x9-dpad.jpg" width="100%" alt="32:9 D-pad held">
</p>
<p align="center">
  <img src="docs/32x9-pause.jpg" width="100%" alt="32:9 pause menu">
</p>
<p align="center">
  <img src="docs/32x9-settings.jpg" width="100%" alt="32:9 settings">
</p>
<p align="center">
  <img src="docs/32x9-help.jpg" width="100%" alt="32:9 help">
</p>
<p align="center">
  <img src="docs/32x9-cutscene.jpg" width="100%" alt="32:9 cutscene">
</p>
<p align="center"><sub>3840x1080 · 7900XTX, 9950X3D · run on <a href="https://git.disroot.org/bonaza/breakwater-victory-7900xtx">bonaza/breakwater-victory-7900xtx</a> · v0.1.2</sub></p>

</details>

<details>
<summary><b>8K &amp; 64:9 Previews</b></summary>
<br>

<p align="center">
  <img src="docs/8k-native.jpg" width="100%" alt="7680x4320 native">
</p>
<p align="center"><sub>7680x4320, rendered natively (not upscaled) · 7900XTX, 9950X3D · run on <a href="https://git.disroot.org/bonaza/breakwater-victory-7900xtx">bonaza/breakwater-victory-7900xtx</a> · v0.1.2</sub></p>

<p align="center">
  <img src="docs/7680x1080-boat.jpg" width="100%" alt="7680x1080, driving the boat">
</p>
<p align="center">
  <img src="docs/7680x1080-pause.jpg" width="100%" alt="7680x1080 pause menu">
</p>
<p align="center">
  <img src="docs/7680x1080-iguana.jpg" width="100%" alt="7680x1080, iguana cutscene">
</p>
<p align="center"><sub>7680x1080 (64:9) · 7900XTX, 9950X3D · run on <a href="https://git.disroot.org/bonaza/breakwater-victory-7900xtx">bonaza/breakwater-victory-7900xtx</a> · v0.1.2</sub></p>

</details>

## Features

- **Automatic resolution**: runs at your monitor's resolution out of the box (`auto_res`).
- **Any resolution and aspect**: 640x360 up to 7680x4320, so 16:9, 21:9, 32:9, 16:10, 4:3 and more (`res_x`, `res_y`).
- **Field of view (FOV) scaling**: 3D and cutscenes use the real aspect, so nothing is stretched. `fov_scale` widens or narrows it.
- **Proper UI adjustment**: the HUD, minimap, D-pad markers and menus keep their 4K proportions and sit in the right place at any resolution. `hud_scale` makes them smaller or larger.
- **Native rendering**: optionally turn off upscaling for a sharper picture — the game's built-in upscaler alone, or all game and VIctory upscaling including a fork's FSR 4 patch (`disable_upscaling`).
- **Borderless fullscreen**: fitted to the monitor with black bars, or stretched (`borderless_fullscreen`, `scale_to_fit`, `stretch_to_fit`).

## Tested on

| Fork | Result | OS | Hardware |
|---|---|---|---|
| [bonaza/breakwater-victory-7900xtx](https://git.disroot.org/bonaza/breakwater-victory-7900xtx) | 3440x1440, 3840x1080, 5120x1440, 7680x1080, 7680x4320 | Arch | 7900XTX |
| [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) | 3440x1440, 5120x1440; DLL Loader and manual install | Arch | 7900XTX |
| [Tim-van-Oudheusden/VIctory-xmem-RDNA3](https://github.com/Tim-van-Oudheusden/VIctory-xmem-RDNA3) | 3440x1440; DLL Loader | Arch | 7900XTX |
| [dfmbrollins/victory-linux-nvidia](https://github.com/dfmbrollins/victory-linux-nvidia) | 3440x1440; DLL Loader | Arch | RTX 3060 |
| [kroeeee-eeee/VIctory-Linux-Proton-Wine-7900XT-XTX](https://github.com/kroeeee-eeee/VIctory-Linux-Proton-Wine-7900XT-XTX) | 3440x1440 | CachyOS | 7900XTX |
| [louketa/paulistalow](https://github.com/louketa/paulistalow) | 5120x1440 | Windows | RTX 5090 |
| [CNF / larp](https://radicle.network/nodes/iris.radicle.network/rad:z2tadPKSM3uTodtWFW6Fxwco7aksS) | 3440x1440; DLL Loader; world, pause menu, map with panning, `hud_scale` and `fov_scale` | Arch (Proton) | RTX 3060 |
| [lobomfz/pengvin](https://github.com/lobomfz/pengvin) (private for now), `fast` branch | 3440x1440; DLL Loader; world, pause menu, map with panning (see *Forks with their own launcher*) | Arch (Proton) | RX 7900 XTX |
| [gamingwithhomie's larp fork](https://github.com/gamingwithhomie) | 3440x1440; DLL Loader; patched (128), world, pause menu, map | Arch (Proton) | RTX 3060 |
| [ProjectLeonida/mandy](https://github.com/ProjectLeonida/mandy) (Leonida) | 3440x1440; DLL Loader; world, pause menu, map with panning, `hud_scale` and `fov_scale` (see *Forks with their own launcher*) | Arch (Proton) | RTX 3060 |

## Install

The DLLs go next to the fork executable you actually launch, **not normally in the GTA VI game folder**. For VIctory-xmem, VIctory-xmem-RDNA3 and victory-linux-nvidia, that is `target/x86_64-pc-windows-msvc/release/`, next to the fork's `victory.exe`.

### Option 1: DLL Loader (recommended)

Use [VI-DLL-Loader](https://github.com/outcome/VI-DLL-Loader) when you want to enable/disable VI-Ultrawide without moving DLLs, or run it alongside other mods.

1. Download `winmm.dll` from VI-DLL-Loader and `dxgi.dll` from VI-Ultrawide.
2. Copy `winmm.dll` next to the fork executable. Put VI-Ultrawide's `dxgi.dll` in `DLL_Loader/dlls/` beside it and rename it to `VI-Ultrawide.dll`:
   ```text
   victory.exe
   winmm.dll
   DLL_Loader/
     dlls/
       VI-Ultrawide.dll
   ```
3. **Linux/Proton:** add `winmm=n,b` to the fork's existing `WINEDLLOVERRIDES`; keep its `d3d12`, `d3d12core`, `dxgi` and `d3dcompiler_47` overrides. For the xmem-family forks whose `run.sh` accepts overrides as its last argument, launch with:
   ```sh
   ./run.sh play 'WINEDLLOVERRIDES=mmdevapi=b;d3d12,d3d12core,dxgi=n;d3dcompiler_47=n,b;winemenubuilder.exe=d;winmm=n,b'
   ```
   For other Proton forks, append `winmm=n,b` to their existing override string instead. **Windows:** no override is needed.
4. Start the game. `DLL_Loader/DLL_Loader.log` should say `VI-Ultrawide.dll: loaded`. Edit `DLL_Loader/config.ini` to enable or disable it, and `DLL_Loader/configs/uw-options.ini` to change its options.

### Option 2: Manual install

Use this for a single-mod installation without the loader. The manual proxy must be named **`dxgi.dll`**; this build does not export the functions needed to work as `winmm.dll` or `xinput1_4.dll`.

1. Copy `dxgi.dll` next to the fork executable (for the xmem-family forks, the `target/x86_64-pc-windows-msvc/release/` path above).
2. **Linux/Proton:** keep the fork's native Direct3D overrides and make DXGI native. For the xmem-family forks, launch with:
   ```sh
   ./run.sh play 'WINEDLLOVERRIDES=mmdevapi=b;d3d12,d3d12core,dxgi=n;d3dcompiler_47=n,b;winemenubuilder.exe=d'
   ```
   Their usual `dxgi=n` is sufficient; no `winmm` override is used by a manual install. For other Proton forks, append `dxgi=n,b` to their existing overrides without removing entries such as `d3d12,d3d12core=n`. The mod warns at startup if Wine loaded its builtin `d3d12.dll` instead of vkd3d-proton. **Windows:** no override is needed.
3. Start the game. It runs at your monitor's resolution, and `uw-options.ini` is created next to `dxgi.dll`. Edit it and restart to change anything.

### Forks with their own launcher

The loader and the DLL go next to the fork's own executable in every case; what differs is how each fork is started.

- **CNF (larp):** the executable is `larp.exe` (`target/x86_64-pc-windows-msvc/release/` after `./build.sh`). Put `winmm.dll` and `DLL_Loader/` beside it and start it through CNF's launcher, which keeps its own `d3d12`/`dxgi` overrides and adds yours:
  ```sh
  GAME_DIR=/path/to/game WINEDLLOVERRIDES='winmm=n,b' LARP_EXE=/path/to/larp.exe ./launch-linux.sh
  ```
- **Mandy (Leonida):** the executable is `leonida.exe` (`d3d12/target/x86_64-pc-windows-msvc/release/`). It imports `dxgi.dll`, and Wine's built-in one often cannot load on Linux (`libvkd3d-*` not found), so also copy Proton's DXVK `dxgi.dll` (`<Proton>/files/lib/wine/dxvk/x86_64-windows/dxgi.dll`) beside `leonida.exe` and use `WINEDLLOVERRIDES='d3d12,d3d12core=n;dxgi=n,b;winmm=n,b;mmdevapi=b;winemenubuilder.exe=d'`. Start it as `wine leonida.exe run <game>/game_scarlett_master.exe --execute --console series-x` with its `LEONIDA_*` settings. On Windows nothing extra is needed.
- **PengVIn:** pass the overrides to its `run.sh` like the xmem-family forks: `./run.sh play 'WINEDLLOVERRIDES=mmdevapi=b;d3dcompiler_47=n,b;winmm=n,b;winemenubuilder.exe=d'`. Its first start precompiles the shaders (a long wait), and the game needs a lot of free RAM. Tested on the `fast` branch (AMD). The NVIDIA `kowalski-work` branch crashes by itself, with or without this mod ([lobomfz/PengVIn#882](https://github.com/lobomfz/PengVIn/issues/882)). The pause menu's highlight bar draws as a see-through outline until the menu has input focus (it did the same with identical settings, so it is the game's focus state, not the mod).
- **gamingwithhomie's larp fork:** same install as CNF. Its launcher refuses a cache inside the source tree, so run `larp.exe` directly under Proton with `LARP_SHADER_REPLACE` pointing at the built `target/shader-replace` folder and `WINEDLLOVERRIDES='d3d12,d3d12core=n;dxgi=n,b;d3dcompiler_47=n,b;mmdevapi=b;winmm=n,b;winemenubuilder.exe=d'`.

To uninstall a manual install, delete `dxgi.dll` and `uw-options.ini`. For a loader install, disable `VI-Ultrawide.dll` in `DLL_Loader/config.ini`, or remove it from `DLL_Loader/dlls/`; remove `winmm.dll` only if you do not use other loaded mods.

## Options (`uw-options.ini`)

| Key | Value | Effect |
|---|---|---|
| `auto_res` | `true` (default) / `false` | while `res_x` and `res_y` are empty, use the monitor's resolution |
| `res_x`, `res_y` | pixels; set both or neither | output resolution (overrides `auto_res`) |
| `borderless_fullscreen` | `true` / `stretch` / `false` | borderless window over the monitor: `true` keeps the picture's shape (black bars when it differs from the monitor), `stretch` fills the monitor |
| `scale_to_fit` | `true` / `false` | scale the game window to fit the monitor keeping its aspect ratio (black bars if shapes differ), whether the game's resolution is smaller or larger than the screen |
| `stretch_to_fit` | `true` / `false` | stretch the game window to fill the monitor (even if that distorts the aspect ratio), whether smaller or larger than the screen |
| `fov_scale` | 0.5 - 2 | camera FOV multiplier |
| `hud_scale` | 0.8 - 2 | HUD and menu size: empty or `1` = 4K proportions, `0.8` = 20% smaller, `2` = twice as large |
| `loading_art` | `fit` (default) / `fill` | loading screen artwork on screens that are not 16:9: `fit` shows the whole picture with black bars at the sides, `fill` zooms it to fill the screen as the game does (top and bottom cut off) |
| `disable_upscaling` | `full` / `game` / `off` (default) | `full` disables all game and VIctory upscaling (FSR, DLSS, including a fork's FSR 4 renderer patch; leaves external mods alone), `game` only the game's own built-in upscaling: sharper, heavier on the GPU. Old `disable_fsr = true` migrates automatically |
| `ignore_gamever` | `true` / `false` (default) | `true` also patches a game version the mod was not made for (every changed byte is still checked first; nothing is patched if they differ) |

Old ini files gain the new options automatically on the next start; your values are kept.

## Known issues

- On PengVIn, parts of the UI can draw see-through, for example the pause menu's highlight bar as an outline. With identical settings I saw it both solid and see-through, so it looks like the game's focus state rather than the mod, but it is not fully explained.
- On screens wider than 16:9, some title cards are stretched horizontally (chapter titles, "Just Like Paradise") and the intro cutscene is stretched.
- The intro cutscene can jitter on some forks (seen on the 7900XTX fork).
- Rendering 7680x4320 natively (`disable_upscaling = full`), the lighting below pixel row 4096 (the bottom 224 rows) is not covered by the wide-render lighting fix.
- On my system (7900XTX with 24 GB VRAM, 32 GB RAM, Arch, breakwater), 7680x4320 native (`disable_upscaling = full`) crashes while loading: the GPU runs out of video memory. v0.1.4 does the same.

## To-Do

- Toggleable black bars
- Fix the stretched title cards and intro cutscene on ultrawide
- Test on more forks and on Windows

## Feedback

Issues are very welcome and appreciated: bugs, broken UI, crashes, or results on a fork, GPU or resolution not listed above. Please [open an issue](https://github.com/outcome/VI-Ultrawide/issues) with your fork, GPU, resolution and `uw-options.ini`, plus a screenshot if something looks off.

## Build

```
cargo xwin build --release   # on Linux (cargo install cargo-xwin); plain cargo build --release on Windows
```

Output: `target/x86_64-pc-windows-msvc/release/dxgi.dll`. The version info needs mingw's `x86_64-w64-mingw32-windres`.

To add a fix: one function in `src/patches.rs`, one key in `src/options.rs`, rebuild, copy the dll.
