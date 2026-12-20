# Anycubic Kobra S1 — Bed Mesh Preview & Compare (Rinkhals / Mainsail)

A lightweight, single-file web dashboard for **Anycubic Kobra S1** printers running **Rinkhals + Mainsail**.

Because GoKlipper only stores one `default` bed mesh profile at a time, comparing bed meshes before and after mechanical/temperature adjustments is normally difficult. This page runs directly from Mainsail's built-in web server (**0 MB extra RAM**, **zero firmware changes**, **no reboot required**) and saves unlimited preview snapshots to Moonraker's database.

---

## Features

- **Persistent Snapshot History:** Saves unlimited bed mesh snapshots inside Moonraker's DB (`namespace=mesh_compare`) with JSON export/import, rename, and delete.
- **Auto-Capture New Meshes:** Detects when a new mesh is probed and prompts you for a name with `(HH:MM)` appended automatically.
- **Synchronized 2D + Multi-3D Comparison:**
  - Compare **Mesh A (New / Left)** vs **Mesh B (Old / Right)** with point-by-point **Difference (A − B)** heatmaps and range change stats.
  - Add **3, 4, or more 3D viewports** side-by-side (`+ Add 3D View`) with synchronized drag-to-orbit rotation, full under-bed tilt, shared Z/color scale toggle, and automatic **Front, Top 45°** perspective.
  - **Overlay 3D (A + B)** mode renders both surfaces solid and depth-sorted to show exactly where the bed moved up or down.
- **Live Grid & Taps Override (No Reboot Needed):**
  - Pick **Grid** (`3×3` through `9×9`) and **Taps** (`1–3`) on the fly—clicking any bed-leveling macro injects `PROBE_COUNT`, `ALGORITHM`, and `SAMPLES` directly into `BED_MESH_CALIBRATE` without editing `printer.custom.cfg` or rebooting.
- **Mainsail-Synced Macros & Printer Controls:**
  - Automatically loads your Mainsail macro group order and button colors (or discovers `BED_LEVEL` macros from Klipper config).
  - Live editable **Bed** (0–120°C) and **Nozzle** (0–320°C) target temperatures, **Motors Off** (`M84`), **Heaters Off**, **Cancel Print**, and **Emergency STOP**.
- **Live Camera & Chamber Light:** Embedded camera stream (`/webcam/?action=stream` with snapshot fallback) and one-click Chamber Light toggle.

---

## Requirements

- Anycubic Kobra S1 (or other Rinkhals-supported printer) with **Rinkhals** and **Mainsail** enabled.
- **100% Safe:** Single static HTML file (`mesh-compare.html`). Never touches stock firmware or `/userdata/app/gk/`.

---

## Installation

> [!WARNING]
> ![SSH User: root](https://img.shields.io/badge/SSH%20User-root-FF9100?style=for-the-badge) ![SSH Password: rockchip](https://img.shields.io/badge/SSH%20Password-rockchip-FF1744?style=for-the-badge)
>
> Standard SSH does not allow embedding the password inside the command. When prompted for the password, type **`rockchip`** and press **Enter** *(nothing will appear while typing—that is normal)*.

### Option 1 — Fastest Install (via SSH)

1. Find your printer's IP address on the touchscreen (**Settings → Network**), e.g. `192.168.1.50`.
2. Open a terminal on your PC (**PowerShell / Command Prompt** on Windows, or **Terminal** on Mac/Linux) and connect to your printer:
   ```bash
   ssh root@192.168.1.50
   ```
   If asked `Are you sure you want to continue connecting (yes/no)?`, type **`yes`** + **Enter**, then enter:

   ![SSH Password: rockchip](https://img.shields.io/badge/SSH%20Password-rockchip-FF1744?style=for-the-badge)

3. Paste this single command and press **Enter**:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/xMLSx/kobra-s1-mesh-compare/main/mesh-compare.html -o /useremain/rinkhals/.current/home/rinkhals/apps/25-mainsail/mainsail/mesh-compare.html
   ```
4. Open **`http://192.168.1.50:4409/mesh-compare.html`** in your browser *(replace `192.168.1.50` with your printer's IP)*.
5. **Everything is done!** No reboot required—start capturing and comparing your bed meshes right away.

---

### Option 2 — Download to PC First (No Internet Needed on Printer)

1. Click [`mesh-compare.html`](./mesh-compare.html) above and click **Download raw file**.
2. Open a terminal in your `Downloads` folder and copy it to the printer:
   ```bash
   scp mesh-compare.html root@192.168.1.50:/useremain/rinkhals/.current/home/rinkhals/apps/25-mainsail/mainsail/mesh-compare.html
   ```
   ![SSH Password: rockchip](https://img.shields.io/badge/SSH%20Password-rockchip-FF1744?style=for-the-badge)

   *(Prefer drag-and-drop? Connect with **WinSCP** via SFTP/SCP as `root` / `rockchip`, open `/useremain/rinkhals/.current/home/rinkhals/apps/25-mainsail/mainsail/`, and drop `mesh-compare.html` inside.)*
3. Open **`http://192.168.1.50:4409/mesh-compare.html`** in your browser.
4. **Everything is done!** No reboot required.

---

## Optional: Fast Bed-Leveling Macros (`printer.custom.cfg`)

If you want one-click temperature-specific bed leveling buttons (that work with the live **Grid** and **Taps** selectors), you can add plain G-code macros like these to your Rinkhals `printer.custom.cfg` (via Mainsail → **Machine** → `printer.custom.cfg`) and reboot once:

```ini
[gcode_macro 00_BED_LEVEL_NOW]
description: Level bed immediately at current temp (no heating/wipe)
gcode:
  M117 Leveling now
  G28
  BED_MESH_CALIBRATE
  SAVE_CONFIG
  G90
  G1 Z2 F900
  TO_THROW_POSITION
  M400
  M84

[gcode_macro 60_BED_LEVEL_PLA]
description: Level bed at 60C for PLA (no nozzle heat/wipe)
gcode:
  M117 Level bed 60C
  M190 S60
  G28
  BED_MESH_CALIBRATE
  TURN_OFF_HEATERS
  SAVE_CONFIG
  G90
  G1 Z2 F900
  TO_THROW_POSITION
  M400
  M84

[gcode_macro 75_BED_LEVEL_PETG]
description: Level bed at 75C for PETG (no nozzle heat/wipe)
gcode:
  M117 Level bed 75C
  M190 S75
  G28
  BED_MESH_CALIBRATE
  TURN_OFF_HEATERS
  SAVE_CONFIG
  G90
  G1 Z2 F900
  TO_THROW_POSITION
  M400
  M84

[gcode_macro 100_BED_LEVEL_ABS]
description: Level bed at 100C for ABS/ASA (no nozzle heat/wipe)
gcode:
  M117 Level bed 100C
  M190 S100
  G28
  BED_MESH_CALIBRATE
  TURN_OFF_HEATERS
  SAVE_CONFIG
  G90
  G1 Z2 F900
  TO_THROW_POSITION
  M400
  M84
```

*(You can organize and color-code these in Mainsail → **Interface Settings → Macros → Management: Expert**; the page automatically syncs your colors and order.)*

---

## Updating & Uninstalling

- **After updating Rinkhals:** Because `.current` switches to the new Rinkhals version folder, simply re-run the install command once. Your saved mesh snapshots stay intact inside Moonraker's database.
- **Uninstall:** Run this via SSH:
  ```bash
  rm /useremain/rinkhals/.current/home/rinkhals/apps/25-mainsail/mainsail/mesh-compare.html
  ```

## License

MIT — feel free to use, modify, and share.
