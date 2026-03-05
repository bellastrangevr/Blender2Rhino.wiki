# Usage

## Step 1 — Set Up Scene Units (Recommended)

Rhino Matrix Gold works in **millimeters**. If your Blender scene is in the default meters, the addon will scale ×1000 on export automatically — but it's cleaner to model in mm from the start.

The panel will show a warning if your scene is in meters:

> ⚠ Scene units: Meters — Export will scale ×1000 → Rhino mm

Click **Set Scene to Millimeters** to fix it in one click.

---

## Step 2 — Tag Your Objects

1. Select a mesh object in the viewport
2. In the N-panel → **Rhino** tab, find the **Active Object** section
3. Use the **Jewelry Type** dropdown to assign a role

The panel shows which Rhino layer the object will be placed on:

```
Active: RubyCabochon
Jewelry Type: [ Gemstone ▾ ]  →  Layer: Gems
```

See [[Jewelry Types]] for a full list of tags and their Rhino layers.

> **Tip:** You can tag multiple objects quickly by selecting each in turn and changing the dropdown. The tagged count at the top of the panel updates live.

---

## Step 3 — Configure Export Settings

| Setting | Description |
|---|---|
| **Export Name** | Base filename (no extension). E.g. `ring_v1` |
| **Output Folder** | Directory where files will be saved |
| **Format** | OBJ (always works) or .3DM (needs `rhino3dm`) |
| **Generate Rhino Script** | Creates a `_rhino_setup.py` alongside the export |
| **Include Untagged** | Also exports meshes with no jewelry type assigned |

---

## Step 4 — Export

Click **Export for Rhino (OBJ)**.

The addon will:
- Scale all geometry ×1000 if the scene is in meters
- Align axes to Y Forward / Z Up (Rhino's coordinate system)
- Prefix each OBJ group with its Rhino layer name (`RingShank_MyBand`, `Gems_Ruby`, etc.)
- Write a companion `_rhino_setup.py` script if enabled

---

## Step 5 — Import into Rhino

1. In Rhino, go to **File → Import**
2. Select your `.obj` file
3. In the import dialog, enable **"Import to Layers by Group"** so objects land on the correct named layers automatically
4. Run the generated `_rhino_setup.py` via **Tools → PythonScript → Run**

See [[Rhino Pipeline]] for the full conversion steps inside Rhino.
