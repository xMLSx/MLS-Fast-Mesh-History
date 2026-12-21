# MLS Fast Mesh History — Anycubic Kobra S1 (Rinkhals / Mainsail)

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
  - Live editable **Bed** (0–120°C) and **Nozzle** (0–320°C) target temperatures, adjustable **Hold** timer (`5–120 min`), **Motors Off** (`M84`), **Heaters Off**, and **Emergency STOP**.
- **Live Camera & Chamber Light:** Embedded camera stream (`/webcam/?action=stream` with snapshot fallback) and one-click Chamber Light toggle.

---

## Requirements

- Anycubic Kobra S1 (or other Rinkhals-supported printer) with **Rinkhals** and **Mainsail** enabled.
- **100% Safe:** Single static HTML file (`mesh-compare.html`). Never touches stock firmware or `/userdata/app/gk/`.

---

## Installation

### Option 1 — Fastest Install (via SSH)

1. Find your printer's IP address on the touchscreen (**Settings → Network**), e.g. `192.168.1.50`.
2. Open a terminal on your PC (**PowerShell / Command Prompt** on Windows, or **Terminal** on Mac/Linux) and connect to your printer:
   ```bash
   ssh root@192.168.1.50
   ```
   If asked `Are you sure you want to continue connecting (yes/no)?`, type **`yes`** then press **Enter**.

   Then enter the password *(click the copy icon on the right, paste it, and press **Enter** — characters stay hidden while typing)*:

   ```text
   rockchip
   ```

   You should see **`root@kobra-ks1-xxxx:/root#`** — that means you are connected to the printer via SSH!

   <br>

3. To add the extension, paste this single command and press **Enter**:
   ```bash
   curl -fsSL https://raw.githubusercontent.com/xMLSx/MLS-Fast-Mesh-History/main/mesh-compare.html -o /useremain/rinkhals/.current/home/rinkhals/apps/25-mainsail/mainsail/mesh-compare.html && echo "Done! Open: http://$(ifconfig | awk '/inet addr:/ && !/127\.0\.0\.1/{sub(/addr:/,"",$2); print $2; exit}'):4409/mesh-compare.html"
   ```
4. Now open the **`http://<YOUR_PRINTER_IP>:4409/mesh-compare.html`** link printed in the terminal in your browser.
5. **Everything is done!** No reboot required—start capturing and comparing your bed meshes right away.

---

### Option 2 — Download to PC First (No Internet Needed on Printer)

1. Click [`mesh-compare.html`](./mesh-compare.html) above and click **Download raw file**.
2. Open a terminal in your `Downloads` folder and copy it to the printer:
   ```bash
   scp mesh-compare.html root@192.168.1.50:/useremain/rinkhals/.current/home/rinkhals/apps/25-mainsail/mainsail/mesh-compare.html
   ```
   When asked for the password, enter *(click to copy, paste, and press **Enter**)*:

   ```text
   rockchip
   ```

   *(Prefer drag-and-drop? Connect with **WinSCP** via SFTP/SCP as `root` / `rockchip`, open `/useremain/rinkhals/.current/home/rinkhals/apps/25-mainsail/mainsail/`, and drop `mesh-compare.html` inside.)*
3. Open **`http://192.168.1.50:4409/mesh-compare.html`** in your browser.
4. **Everything is done!** No reboot required.

---

<br>

## Highly Recommended: Fast Bed-Leveling Macros (`printer.custom.cfg`)

Adding these macros is **highly recommended** to get the full benefit of this tool:

- **Much faster than stock bed leveling:** Skips heating and wiping the nozzle—it only heats the bed (if needed), homes, probes the mesh, saves, parks at the chute, and releases the motors. *(Make sure your nozzle tip is clean of filament ooze before running.)*
- **Works with the live Grid & Taps selectors:** Pick `3×3`, `4×4`, `7×7`, `9×9`, or `1–3` taps on the page and click any macro—no reboot needed.

<br>

### How to Add Them to Your Printer

1. Open Mainsail in your browser: `http://<PRINTER_IP>:4409`.
2. Click **Machine** in the left sidebar, then click **`printer.custom.cfg`** to open it in the editor. *(Tip: download a backup copy of your current `printer.custom.cfg` first.)*

   <p>
     <img src="docs/step-machine.png" alt="Click Machine in the Mainsail left sidebar" height="360" />
     &nbsp;&nbsp;
     <img src="docs/step-printer-custom.png" alt="Click printer.custom.cfg in Config Files" height="360" />
   </p>

3. Scroll to the bottom of `printer.custom.cfg`, paste the macro blocks below.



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


   Then click the **Save** icon at the **top right** (then close with `✕`). *(Do **not** click `SAVE & RESTART`.)*

   <img src="docs/step-save.png" alt="Click the Save icon at the top right of the editor" width="260" />

   <br>

4. Click the **Power button** at the **top right**, then click **Reboot** under **Host Control**. *(Do **not** use `Restart` or `Firmware Restart`—GoKlipper hangs on soft restart.)*

   <img src="docs/step-reboot.png" alt="Click the top-right Power button, then click Reboot" width="200" />

   <br>

5. *(Optional)* To color-code and reorder the buttons, go to Mainsail → **Interface Settings → Macros → Management: Expert**. The Mesh Compare page automatically syncs your exact colors and order.

<br>

---

<br>

## Optional (Advanced): Probing, Homing & ACE Pro Tuning

> [!CAUTION]
> **Skip this section unless you know what each setting does.** Incorrect values in `printer.custom.cfg` can scratch your build plate, trigger probing errors, or jam ACE Pro filament swaps.
> - **Back up `printer.custom.cfg` first** so you can revert easily.
> - **`horizontal_move_z`:** Keep at **`2.0`** unless your bed is already very flat (< `0.5 mm` total warp). Lowering it to `0.8` on a warped/tilted bed will **scrape the nozzle across your PEI plate** between probe points.
> - **`sample_retract_dist`:** Keep at **`1.2`** (stock: `2.0`). Lowering it too far (e.g. `0.6`) can cause `"Probe triggered prior to movement"` errors if the strain gauge hasn't fully released.
> - **`[filament_hub]` (ACE Pro):** Only add this block if you want faster ACE Pro swaps and watch your first swaps closely—`unwind_length_after_triggered: 700` (stock: `1100`) depends on your PTFE tube length and can jam if too short, and `60–70 mm/s` feed/unwind can grind soft filaments.
> - **Never add a `[cs1237]` override** in `printer.custom.cfg`—GoKlipper rejects it with Error `11407` and disables Rinkhals on boot.

<details>
<summary>Click to view reviewed optional tuning blocks for <code>printer.custom.cfg</code> (reboot required after editing)</summary>

```ini
# --- Bed mesh: 7 x 7 points, bicubic, inset 15 mm from plate edges -----
[bed_mesh]
# XY travel speed (mm/s) between probe points (stock: 300)
speed: 300
# Z lift clearance (mm) between probe points (stock: 3.0)
# Safe default: 2.0. Only lower (e.g. 0.8-1.2) if your bed range is well under 0.5 mm!
horizontal_move_z: 2.0
# Front-left mesh boundary in mm; avoids flexible outer plate edge (stock: 5,5)
mesh_min: 15, 15
# Rear-right mesh boundary in mm; keeps center dead-on at 125,125 (stock: 245,245)
mesh_max: 235, 235
# Surface interpolation math; Klipper caps lagrange at 6 pts/axis (stock: lagrange)
algorithm: bicubic
# Grid of 49 points X,Y (odd count puts one exact point at bed center) (stock: 5,5)
probe_count: 7, 7


# --- Probing: soft touch + shorter retract -----------------------------
# Controls BED_MESH_CALIBRATE and PROBE / PROBE_ACCURACY taps.
[probe]
# Optional softer tap speeds (uncomment to use; stock: 4.0)
#speed: 2.0
#final_speed: 1.0
# Upward Z speed (mm/s) lifting away after a tap; hard Z ceiling is 15 (stock: 4.0)
lift_speed: 4.0
# Number of taps averaged per mesh point (stock: 2)
samples: 2
# Z retract distance (mm) between taps at the same point (stock: 2.0)
# Safe default: 1.2. Very small values (e.g. 0.6) may cause "triggered prior to movement".
sample_retract_dist: 1.2
# Max allowed Z spread (mm) between taps before auto-retrying that point (stock: 0.04)
samples_tolerance: 0.03
# Max retry attempts on a noisy point before throwing an error (stock: 20)
samples_tolerance_retries: 20


# --- Z homing: softer final G28 Z touch --------------------------------
# Controls G28 Z (keeps stock position_max: 253 mm Z travel).
[stepper_z]
# Downward Z speed (mm/s) for the first rough bed-find tap (stock: 6.0)
homing_speed: 6.0
# Downward Z speed (mm/s) for the final fine tap that sets Z=0 (stock: 3.0)
second_homing_speed: 1.0
# Z retract distance (mm) between the rough tap and final fine tap (stock: 4.0)
homing_retract_dist: 1.5


# --- ACE Pro (OPTIONAL — delete this entire block if unsure) -----------
# Faster feed/unwind, swaps & shorter initial purge.
# Watch the first few ACE swaps: lower feed/unwind if it skips/grinds, or raise
# unwind_length_after_triggered (800-1100) if filament fails to clear the hub.
[filament_hub]
# Toolhead XY travel speed (mm/s) during filament swap moves (stock: 200)
cruising_speed: 400
# ACE v1 feed speed (mm/s) pushing filament toward the toolhead (stock: 30)
v1_feed_speed: 60
# ACE v1 unwind speed (mm/s) pulling filament back to the spool (stock: 20)
v1_unwind_speed: 70
# ACE v2 / Pro feed speed (mm/s) pushing filament toward the toolhead (stock: 30)
v2_feed_speed: 60
# ACE v2 / Pro unwind speed (mm/s) pulling filament back to the spool (stock: 20)
v2_unwind_speed: 70
# Older ACE unwind speed (mm/s) after the runout switch triggers (stock: 15)
unwind_speed_old_ace: 60
# Nozzle wiping speed (mm/s) during purge sweep (stock: 7)
sweep_speed: 12
# Retract length (mm) after filament sensor clears during swap (stock: 1100)
unwind_length_after_triggered: 700
# Pause (seconds) before flinging purged poop into the chute (stock: 5)
delay_before_throw: 1
# Firmware initial load purge multiplier; delete if slicer doesn't flush (stock: 1.5)
flush_multiplier: 1.0
```

</details>

---

## Updating & Uninstalling

- **After updating Rinkhals:** Because `.current` switches to the new Rinkhals version folder, simply re-run the install command once. Your saved mesh snapshots stay intact inside Moonraker's database.
- **Uninstall:** Run this via SSH:
  ```bash
  rm /useremain/rinkhals/.current/home/rinkhals/apps/25-mainsail/mainsail/mesh-compare.html
  ```

## License

MIT — feel free to use, modify, and share.
