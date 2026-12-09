# Nokia E72 (Symbian S60v3 FP2 / OS 9.3) — V-Shaped & Horseshoe Menu Mod (v3 Smooth Stop + 64 FPS)

Nokia E72's stock firmware omits the Trackster UI plugin required for **V-Shaped** (`AppShell_Track_V`) and **Horseshoe** (`AppShell_Track_H1`) menu views. This repository provides the complete package along with custom ARM/Thumb binary patches and layout optimizations for smooth, hitch-free performance on Nokia E72.

## Highlights & Technical Patches

1. **Smooth Stop — Deferred Sharp Redraw (`xntracksterfactory.dll`, `0x3672: beq -> nop`)**
   - Stock `CXnTracksterTicker::RunL` clears the `iIsScrolling` flag (`[r4 + 0x78]`) on the final landing frame, forcing synchronous high-res SVG rasterization *before* drawing the centered icon — causing a visible 1-frame stall right before stopping.
   - Patching `0x3672` (`02 d0` → `c0 46`) keeps `iIsScrolling = 1` on the landing frame so the icon settles immediately using the fast RAM bitmap cache, then schedules one final timer tick (~15 ms later) to silently swap in the crisp SVG icon.

2. **Center-Only SVG Rendering (`xntracksterfactory.dll`, `0x2696: beq 0x2742 -> bge 0x25f2`)**
   - Stock `CXnTracksterModel::GetBitmap` re-rasterizes SVGs for *all* visible surrounding small icons whenever scrolling stops, wasting CPU and making small icons look softer due to SVG anti-aliasing.
   - Patching `0x2696` (`d0 54` → `da ac`) routes all icons with `requestedZoom <= iDefaultCacheZoom` through the fast, sharp RAM bitmap downscale path (`0x25f2`), re-rendering SVG **only** for the enlarged center hero icon.

3. **64 FPS Hardware-Aligned Scrolling (`_S60-scroll-time = 14000`)**
   - Symbian's `RTimer::After` hardware tick is 1/64 s (`15,625 µs`). Stock `_S60-scroll-time = 20000` rounds up to 2 hardware ticks (`31.25 ms` ≈ 32 FPS).
   - Setting `_S60-scroll-time = 14000` aligns to 1 hardware tick (`15.625 ms` ≈ **64 FPS**) while preserving 100% original Nokia curve geometry and icon sizes.

## Files Included

| File | Description |
| :--- | :--- |
| `Menu_VShape_Horseshoe_E72_FULL_v3_64FPS.zip` | All-in-one package (`xntracksterfactory.dll` v3, updated SHA-1 `sys/hash/`, ECom `.rsc` + `ecom-9-0.spi`, and 64 FPS `.o0000`/`.o0001`/`.o0096` menu layouts). |
| `ThemesFolderMovetoC.rmp` | Required ROMPatcher+ patch to redirect `Z:\private\10207254\themes` to `C:\private\10207254\themes`. |
| `README_E72_VShape_Horseshoe.txt` | Plain-text installation & troubleshooting guide. |

## Prerequisites

- Hacked **Nokia E72** (Symbian S60v3 FP2 / OS 9.3)
- **ROMPatcher+** with `Open4All` enabled
- **X-plore** (or another file manager with `C:\` and `Z:\` system access)

## Installation

1. **Copy stock `10207254` from `Z:` to `C:` (First-Time Setup):**
   - If you do not already have `C:\private\10207254`, copy the entire `Z:\private\10207254` folder from your E72 ROM to `C:\private\10207254` using X-plore. *(This preserves your E72's native Homescreen, Grid, and List views.)*
2. **Close Menu (if updating an existing install):**
   - Switch Menu view temporarily to Grid, then press **Menu → Options → Exit** (or reboot) so `C:\sys\bin\xntracksterfactory.dll` is not locked.
3. **Extract `Menu_VShape_Horseshoe_E72_FULL_v3_64FPS.zip` to `C:\`:**
   - Overwrite when prompted (`private\`, `resource\`, `sys\` → `C:\`).
4. **Clear Xuikon Header Cache (if present):**
   - Delete `C:\private\10207254\themes\sources\hdrcache.dat` if it exists.
5. **Apply ROMPatcher+ Patch & Reboot:**
   - Copy `ThemesFolderMovetoC.rmp` to `E:\patches\` (or `C:\patches\`).
   - Open **ROMPatcher+**, **Apply** `ThemesFolderMovetoC.rmp`, and select **Add to Auto**.
   - Reboot your Nokia E72.
6. **Enable V-Shaped / Horseshoe Menu:**
   - Open **Menu → Options → Change Menu view** and select **V-shaped** or **Horseshoe**.

## Notes

- Works smoothly with Nokia E72's **Theme Effects** enabled (no conflict).
- After rebooting, scroll through the menu once (~2 seconds) so icons warm up in `CXnTracksterCache` RAM; `AppShell` stays resident in RAM unless manually exited.

## Uninstall / Revert

1. Switch Menu view back to **Grid** (**Menu → Options → Change Menu view**).
2. Disable `ThemesFolderMovetoC.rmp` in **ROMPatcher+** and reboot.
3. Delete:
   - `C:\sys\bin\xntracksterfactory.dll`
   - `C:\sys\hash\xntracksterfactory.dll`
   - `C:\resource\plugins\xntracksterfactory.rsc`
   - `C:\private\10009d8f\ecom-9-0.spi`
   - `C:\private\10207254\themes\270486738\270513751\573837650\`
   - `C:\private\10207254\themes\270486738\270513751\573837652\`
