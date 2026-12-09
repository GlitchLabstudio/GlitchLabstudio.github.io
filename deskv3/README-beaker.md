# beaker-body.glb — Desk v3 beaker body

The GLITCH.LAB mark (G + L letterforms) built as a hollow glass vessel. Built in Blender 5.3 on the
Mac mini (M4), straight from `design/brand/beaker-ref/beaker-data.json` (the traced official mark).
No image-to-3D, no downloaded assets. Build scripts: `design/brand/beaker-body/`.

## Frame

|               |                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------ |
| Units         | metres                                                                                     |
| Up axis       | +Y (glTF)                                                                                  |
| Height        | 1.000 (Y 0 → 1)                                                                            |
| Width         | 1.399 (X −0.700 → +0.700)                                                                  |
| Depth         | 0.411 (Z −0.205 → +0.205)                                                                  |
| Origin        | base centre: X and Z centred on the bounding box, Y = 0 at the lowest point (G bottom bar) |
| Facing        | the logo reads correctly when looking down −Z (camera on +Z)                               |
| Logo → metres | 1 logo unit = 0.54738 m; X offset 0.02328, Y offset −0.9025 (logo units)                   |

The mouth (open top) is the spout between the tips of the G and L strokes, at upper right
(between about X +0.55, Y 0.96 at the G tip and X +0.66, Y 0.81 at the L tip). Nothing closes it.

## Meshes (nodes have no transform)

| Node / mesh     | Triangles  | What it is                                                                                                                        |
| --------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `glass_outer`   | 7,608      | Outer skin of the glass: front and back panes, outer walls and the rim at the mouth                                               |
| `glass_inner`   | 7,458      | Inner skin (the cavity walls); normals face into the cavity                                                                       |
| `liquid_volume` | 4,816      | The cavity as one closed, watertight mesh, 4 mm inside the glass (for fill level and splash bounds). Closed flat across the mouth |
| **Total**       | **19,882** | glass alone: 15,066                                                                                                               |

`glass_outer` + `glass_inner` together form one closed, manifold shell (0 open edges).
The wall is the logo stroke (≈ 82 mm thick). The front and back panes are ≈ 27 mm thick. The G's
crossbar is a solid glass fin inside the vessel. Between the G and the L, a thin glass floor
(≈ 49 mm) closes the bottom where the logo leaves a gap.

`liquid_volume` bounds: X −0.615 → 0.632, Y 0.076 → 0.925, Z ±0.176. The cavity has two low
pockets (inside the G bowl, under the crossbar, and between the G and the L). They join above the
crossbar and continue up the spout.

## Materials

- `glass` (both glass meshes): base colour #F1EFFC (white with 8 % of #7333DC),
  `KHR_materials_transmission` 1.0, `KHR_materials_ior` 1.47, roughness 0.02, metallic 0. Double-sided.
- `liquid_bounds` (on `liquid_volume`): a stand-in violet (#7333DC, alpha 0.6). Replace it or hide
  the mesh; there is no baked liquid.

No textures and no UVs. No Draco or meshopt compression. Normals are smooth, with sharp edges split
at 35°. The side walls and bevels are quads; the flat front and back caps are n-gons, triangulated on
export.

## Previews

`beaker-preview-front.webp`, `beaker-preview-three-quarter.webp`, `beaker-preview-top.webp`.
These are Cycles renders on the M4 GPU, with the liquid mesh hidden.

## Rebuild

```
python design/brand/beaker-body/prep2d.py design/brand/beaker-ref/beaker-data.json polys.json
Blender -b --python design/brand/beaker-body/build_beaker.py -- polys.json out
Blender -b --python design/brand/beaker-body/render_beaker.py -- out
```

`prep2d.py` needs numpy and Pillow; Blender 5.3 is used as-is.
