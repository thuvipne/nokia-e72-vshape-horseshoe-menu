# Nokia E72 Menu Mods (V-Shape, Horseshoe & N95 U-Shape) — OS 9.3 / S60v3 FP2

Custom animated Menu layouts (`AppShell_Track_V`, `AppShell_Track_H1`, `AppShell_Track_U`) ported and binary-patched for **Nokia E72 (320×240 landscape, S60v3 FP2)**.

---

## 📦 Packages

### 1. V-Shape & Horseshoe Menu (64 FPS, v4)
- **File:** `Menu_VShape_Horseshoe_E72_FULL_v4_64FPS.zip`
- **Includes:**
  - `private/10207254/.../AppShell_Track_V.o0000/.o0001/.o0096` (V-Shape, `_S60-scroll-time = 14000` / 64 FPS)
  - `private/10207254/.../AppShell_Track_H1.o0000/.o0001/.o0096` (Horseshoe, `_S60-scroll-time = 14000` / 64 FPS)
  - `sys/bin/xntracksterfactory.dll` (26,132B) + `sys/hash/xntracksterfactory.dll` (SHA-1: `1366b9b1a06ff33e9d63f71b97737e00bf7cb577`)
  - `resource/plugins/xntracksterfactory.rsc` + `private/10009d8f/ecom-9-0.spi`
- **Install:** Extract directly to `C:\` on a hacked E72, apply `ThemesFolderMovetoC.rmp` in ROMPatcher+ (Add to auto), and reboot.

### 2. N95 U-Shape Menu (`Cai_Nhanh_Menu_Chu_U_N95_E72_ROM199_Final_v4.sis`)
- **File:** `Cai_Nhanh_Menu_Chu_U_N95_E72_ROM199_Final_v4.sis`
- **Includes:**
  - `AppShell_Track_U.o0000/.o0001/.o0096` calibrated to E72 ROM `10281fc7.dll` (`main_pane = 320×199 px`, `52×52` square template, exact rail & glass cube alignment)
  - Patched `xntracksterfactory.dll` (28,696B) + `sys/hash/xntracksterfactory.dll` (SHA-1: `9eddbd3fa0e3b9018951ea101e246482b6a1127b`)
  - `ThemesFolderMovetoC.rmp` + `sync_z_themes_0107.exe`
- **Install:** Install the `.sis` on a hacked E72, apply `ThemesFolderMovetoC` in ROMPatcher+ (Add to auto; for older ROMPatcher that only scans `E:\Patches\`, copy `C:\Patches\ThemesFolderMovetoC.rmp` to `E:\Patches\`), and reboot.
- **Note:** The very first time you open Menu after install/reboot, icon cache loading may stutter briefly; subsequent scrolls run smoothly.

---

## 🔧 Binary Patches in `xntracksterfactory.dll` (v4)
1. **Smooth Stop (`0x3672`):** Eliminates the final-frame stutter when the center icon lands.
2. **Center-Only SVG (`0x207a`, `0x2114`, `0x2696`, `0x39a0`):** Keeps surrounding icons on cached bitmaps while rendering crisp SVG for the focused center icon.
3. **Instant Key-Release Stop (v4 — `0x33b8`, `0x33d0`, `0x33e8`, `0x3412`):** Caps the scroll queue at `±1` unit on both `iRepeats == 0` and `iRepeats > 0` paths so holding a navigation key and releasing stops immediately without overshooting extra icons.
