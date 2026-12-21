# Living room: final realistic render prompt (design locked)

Input: SketchUp-style view of the living/dining room (foyer door, fluted pillar with wall sconce, brass swing, dining, coffee console).

## Prompt (paste with the view image)

Convert this SketchUp view into a photorealistic interior render. Keep the design 100% unchanged: same camera angle, layout, proportions, furniture, ceiling shape, arch, pillar, swing, shelves and lights. Do not add, remove or redesign anything. Only apply realistic materials and lighting.

### Colours (exact RGB)
- All walls: RGB 230, 224, 212 (matte paint)
- Floor: RGB 238, 235, 229 (large-format tiles, soft sheen, subtle reflections)
- Ceiling: RGB 255, 254, 250 (matte white)
- Door (foyer, black lever handle): RGB 56, 39, 27 (dark wood)
- Books on the left shelf above the coffee unit: RGB 204, 193, 177

### Materials
- Fluted pillar / wall panels (marked areas): **concave (curved inward) fluted profile**, as in the close-up reference, with soft rounded ribs. Not flat, not convex.
- Concave wall design in the marked area stays exactly as in the reference views.
- Dining table legs: antique brass. Dining chair legs: antique brass. Antique brass only in the dining area.
- Swing chains: antique brass links, with the swing frame matching.
- Mirror panels behind dining (marked in reference): clear glass mirror with a faint bronze tint, real reflections of the room.
- Sofas, chairs, bench, table, fan, coffee console, cushions, curtains, artwork and the remaining colours: read them from the view and keep the same tones and fabrics (woven beige fabric, tan leather sofa, walnut fan blades, stone-finish cabinet).

### Lighting
- Warm natural daylight from the window behind the dining, soft and diffused.
- Warm white (about 2700-3000K) cove, spot and track lighting turned on.
- Foyer light above the door (marked): switched ON, glowing warm.
- Wall sconce on the pillar glowing softly; dining pendants and shelf strips lit.
- Soft realistic shadows, balanced exposure, no blown highlights, no colour cast.

### Output
Realistic architectural interior photograph, eye-level, sharp details, natural reflections, 4K.

### Negative prompt
Redesign, layout change, extra furniture, changed ceiling, convex or flat panels, plastic look, oversaturated colours, cartoon, distorted geometry, text, watermark.

---

# Correction pass (from the marked render)

These override earlier values where they differ.

| # | Marked area | Required result |
|---|-------------|-----------------|
| 1 | Ceiling edge, top left | No cove cut / no cove glow. Plain false-ceiling edge, same shape. |
| 2 | Pillar panel beside dining wall | Plain smooth curved (concave) surface. No grooves/flutes. |
| 3 | Foyer door | Door colour RGB 215, 210, 205 (replaces 56, 39, 27). Handle: antique brass. |
| 4 | Left pillar near coffee unit | Plain smooth curved surface. No grooves/flutes. |
| 5 | Swing side frame and base (wood) | Antique brass instead of wood. |
| 6 | Bench / sofa legs | Antique brass. |

Everything else stays exactly as in the render. No other change.

## Correction prompt
> Edit only the marked areas. Remove the cove cut and cove light glow in the marked ceiling edge (plain ceiling). Make the marked pillar panels smooth and plain with their curved shape and no grooves. Paint the foyer door RGB 215,210,205 with an antique brass handle. Change the swing's wooden side frame and base, and the bench legs, to antique brass. Keep every other element, colour, light and the camera unchanged. Remove the orange marking lines.
