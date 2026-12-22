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

---

# Final pass (from the latest marked render)

| # | Marked area | Required result |
|---|-------------|-----------------|
| 1 | Pillar panels beside the sconce (dining side) | Curve slightly OUTWARD (convex, bulging toward the room), smooth, no grooves. Replaces the earlier concave note for these panels. |
| 2 | Foyer door | Plain flat door. No panel lines or routed design. RGB 215, 210, 205, antique brass handle. |
| 3 | Shelf above the coffee machine unit | Shelf colour matches the surrounding cabinet/design tone (same greige as the coffee unit and shelving). |
| 4 | Swing frame, base, bench legs and all antique brass | Antique brass with a slightly shinier polished finish and soft reflections. |

Everything else stays exactly as in the render.

## Final render prompt
> Photorealistic interior render of this exact view. Keep the design unchanged. Make the marked pillar panels beside the sconce smooth, plain and curved slightly outward (convex, bulging toward the room), without grooves. Make the foyer door plain and flat with no panel design, RGB 215,210,205, with an antique brass handle. Make the shelf above the coffee machine unit match the colour of the surrounding design. Make all antique brass (swing frame and base, chain, bench legs, dining table and chair legs, door handle, sconce details, pendants) slightly shinier and polished, with soft realistic reflections. Keep all other elements, colours, lighting and the camera unchanged.

## Latest addition
- The front bench/table at the bottom of the view stays exactly as it is (shape, fabric, colour, brass legs). Only the brass gets a slightly shinier finish.

### Latest prompt addition
> The front bench in the foreground stays exactly as in the image, only its brass legs get slightly shinier.

---

# Fabric colour fix (swing and front bench)

Reference: close-up of the swing in a warm camel-tan woven fabric (approx. RGB 165, 125, 88 in light; deeper in shadow).

- Only the marked swing seat/back cushions and the front bench seat fabric change: they take the camel-tan fabric colour of the reference close-up.
- Keep the same woven texture, shapes, stitching and lighting. Nothing else changes.

## Prompt
> Do not change anything in this image except the fabric colour of the swing cushions and the front bench cushions (marked). Recolour that fabric to the warm camel-tan colour of the reference close-up, keeping the same woven texture, shape, shadows and lighting. All other elements, including brass, walls, floor, ceiling and camera, stay exactly as they are.

---

# Fabric colour fix, update: lighter beige

Latest instruction replaces the camel-tan note above: the marked swing and front bench fabric becomes a **lighter beige** (approx. RGB 205, 185, 155). Same woven texture, shape, stitching, shadows and lighting. Nothing else changes.

## Prompt
> Do not change anything in this image except the fabric colour of the swing cushions and the front bench cushions (marked). Recolour that fabric to a lighter beige, keeping the same woven texture, shape, stitching, shadows and lighting. Everything else, including brass, wood, walls, floor, ceiling, furniture and camera, stays exactly as it is.

---

# Fabric colour: final (supersedes camel-tan and lighter-beige notes)

Reference: plain woven cream-beige fabric swatch, measured average **RGB 224, 208, 184** (light linen beige, fine weave).

- The swing seat/back/arm cushions and the front bench seat and bolster fabric take this colour and weave.
- Keep each object's shape, stitching, shadows and lighting. Brass, wood, and everything else stay unchanged.

## Prompt
> Do not change anything in this image except the fabric colour of the swing cushions and the front bench cushions. Recolour that fabric to the light linen beige of the reference swatch (about RGB 224,208,184) with a similar fine woven texture, keeping the same shapes, stitching, shadows and lighting. Everything else, including brass, wood, walls, floor, ceiling, other furniture and camera, stays exactly as it is.

---

# Marked-corner fix (latest render)

- Only the marked spot, the lower-left corner of the swing base frame, changes: its material and colour match the front bench legs (light natural wood, same grain and tone).
- Everything else stays exactly as in the image.

## Prompt
> Do not change anything in this image except the marked spot at the lower-left corner of the swing base frame. Make that part match the front bench legs (same light wood material, colour and grain). Everything else stays exactly as it is, including the camera, lighting, brass, fabric and all furniture. Remove the orange marking.

---

# Add coffee table to render (latest view)

Reference: SketchUp view with the marked round coffee table.

- Add only the marked coffee table to the render, in the same position as in the SketchUp view: centred in front of the two chairs, on the floor between the chairs and the camera.
- Table: low round top in dark charcoal-grey stone/matte finish with a thin edge, supported by a light natural wood cross-frame base (matching the wood of the other furniture). Small decor on top as in the view (a small seated figurine and a small dark plant).
- Same scale, floor contact and soft shadow/reflection as the rest of the scene.
- Everything else (chairs, swing, sofa, walls, ceiling, lights, brass, fabric, camera) stays exactly as it is.

## Prompt
> Do not change anything in this render except adding the round coffee table from the SketchUp reference (marked in orange): a low round table with a dark charcoal-grey top and a light natural wood cross-frame base, with a small seated figurine and a small dark plant on top. Place it on the floor centred in front of the two chairs, at realistic scale, with natural contact shadows and soft floor reflections. Everything else stays exactly as it is, including the camera, lighting, materials, brass, fabric and furniture.

---

# Coffee table finish fix

- Coffee table top (marked): same marble sheet as the dining table top (same stone colour, veining and soft polish). Keep the round shape and thin edge.
- Coffee table legs / cross-frame base (marked): antique brass, with the same slightly shiny polished finish as the other brass in the room.
- Figurine and plant on top stay as they are. Everything else stays exactly as it is.

## Prompt
> Do not change anything in this image except the coffee table. Make its round top the same marble as the dining table top (same colour, veining and finish), and make its legs and cross-frame base antique brass with a slightly shiny polished finish, matching the other brass in the room. Keep the table's shape, size, position, the figurine and the plant exactly as they are. Everything else, including the camera, lighting, chairs, swing, walls, floor and ceiling, stays unchanged. Remove the orange marks.

---

# Swing chain finish fix

- Marked upper part of the swing chains: antique brass, same colour and slightly shiny polished finish as the coffee table legs. Chain link shape, length and position unchanged (the whole chain should read as one consistent brass).
- Everything else stays exactly as it is.

## Prompt
> Do not change anything in this image except the swing chains (marked at the top). Make the chain links antique brass with the same colour and slightly shiny polished finish as the coffee table legs, keeping the same link shape, length, position and shadows. Everything else, including the camera, lighting, furniture, walls, floor and ceiling, stays unchanged. Remove the orange marks.

---

# Coffee counter top and mirror grooves

1. **Coffee counter top (marked):** the black granite is removed. Use the same grey veined marble as the coffee table top (same colour, veining, soft polish). Counter shape, edge thickness, cabinet body, coffee machine and items on top stay the same.
2. **Dining mirror wall (marked):** show the vertical grooves/joints from the SketchUp close-up: the mirror is divided into tall vertical panels by thin dark joint lines (fine grooves), with one horizontal joint line near the dining chair-back height. Same bronze-tinted glass, same reflections. Panel positions follow the SketchUp view.
3. Everything else stays exactly as it is.

## Prompt
> Do not change anything in this image except two things. First, replace the black granite top of the coffee counter (marked) with the same grey veined marble as the coffee table top, keeping its shape, thickness, the coffee machine and everything on it. Second, on the dining mirror wall (marked) add thin dark vertical groove lines dividing the mirror into tall panels, with one horizontal joint line near the chair-back height, exactly like the SketchUp close-up, keeping the same bronze-tinted glass and reflections. Everything else, including the camera, lighting, furniture, brass, walls, floor and ceiling, stays unchanged. Remove the orange marks.

---

# Dining chair swap

Reference: SketchUp view of the dining chair (set of 6, marked).

- Replace only the dining chairs (around the dining table) with this chair model: low curved wrap-around back (tub/barrel style, back curves round the sitter at the sides), padded round-edged seat, dark chocolate-brown fabric on seat and back, slim splayed tapered legs in antique brass (as set earlier for dining chair legs).
- Same count, positions, spacing and facing as the current dining chairs. Scale to match the dining table.
- The dining table stays exactly as it is.
- Everything else stays exactly as it is (the two living chairs, coffee table, swing, mirror, lights, walls, floor, camera).

## Prompt
> Do not change anything in this image except the dining chairs around the dining table. Replace them with the chair shown in the SketchUp reference: a low curved wrap-around back, padded rounded seat, dark chocolate-brown fabric, and slim splayed tapered legs in antique brass. Keep the same number of chairs, positions, spacing and orientation. The dining table stays exactly as it is. Everything else, including the two chairs near the coffee table, the swing, mirror wall, lighting, walls, floor, ceiling and camera, stays unchanged. Remove the orange marks.

---

# Update: counter top, mirror grooves, dining chair (supersedes earlier notes on these)

1. **Coffee counter top (marked):** colour RGB 157, 148, 139 (soft stone grey-taupe, matte-polished). Replaces the marble idea for the counter. Shape, thickness, machine and items on top stay.
2. **Dining mirror (marked):** copy the groove layout from the close-up reference (image 2): the bronze-tinted mirror is split into tall vertical panels by thin, fine bright-edged groove/joint lines (clean bevel look, about 6 panels across, evenly spaced, full height, with a short horizontal joint near the table height). They are cut lines in the mirror, not dark frames. Same tint and reflections.
3. **Dining chairs:** use the chair from the SketchUp reference (curved wrap-around back, padded rounded seat), upholstered in the same woven brown fabric as the current dining chairs (match its colour and texture), legs antique brass with a slight polish. Same count, positions, orientation. Dining table unchanged.
4. Everything else stays exactly as it is.

## Prompt
> Do not change anything in this image except three things. (1) Make the top of the coffee counter (marked) RGB 157,148,139, a soft grey-taupe stone, keeping its shape and everything on it. (2) On the dining mirror (marked) cut thin fine vertical groove lines dividing the mirror into tall evenly spaced panels, with a short horizontal joint near table height, exactly like the close-up reference image, keeping the same bronze tint and reflections. (3) Replace the dining table chairs with the chair from the SketchUp reference (curved wrap-around back, padded rounded seat), in the same woven brown fabric as the current dining chairs, with antique brass legs. Keep the same number, positions and orientation of chairs, and keep the dining table unchanged. Everything else, including the camera, lighting, other furniture, swing, walls, floor and ceiling, stays unchanged. Remove the orange marks.

---

# Lock: armchairs unchanged

- The two armchairs in front of the coffee table (living area) stay exactly as they are: same shape, fabric, legs and position. Only the dining table chairs change.
- Counter top (RGB 157, 148, 139), dining mirror grooves and dining chair swap are as in the previous section.

## Final combined prompt
> Do not change anything in this image except three things. (1) Make the top of the coffee counter (marked) RGB 157,148,139, a soft grey-taupe stone, keeping its shape and everything on it. (2) On the dining mirror (marked) cut thin fine vertical groove lines dividing the mirror into tall evenly spaced panels, with a short horizontal joint near table height, exactly like the close-up reference, keeping the same bronze tint and reflections. (3) Replace only the dining table chairs with the chair from the SketchUp reference (curved wrap-around back, padded rounded seat), in the same woven brown fabric as the current dining chairs, with antique brass legs; keep their number, positions and orientation, and keep the dining table unchanged. The two armchairs near the coffee table must stay exactly as they are. Everything else, including the camera, lighting, swing, walls, floor and ceiling, stays unchanged. Remove the orange marks.

---

# Render v2: remove front bench + counter top, mirror grooves, dining chairs

Applies to the latest render (front bench in the foreground, two armchairs behind it).

1. **Remove the marked front bench** (seat cushion, bolster and its wood frame/legs). Fill the space with the same floor tiles, natural contact shadows and soft reflections. The two armchairs and the pine cones behind it stay as they are, fully visible.
2. **Coffee counter top:** RGB 157, 148, 139 soft grey-taupe stone (replaces the black granite). Shape, thickness, coffee machine and items stay.
3. **Dining mirror (marked):** thin fine vertical groove/joint lines dividing the bronze mirror into tall evenly spaced panels with a short horizontal joint near table height, as in the close-up reference. Same tint and reflections.
4. **Dining chairs:** replace with the SketchUp chair (curved wrap-around back, padded rounded seat), same woven brown fabric as the current dining chairs, antique brass legs. Same number, positions and orientation; dining table unchanged.
5. Everything else stays exactly as it is, including the swing and the two armchairs.

## Prompt
> Do not change anything in this image except four things. (1) Remove the marked front bench completely (cushion, bolster, frame and legs) and show clean floor tiles with natural shadows where it stood; keep the two armchairs and pine cones behind it unchanged. (2) Make the top of the coffee counter RGB 157,148,139, a soft grey-taupe stone, keeping its shape and everything on it. (3) On the dining mirror cut thin fine vertical groove lines dividing it into tall evenly spaced panels, with a short horizontal joint near table height, exactly like the close-up reference, keeping the same bronze tint and reflections. (4) Replace only the dining table chairs with the chair from the SketchUp reference (curved wrap-around back, padded rounded seat), in the same woven brown fabric as the current dining chairs, with antique brass legs; keep their number, positions and orientation, and keep the dining table unchanged. Everything else, including the camera, lighting, swing, walls, floor and ceiling, stays unchanged. Remove the orange marks.

---

# Render v3: armchairs like scene 4, stone colour, mirror, dining chairs (latest)

Supersedes the earlier "armchairs unchanged" lock and the earlier counter/table top notes.

1. **Armchairs (marked, the two in front of the coffee table):** redo them like the scene 4 reference: rounded-square padded back, soft plush rounded seat cushion with gentle centre tufting, same warm brown fabric tone as now, slim light wood legs (as in scene 4). Same positions and orientation.
2. **Stone tops (coffee counter and coffee table):** both in RGB 157, 148, 139 soft grey stone with fine thin white veining, as in the scene 4 reference. Coffee table keeps its round shape with a thin raised rim and the figurine and plant on top.
3. **Dining mirror (marked):** thin fine vertical groove lines dividing it into tall evenly spaced panels, a short horizontal joint near table height (close-up reference). Same bronze tint and reflections.
4. **Dining chairs:** the SketchUp chair (curved wrap-around back, padded rounded seat), same woven brown fabric as current dining chairs, antique brass legs. Same number, positions, orientation; dining table unchanged.
5. Everything else stays exactly as it is.

## Prompt
> Do not change anything in this image except four things. (1) Redesign the two marked armchairs in front of the coffee table to match the scene 4 reference: rounded-square padded back, soft plush rounded seat cushion with gentle centre tufting, the same warm brown fabric tone as now, and slim light wood legs; keep their positions and orientation. (2) Make the tops of the coffee counter and the coffee table RGB 157,148,139, a soft grey stone with fine thin white veining, as in the scene 4 reference, keeping their shapes and everything on them. (3) On the dining mirror (marked) cut thin fine vertical groove lines dividing it into tall evenly spaced panels, with a short horizontal joint near table height, exactly like the close-up reference, keeping the same bronze tint and reflections. (4) Replace only the dining table chairs with the chair from the SketchUp reference (curved wrap-around back, padded rounded seat), in the same woven brown fabric as the current dining chairs, with antique brass legs; keep their number, positions and orientation, and keep the dining table unchanged. Everything else, including the camera, lighting, swing, walls, floor and ceiling, stays unchanged. Remove the orange marks.

---

# FULL RENDER from the SketchUp view (consolidated, latest)

Base image: the SketchUp view of the living-dining room. Design/layout/camera are locked; only materials and lighting are applied. Reference images: mirror close-up, dining chair (SketchUp), scene 4 (coffee counter, coffee table, armchairs).

## Prompt
> Convert this SketchUp view into a photorealistic interior render. Keep the design, layout, proportions and camera exactly as in the view; add or remove nothing. Only apply realistic materials and lighting.
>
> COLOURS: all walls RGB 230,224,212 (matte); floor RGB 238,235,229 (large tiles, soft sheen); ceiling RGB 255,254,250 (matte); foyer door RGB 215,210,205, plain flat, with an antique brass handle; books on the left shelf above the coffee unit RGB 204,193,177 with the shelf in the cabinet's greige tone.
>
> STONE: coffee counter top and round coffee table top both RGB 157,148,139, soft grey stone with fine thin white veining, as in the scene 4 reference. Coffee table legs and cross-frame: antique brass.
>
> FURNITURE: the two armchairs like the scene 4 reference (rounded-square padded back, soft plush seat with gentle centre tufting, warm brown fabric, slim light wood legs). Dining chairs: the chair from the SketchUp chair reference (curved wrap-around back, padded rounded seat) in woven brown fabric with antique brass legs; dining table legs also antique brass. Swing and its seat cushions: light linen beige fabric (about RGB 224,208,184), swing frame, base and chains in antique brass. Tan leather sofa, ceiling fan (walnut blades), cushions, curtains and artwork: keep their tones from the view.
>
> WALL DETAILS: the fluted pillar panels beside the sconce are smooth and plain, curved slightly outward, with no grooves. The pillar by the coffee unit is smooth and plain, curved. No cove cut in the ceiling edge. The dining mirror is bronze-tinted glass with thin fine vertical groove lines dividing it into tall evenly spaced panels and one short horizontal joint near table height, exactly like the close-up reference.
>
> BRASS: all antique brass is slightly shiny and polished with soft reflections.
>
> LIGHTING: soft warm daylight from the window behind the dining; warm white (2700-3000K) spot, track and shelf lights on; the foyer light above the door on; sconce, pendants and shelf strips softly lit. Realistic soft shadows, balanced exposure, no colour cast.
>
> OUTPUT: realistic architectural interior photograph, eye-level, sharp, natural reflections, 4K.

## Negative prompt
Redesign, layout change, extra furniture, changed ceiling, grooved or flat pillar panels, cove cut, plastic look, oversaturated colours, cartoon, distorted geometry, text, watermark.

---

# Addendum: scene 5 as look and lighting reference

Scene 5 is an earlier render of the same room. Use it for the overall look, design detailing and lighting mood (warm soft daylight from the window, warm spot/track/shelf lights, glowing sconce, lit foyer lights, polished antique brass highlights, soft floor reflections, fluted glass cabinet on the upper left). All material and design corrections listed above still win over what scene 5 shows (for example: plain pillar panels, door RGB 215,210,205, stone tops RGB 157,148,139, new dining chairs, grooved mirror, light linen beige swing fabric, brass swing frame and chains). The SketchUp view decides the layout: it has the coffee table and two armchairs and no front bench.

## Added line for the full prompt
> Use the reference render (scene 5) for the overall look, design detailing and lighting mood, while following all corrections in this prompt where they differ from it. The SketchUp view decides the layout.

---

# Render v4: replace front bench with coffee table (latest)

Applies to the render with the front bench marked (two armchairs behind it, as in the SketchUp view).

1. **Remove the marked front bench** (cushion, bolster, wood frame, legs). Place the coffee table where it stood, as in the scene 4 / SketchUp view: low round table centred in front of the two armchairs, with the figurine and the small dark plant on top. Top: RGB 157, 148, 139 soft grey stone, fine thin white veining, thin raised rim. Base: cross-frame legs in antique brass with a slightly shiny finish (set earlier). Natural contact shadows and soft floor reflections.
2. **Dining mirror (marked):** thin fine vertical groove lines dividing it into tall evenly spaced panels, one short horizontal joint near table height, as in the close-up reference. Same bronze tint and reflections.
3. **Dining chairs:** the SketchUp chair (curved wrap-around back, padded rounded seat), same woven brown fabric as the current dining chairs, antique brass legs. Same number, positions, orientation. Dining table unchanged.
4. Everything else stays exactly as it is, including the two armchairs, swing, coffee counter, camera and lighting.

## Prompt
> Do not change anything in this image except three things. (1) Remove the marked front bench completely and place the round coffee table from the SketchUp reference where it stood, centred in front of the two armchairs: a low round table with a RGB 157,148,139 soft grey stone top with fine thin white veining and a thin raised rim, a cross-frame base in slightly shiny antique brass, and a small seated figurine and small dark plant on top, with natural contact shadows and soft floor reflections. (2) On the dining mirror (marked) cut thin fine vertical groove lines dividing it into tall evenly spaced panels, with a short horizontal joint near table height, exactly like the close-up reference, keeping the same bronze tint and reflections. (3) Replace only the dining table chairs with the chair from the SketchUp reference (curved wrap-around back, padded rounded seat), in the same woven brown fabric as the current dining chairs, with antique brass legs; keep their number, positions and orientation, and keep the dining table unchanged. Everything else, including the two armchairs, swing, coffee counter, camera, lighting, walls, floor and ceiling, stays unchanged. Remove the orange marks.

---

# Coffee table fix: copy the table from the second reference render

In the latest render the marked coffee table must be replaced with the one from the second reference render (the one marked in orange there):

- Shape: low round table, thick solid stone top with a clean flat edge (no thin brass rim or lip).
- Base: chunky square-section antique brass legs joined by a cross (X) frame under the top, slightly shiny polished brass. Not thin tubular legs.
- Top finish: soft grey veined stone, RGB 157, 148, 139 (set earlier), fine white veining.
- Figurine (seated) and small dark plant stay on top; same position, centred in front of the two armchairs, same size, natural contact shadows and floor reflections.
- Everything else in the render stays exactly as it is.

## Prompt
> Do not change anything in this image except the coffee table. Replace it with the coffee table from the second reference render: a low round table with a thick solid stone top and a clean flat edge, RGB 157,148,139 soft grey veined stone, on chunky square-section antique brass legs joined by a cross frame, slightly shiny. Keep the seated figurine and small plant on top, the same position in front of the two armchairs and the same scale, with natural contact shadows and soft floor reflections. Everything else, including the camera, lighting, armchairs, swing, mirror, dining chairs, walls, floor and ceiling, stays exactly as it is.

---

# Render v5: dining chairs + coffee counter top only

Latest render (coffee table with wood legs, two armchairs, grooved mirror already in place). Only two things change.

1. **Dining chairs:** replace with the SketchUp chair (curved wrap-around back, padded rounded seat), in the same woven brown fabric as the current dining chairs, antique brass legs. Same number, positions, orientation. Dining table unchanged.
2. **Coffee counter top:** the black stone top becomes RGB 157, 148, 139 soft grey stone with fine thin white veining. Counter shape, thickness, coffee machine and items stay.
3. Nothing else changes: coffee table, armchairs, swing, mirror, lighting, camera, walls, floor, ceiling.

## Prompt
> Do not change anything in this image except two things. (1) Replace only the dining table chairs with the chair from the SketchUp reference (curved wrap-around back, padded rounded seat), in the same woven brown fabric as the current dining chairs, with antique brass legs; keep their number, positions and orientation, and keep the dining table unchanged. (2) Make the top of the coffee counter RGB 157,148,139, a soft grey stone with fine thin white veining, keeping its shape, thickness and everything on it. Everything else, including the coffee table, armchairs, swing, mirror, camera, lighting, walls, floor and ceiling, stays exactly as it is.
