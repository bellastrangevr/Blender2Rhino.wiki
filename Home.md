# Blender2Rhino — Wiki

**Blender2Rhino** is a Blender addon that makes it easy to move jewelry shapes sculpted in Blender into **Rhino Matrix Gold 8** without the usual manual cleanup.

---

## The Problem It Solves

Blender and Rhino speak different languages:

| | Blender | Rhino Matrix Gold |
|---|---|---|
| Geometry | Polygon meshes | NURBS surfaces |
| Units | Meters (default) | Millimeters |
| Axis | −Y Forward | Y Forward |
| Organization | Collections | Named layers |

Without correction, a ring band modeled in Blender imports into Rhino at 1000× the wrong size, with no indication of what the object is.

This addon fixes all of that automatically.

---

## What It Does

1. **Tag** — Assign each object a jewelry role (Ring Shank, Gemstone, Bezel, etc.) directly in Blender's N-panel
2. **Export** — One click exports with correct scale (×1000), axis alignment, and Rhino layer names baked into the file
3. **Script** — Optionally generates a companion RhinoScript that auto-runs `QuadRemesh → ToSubD → ToNURBS` on the right layers in Rhino

---

## Pages

- [[Installation]] — How to install the addon in Blender
- [[Usage]] — Tagging objects and exporting
- [[Jewelry Types]] — All supported tags and their Rhino layer names
- [[Rhino Pipeline]] — What to do in Rhino after importing
- [[3DM Export]] — Using the native `.3dm` export with the `rhino3dm` library

---

## Quick Start

1. Install `blender2rhino.zip` in Blender (Preferences → Add-ons → Install)
2. Open the **Rhino** tab in the N-panel (press `N` in the 3D viewport)
3. Select a mesh → pick its **Jewelry Type** from the dropdown
4. Set your output folder → click **Export for Rhino (OBJ)**
5. Import the OBJ into Rhino and run the generated `_rhino_setup.py` script
