# Jewelry Types

Every mesh object in Blender can be assigned a **Jewelry Type** tag. This determines which named layer it is placed on in Rhino when exported.

---

## Tag Reference

| Tag | Rhino Layer | Icon | Intended Use |
|---|---|---|---|
| **Ring Shank / Band** | `RingShank` | Torus | The main ring band, rail, or shank body |
| **Gemstone** | `Gems` | Icosphere | A cut gem, cabochon, or placeholder stone shape |
| **Bezel Setting** | `Bezel` | Cylinder | A bezel wall, cup, or tube that holds a stone |
| **Prong Setting** | `Prongs` | Cone | Individual prongs or a shared prong cluster |
| **Gallery / Base** | `Gallery` | Grid | Decorative underside structure, filigree, or base plate |
| **Finding** | `Finding` | Link | Bail, clasp, jump ring, ear wire, pin stem |
| **Reference / Guide** | `Reference` | Object | Non-manufacturing guide shapes, size reference rings |
| **Untagged** | `Untagged` | — | Objects with no type assigned (exported only if "Include Untagged" is on) |

---

## NURBS Conversion in Rhino

When the generated `_rhino_setup.py` runs in Rhino, it applies `QuadRemesh → ToSubD → ToNURBS` to each layer. The following types are **skipped** from NURBS conversion because they're typically kept as mesh references:

- `Reference / Guide`
- `Untagged`

All other types go through the full conversion pipeline.

---

## Choosing the Right Tag

**Unsure which to use?** Think about what the shape will become in Rhino:

- Sculpting the ring body? → **Ring Shank**
- Blocking out a stone placeholder sphere? → **Gemstone**
- Making the tube or cup that holds the stone? → **Bezel**
- Making pointy bits that grip a stone? → **Prong**
- Anything structural that connects or decorates underneath? → **Gallery**
- A clasp or jump ring? → **Finding**
- Just a guide you'll delete later? → **Reference**
