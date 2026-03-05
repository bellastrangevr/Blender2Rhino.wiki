# Rhino Pipeline

After importing your OBJ into Rhino, freeform sculpted meshes need to be converted to NURBS before they can be used for precision jewelry manufacturing in Matrix Gold.

---

## Why NURBS?

Blender exports polygon meshes. Rhino Matrix Gold works with **NURBS surfaces** — mathematically smooth curves that are required for:
- Precision stone setting dimensions
- CAM machining and CNC milling
- Casting-ready geometry
- Shell offsetting and wall thickness checks

---

## The Pipeline

### Option A — Automated (Recommended)

If you enabled **Generate Rhino Script** before exporting, a `_rhino_setup.py` file was created alongside your OBJ. Run it in Rhino:

1. Go to **Tools → PythonScript → Run**
2. Browse to and select `{your_export_name}_rhino_setup.py`
3. The script will automatically select each layer's objects and run the full conversion

### Option B — Manual

Run these four commands in Rhino's command line for each layer:

```
_QuadRemesh
_ToSubD
_ToNURBS
```

**Recommended workflow:**

1. In the Layers panel, isolate one layer (e.g. `RingShank`)
2. Select all objects on that layer
3. Run `_QuadRemesh` — adjust target quad count if needed (higher = more detail)
4. Run `_ToSubD` — converts quads to a smooth subdivision surface
5. Run `_ToNURBS` — converts SubD to a NURBS polysurface ready for Matrix Gold
6. Repeat for each layer (`Bezel`, `Prongs`, `Gallery`, etc.)

> **Note:** The `Gems` and `Reference` layers are skipped — gem placeholders are typically replaced with Matrix Gold's parametric stones, and reference guides are deleted.

---

## Tips

- **QuadRemesh density:** More quads = smoother NURBS result but heavier file. For a ring band, 500–1000 quads is usually sufficient. For fine detail (prongs, filigree), go higher.
- **Check for gaps:** After `ToNURBS`, use `_ShowEdges` with "Naked Edges" highlighted to find any surface gaps before proceeding in Matrix Gold.
- **Keep the SubD:** Don't delete the SubD version immediately — it's easier to edit than NURBS if you need to go back and adjust the shape.
- **Scale check:** Select any object and check its dimensions in the Properties panel. A standard ring band should be approximately 20mm in diameter.
