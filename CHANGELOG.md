# Changelog

## Unreleased

### Fixed
- On 32:9 (and other aspects that are not near a preset), `fov_scale = 1` was fish-eyed (#25). The game divides the FOV by the nearest entry of its 8-aspect preset table, and 32:9 (3.5556) snaps to 16:9 (1.7778), doubling the camera FOV; with the real aspect as the divisor the FOV stays unchanged (as at 16:9, and as `fov_scale = 0.5` did at 32:9). 21:9 screens that already matched a preset keep their FOV; 3440x1440 drops by 2.3%.
- The action picker (coffee machine, fridge and storage, weights, store clerk, gas station, trunk) was cut off or gone with the Safe Zone sliders lowered, most of all with `safezone_min_x = 0.5` on 32:9 (#24, thanks to Nucume for finding its safe-zone frame). The picker shares that frame with the in-world prompts but is placed and clipped in full-screen coordinates; it now always gets the whole screen, and the prompts alone keep the safe zone. Applied past 16:9, and at any aspect with `safezone_min_x` / `safezone_min_y` set. If you run a separate workaround for this, remove it.

## v0.1.11

### Added
- `safezone_min_x` / `safezone_min_y` (#16, thanks to Defenex): lower the in-game Settings -> Display -> Safe Zone floor from `0.93` per axis, so the HUD can be pulled in toward the centre on ultrawide and super-ultrawide screens (`safezone_min_x = 0.5` centres it to 16:9 on 32:9). Covers the HUD aspect request in #17. Checked in game on CNF at 3840x1080.

### Fixed
- At resolutions exactly 2160 tall that are not 16:9 (5120x2160, 5160x2160), the pause map's cursor ring drifted to the right instead of the map scrolling under it (#19). The UI was left unscaled at that height; it is now laid out 1% smaller, which takes the same path as every other ultrawide size and keeps the ring centred.

## v0.1.10

### Fixed
- LarpCity (CNF) 1.2.4 and later exited at start with `Error: unexpected SDR mode` (#9, #11, #13, and likely the larp-dilih crash in #15). When larp's own `resolution` (in `data/7952987A/settings.ini`, or `LARP_RESOLUTION`) is set to anything but `default`, larp now sets the output itself: it patches the display mode for 3440x1440, 5120x1440 and 3840x1200 and refuses to start if another mod changed it, and for 16:9 sizes it keeps its window at that size, which squeezed VI-Ultrawide's wider picture back into 16:9 with black bars (#14). VI-Ultrawide now leaves the resolution, HUD and menus alone in that case and says so in the log; set `resolution = default` to use VI-Ultrawide's instead.
- LarpCity on the Series S profile keeps its window at most 1920x1080 when its resolution is `default`, which boxed a wider output into 16:9 (#10). There, VI-Ultrawide now fits its output inside 1920x1080 with the same shape (3440x1440 becomes 1920x804).
- PengVIn: Scaleform gradients and highlight bars (pause menu, panels) drew invisible or see-through at 3440x1440 with `disable_upscaling`. Every render target was sent to title memory first whenever the render-target heap grew; that is now done only when the heap hits its 4 GB cap (native 8K), as in PengVIn's built-in ultrawide.

## v0.1.9

### Fixed
- On the Xbox Series S profile in VIctory-xmem (and other forks that do not detour `frame_settings_mgr_apply`), v0.1.8 shifted the pause map icons left by `3840 / ui_width`. The Series S map hook now checks at runtime whether `frame_settings_mgr_apply` (`0x1D70C40`) was detoured (CNF's `ui_layout`), using `3840x2160` on CNF and the scaled UI size on VIctory forks so both align cleanly.

## v0.1.8

### Fixed
- On the Xbox Series S profile, the pause map's 3D terrain was drawn far off-screen and its icons/cursor were shifted horizontally (#8). Series S renders its UI and pause map into a separate UI plane using a `(2/3840, -2/2160)` ortho projection that already spans the plane; the UI projection hook (`ui_cave`) now skips Series S, and `pause_map` maps the scaled UI size to `3840x2160` on Series S so both terrain and icons align across ultrawide resolutions.

### Added
- Support for more forks: CNF (larp), PengVIn (`lobomfz/pengvin`) and Mandy (Leonida). CNF and PengVIn load the DLL through VI-DLL-Loader like the VIctory forks and are patched (128 patches) with no code change; CNF, Mandy, gamingwithhomie's larp fork and PengVIn's `fast` branch are checked in game at 3440x1440 (world, pause menu, map). On PengVIn the pause menu's highlight bar looks see-through until the menu has input focus; identical settings gave both looks, so it is not the mod. See the README table and install notes.

## v0.1.7

### Fixed
- The pause map's cursor ring and blips were shifted off their markers whenever `hud_scale` was set (v0.1.6 with `hud_scale = 1.2`, for example). The pause submenus were scaled with the 4K factor while the rest of the UI used the HUD's factor; they follow `hud_scale` now. Default settings are unchanged.

### Added
- `loading_art` (#6, thanks to exacting-hook, #7): on screens wider than 16:9 the loading screen artwork is no longer zoomed in. The loading screens are Scaleform movies set to NoBorder, which zooms the 16:9 stage until it covers the screen; the mod now shows them as ShowAll (the whole picture, centred) and clips each to its 16:9 stage, since their layers reach past it, so the sides are black bars. `loading_art = fill` keeps the game's zoom.

## v0.1.6

### Fixed
- On VIctory-NVIDIA forks (Darner and others) the mod crashed the game at startup (0xc0000005): the scan read game memory through raw pointers while the host reprotected pages on other threads. Memory is now read with `ReadProcessMemory`, which cannot fault, so a page that vanishes mid-scan just reads as unreadable.
- Large driver DLLs no longer end the patcher: on NVIDIA systems the shader compiler (`nvgpucomp64.dll`) can be bigger than the game and was taken for an unknown build, after which nothing was patched (or worse, with `ignore_gamever = true`, the DLL got patched and the game did not start). Only game executables are accepted now: a known build, an `.xbld` section, or an `.exe` export name.
- On forks that already rewrite the same game code (VIctory's `output_code`, grown pools, redirected screen rects), any byte mismatch made the mod patch nothing at all and the game stayed at 16:9. Already-patched states are accepted now: the existing bytes are replaced instead of refused, and a fork's grown back-buffer pool is kept, never shrunk.
- The DXGI proxy no longer calls a missing export if the system `dxgi.dll` lacks one; it forwards `CreateDXGIFactoryInternal` and `DXGIDeclareAdapterRemovalSupport` too, returning `E_FAIL` when the real export is absent.

### Added
- `disable_upscaling` (replaces `disable_fsr`, which still parses and migrates automatically): `full` turns off all game and VIctory upscaling (FSR, DLSS — including a fork's FSR 4 renderer patch, reverted in memory), `game` only the game's own built-in upscaling. Old ini files migrate on the next start and keep the user's value. Both modes also set `VICTORY_RENDER_SCALE=1`, so a fork whose host renders the title's frames itself (VIctory-xmem's upscaler defaults to 2/3) renders natively too.
- `scale_to_fit` / `stretch_to_fit`: scale or stretch the game window to the monitor whether the game's resolution is smaller or larger than the screen.
- With a resolution set, the mod clears `VICTORY_NATIVE_1440P` and `VICTORY_RENDER_1080P` so fork presets cannot fight the chosen output.
- On Linux/Proton, the mod warns at startup when Wine loaded its builtin `d3d12.dll` instead of vkd3d-proton (typically `WINEDLLOVERRIDES=dxgi=n,b` without `d3d12,d3d12core=n`).

### Changed
- The README now documents both [VI-DLL-Loader](https://github.com/outcome/VI-DLL-Loader) and manual installation, including the xmem-family Proton overrides and fork-specific DLL location.
- Added verified results for VIctory-xmem-RDNA3 and victory-linux-nvidia, and re-verified VIctory-xmem with v0.1.6.
- The README no longer links the taken-down VIctory source and the deleted VIctory-7900XTX fork.

## v0.1.5

### Fixed
- On forks that take more than 3 minutes before loading the game (VIctory-xmem preparing its pipelines), the mod gave up and patched nothing. It now waits up to 30 minutes.
- A hard dark band no longer covers the right side of very wide renders: the game's lighting stopped 4096 pixels from the left (5120x1440 and 7680x1080 with `disable_fsr = true`, or wider than 6144 with upscaling). The mod widens the game's lighting tiles, only for a render that wide; the area is now actually lit, which costs some GPU time.

## v0.1.4

### Fixed false virustotal detections
- A missing version info resource and unused standard-library code caused Bkav Pro (W32.Malware);
- Building the dll with the MinGW toolchain caused Google and Varist (W64/Kryptik.NZP.gen!Eldorado). It is built with the MSVC toolchain now.

### Fixed
- On screens wider than 16:9, the "LOAD SAVED GAME?" prompt is no longer stretched horizontally.
- On-screen prompts (such as a door or TV prompt) are no longer cut off near the edges of the screen with `disable_fsr = true`.
- On 4:3, the controller labels on Settings > Control Scheme no longer overlap the list, and the first tile on the pause menu's Progress tab is no longer cut off.

### Changed
- On screens narrower than 16:9 the UI is laid out at least 3840 wide, so it is a bit smaller than before (16:10 by 10%, 4:3 by 25%).

## v0.1.3

### Added
- **Game version check**: on anything but GTA VI v1.0.2.1 the mod logs `uw: invalid game version ...` and leaves the game alone. `ignore_gamever = true` patches anyway (every changed byte is still checked first).

### Fixed
- **Pause-menu map under UI scaling**: the cursor circle, icons and player marker are where they belong, follow panning, and markers are placed under the cursor.
- The map no longer jumps toward the top-left when switching 2D/3D while locked on the player.
- The map cursor ring is no longer offset on 4:3 and 16:10.
- Series S: the pause-menu map terrain is no longer stretched.
- Series S: crash on boot at 3440x1440.

### Known issues
- On-screen prompts can get cut off, then disappear, as they get close to the edge of the screen.
- On 4:3, the controller labels on Settings > Control Scheme overlap the list on the left.
- On 4:3, the first tile on the pause menu's Progress tab is cut off at the left edge.
- Some title cards and the intro cutscene are stretched on ultrawide.
- At 7680x1080, a lighting seam shows near the right edge in some outdoor cutscenes.
- GTA VI v1.0.2.1 only.

## v0.1.2

### Added
- **Automatic resolution** (`auto_res`, on by default): while `res_x`/`res_y` are empty, the game runs at your monitor's resolution, so a fresh install needs no setup.
- **Proper UI adjustment**: below 2160p the whole UI is laid out at 4K proportions, so the HUD, minimap, D-pad markers, pause menu, settings and help are the right size and in the right place on 16:9, 21:9, 32:9 and wider.
- **`hud_scale`** (0.8 - 2): makes the UI smaller or larger on top of that (`0.8` = 20% smaller, `2` = twice as large).
- **Native rendering** (`disable_fsr`): turns off the game's built-in upscaling (it renders at 2/3 of the resolution) for a sharper picture.
- **8K and very wide screens**: 7680x4320 (rendered natively) and 7680x1080 work. The output size, back-buffer pool, render-target heap and page pool grow when a resolution, native rendering or a scaled UI needs it.
- **Borderless fit or stretch**: `borderless_fullscreen = true` fits the picture to the monitor keeping its shape (black bars when the shapes differ), `stretch` fills the monitor.
- `CHANGELOG.md`, new README with previews for 21:9, 32:9, 64:9 and 8K.

### Removed
- **`patch_mode`**: the game is always patched in memory and its files are never touched. If an older version patched `game_scarlett_master.exe` on disk, v0.1.2 puts the original back from `game_scarlett_master.exe.bak-uw` on its first start. A leftover `patch_mode` line in your ini is ignored.

### Fixed
- **The UI is now nearly flawless below 2160p**: in v0.1.1 the HUD, minimap and menus kept their native-pixel layout and came out oversized on 1440p and 1080p screens. Gameplay HUD, D-pad view, pause menu, settings, help and the boot screen are now laid out as the game intends at 4K. The pause-menu map is the one exception (see Known issues).
- Options missing from an older ini are inserted in their proper place with their comments, not appended at the end.
- Native rendering and large UIs no longer crash in the render-target heap.

### Known issues
- Pause-menu map below 2160p: the cursor circle and icons are drawn offset and don't follow panning. A fix is in progress.
- Some title cards and the intro cutscene are stretched on ultrawide.
- At 7680x1080, a lighting seam shows near the right edge in some outdoor cutscenes.
- GTA VI v1.0.2.1 only.

## v0.1.1

### Added
- `patch_mode` option: `memory` (default) leaves the game file untouched, `exe` edits it on disk. Fixes conflicts with tools that check the game exe (e.g. foxhound).
- An existing `uw-options.ini` gets any missing options appended (with comments); your values are never changed.

### Changed
- README: clearer install step (the dll goes next to `victory.exe`).

## v0.1.0

First release: a drop-in `dxgi.dll` for VIctory with any resolution (640x360 - 7680x4320, `res_x`/`res_y`), the real aspect in 3D and cutscenes, borderless fullscreen and an FOV multiplier (`fov_scale`).
