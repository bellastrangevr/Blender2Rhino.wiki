# 3DM Export

The `.3dm` export writes a native Rhino file directly from Blender — no import dialog needed. Objects are placed on pre-named layers matching their jewelry type tags, and the file opens ready to use in Rhino 7 or 8.

---

## Requirements

The `.3dm` export requires the **`rhino3dm`** Python library, which is not bundled with the addon by default (it's a large dependency).

### Installing rhino3dm

**Option 1 — System pip (simplest):**

Open a terminal and run:
```
pip install rhino3dm
```

Blender uses its own Python, so you may need to run pip via Blender's Python:
```
"C:\Program Files\Blender Foundation\Blender 4.x\4.x\python\bin\python.exe" -m pip install rhino3dm
```

**Option 2 — Vendor folder:**

1. Download the appropriate wheel from [PyPI — rhino3dm](https://pypi.org/project/rhino3dm/#files)
2. Unzip it into the addon's `vendor/` folder:
   ```
   bellas_rhino_bridge/vendor/rhino3dm/  (inside the Blender2Rhino addon folder)
   ```
3. The addon will find it automatically on next load

---

## Using .3DM Export

1. In the **Export Settings** section of the panel, change **Format** to `.3DM`
2. Click **Export for Rhino (.3DM)**
3. A `.3dm` file is written to your output folder
4. Open it directly in Rhino — layers are already named and objects are on the correct layers

---

## Comparing OBJ vs .3DM

| | OBJ | .3DM |
|---|---|---|
| Requires extra library | No | Yes (`rhino3dm`) |
| Layer names in file | Via group names (needs "Import by Group" in Rhino) | Native — layers pre-configured |
| Opens directly | No (must import) | Yes (File → Open) |
| Rhino version compat | Any | Rhino 7 and 8 |
| Best for | Quick handoff, no setup | Cleaner workflow once set up |

---

## Limitations

- `.3dm` export writes meshes only — it does not convert geometry to NURBS
- You still need to run the `QuadRemesh → ToSubD → ToNURBS` pipeline inside Rhino (see [[Rhino Pipeline]])
- Very complex meshes (high poly sculpts) may write slowly
