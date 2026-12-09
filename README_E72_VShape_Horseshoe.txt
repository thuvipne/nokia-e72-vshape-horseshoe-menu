========================================================================
  Nokia E72 (Symbian S60v3 FP2 / OS 9.3)
  V-Shaped & Horseshoe Menu Mod - v3 Smooth Stop + 64 FPS Edition
========================================================================

1. OVERVIEW
-----------
Nokia E72's stock firmware omits the Trackster UI plugin required for
V-Shaped (AppShell_Track_V) and Horseshoe (AppShell_Track_H1) menu views.
This package adds the missing Trackster engine and includes custom
binary and layout optimizations for smooth, hitch-free performance:

  - Smooth Stop (Deferred Sharp Redraw):
    Patched xntracksterfactory.dll (code 0x3672: beq -> nop) so the
    final landing frame draws immediately using the RAM bitmap cache,
    then silently swaps in the crisp SVG icon one tick later. This
    eliminates the visible 1-frame stall right before the center icon
    settles.

  - Center-Only SVG Rendering (Sharp Small Icons + Lower CPU Load):
    Patched xntracksterfactory.dll (code 0x2696: beq -> bge 0x25f2) so
    surrounding smaller icons stay on the fast, crisp RAM bitmap
    downscale path instead of re-rasterizing blurry anti-aliased SVGs
    when scrolling stops. Only the enlarged center hero icon is
    re-rendered as high-resolution SVG.

  - 64 FPS Hardware-Aligned Scrolling:
    Updated _S60-scroll-time from 20000 us (~32 FPS on Symbian's 64 Hz
    timer) to 14000 us (~64 FPS, 1 hardware tick per step) while keeping
    100% original Nokia curve geometry and icon sizes.


2. PACKAGE CONTENTS
-------------------
  sys/bin/xntracksterfactory.dll
      Patched v3 Trackster widget factory DLL (ARM/Thumb).

  sys/hash/xntracksterfactory.dll
      Updated 20-byte SHA-1 hash matching the patched v3 DLL (required
      by Symbian OS 9.3 PlatSec to load DLLs from C:\sys\bin\).

  resource/plugins/xntracksterfactory.rsc
      ECom plugin registration resource mapping the <trackster> XML tag
      to xntracksterfactory.dll.

  private/10009d8f/ecom-9-0.spi
      ECom SPI registration file so Symbian discovers the plugin on C:\.

  private/10207254/themes/270486738/270513751/573837650/1.0/
      AppShell_Track_H1.o0000 / .o0001 / .o0096 (Horseshoe, 64 FPS)

  private/10207254/themes/270486738/270513751/573837652/1.0/
      AppShell_Track_V.o0000 / .o0001 / .o0096 (V-Shaped, 64 FPS)

  * Required ROMPatcher+ Patch (NOT inside the zip - keep in E:\patches\):
      ThemesFolderMovetoC.rmp
      ---------------------------------------------------------------
      ;Patch: ThemesFolderMovetoC
      ;Author: Yralutsk
      ;Date: 07-Aug-09
      ;Moving :\private\10207254\themes from Z to C
      SnR:sys\bin\xndefrep.dll:020000007a003a00:0200000063003a00
      ---------------------------------------------------------------


3. PREREQUISITES
----------------
  - Hacked Nokia E72 (S60v3 FP2 / Symbian OS 9.3)
  - ROMPatcher+ with Open4All enabled (for copying system files)
  - ThemesFolderMovetoC.rmp placed in E:\patches\ (or C:\patches\)
  - X-plore (or another file manager with access to C:\ and Z:\ system
    folders)


4. INSTALLATION INSTRUCTIONS
----------------------------
  Step 1: Prepare C:\private\10207254 (IMPORTANT - First-Time Setup)
    - If you do NOT already have C:\private\10207254 on your E72:
      Open X-plore and copy the entire Z:\private\10207254 folder from
      your E72 ROM to C:\private\10207254.
      (This preserves your E72's native Homescreen, Grid, and List views.)
    - If you already have a working C:\private\10207254 (e.g. a Grid
      mod), keep it as-is.

  Step 2: Close Menu (AppShell) before overwriting DLLs
    - If you previously installed an older version of xntracksterfactory,
      switch Menu view temporarily to Grid, then press Menu -> Options
      -> Exit (or reboot) so C:\sys\bin\xntracksterfactory.dll is not
      locked in use.

  Step 3: Extract the Full Package to C:\
    - Extract all folders from Menu_VShape_Horseshoe_E72_FULL_v3_64FPS.zip
      directly to the root of C:\ (overwrite existing files when prompted):
        * private\  -> C:\private\
        * resource\ -> C:\resource\
        * sys\      -> C:\sys\

  Step 4: Clear Xuikon Header Cache (if present)
    - If C:\private\10207254\themes\sources\hdrcache.dat exists, delete
      it so the phone rebuilds a clean cache for your E72.

  Step 5: Enable the ROMPatcher+ Patch & Reboot
    - Open ROMPatcher+.
    - Find "ThemesFolderMovetoC.rmp", select Apply, and set Add to Auto.
    - Reboot your Nokia E72.

  Step 6: Activate V-Shaped or Horseshoe Menu
    - Open Menu -> Options -> Change Menu view.
    - Choose "V-shaped" (Dang chu V) or "Horseshoe" (Dang ban nguyet).


5. NOTES & TIPS
---------------
  - Works smoothly with Nokia E72's Theme Effects enabled (no conflict).
  - If you prefer the slower original scrolling speed (~32 FPS), replace
    the 6 .o00XX files with the unedited ones (_S60-scroll-time = 20000)
    while keeping the patched v3 DLL + hash.


6. HOW TO UNINSTALL / REVERT
----------------------------
  1. Switch Menu view back to Grid (Menu -> Options -> Change Menu view).
  2. Disable ThemesFolderMovetoC.rmp in ROMPatcher+ and reboot.
  3. Delete:
       - C:\sys\bin\xntracksterfactory.dll
       - C:\sys\hash\xntracksterfactory.dll
       - C:\resource\plugins\xntracksterfactory.rsc
       - C:\private\10009d8f\ecom-9-0.spi
       - C:\private\10207254\themes\270486738\270513751\573837650\
       - C:\private\10207254\themes\270486738\270513751\573837652\
========================================================================
