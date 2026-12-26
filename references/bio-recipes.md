# Bio recipes: building blocks for medical 3D

## Geometry from primitives
| Structure | Build | Notes |
| --- | --- | --- |
| Cell | Sphere, non-uniform scale, fresnel shader; wobble scale ±4 % at 1–1.5 Hz | `InstancedMesh` for fields of 50–500 |
| Nucleus | Smaller sphere offset inside, lower rim power, higher base alpha | |
| Membrane patch | Plane with gentle sin/cos displacement + instanced lipid heads on both leaflets | heads 0.2–0.25 units |
| Receptor / channel | `LatheGeometry` vase or barrel spanning the bilayer, pocket on top | channel: two half-barrels that separate to "open" |
| Enzyme | Lumpy sphere (vertex displacement with seeded noise) + cleft | |
| Ligand / small molecule | Sphere or fused spheres | distinct silhouette for drug vs natural ligand |
| Antibody | Y from three capsules | |
| Red blood cell | Lathe of a biconcave profile | instance along a tube for flow |
| Vessel | `TubeGeometry` along a spline, `BackSide` inner wall, cut with a clipping plane | |
| DNA | Two helices of spheres + rungs as cylinders | |

## Motion recipes
- Diffusion: deterministic wander = sum of 2–3 sines per axis with per-particle phase.
- Binding: approach with ease-out over 1.5–2.5 s, last 0.3 s snap; receptor emissive 0 → 0.5 over 0.3 s.
- Blocking: occupying molecule docks first; later ligand stops 1 unit above the pocket, holds 0.2 s, then leaves on a curved path.
- Channel opening: halves separate 15–25 % of radius; ions (small bright spheres) pass in single file.
- Signal cascade: pulses travel inward along a path, opacity 1 → 0.
- Blood flow: cells advance along a tube spline at constant arc-length speed, each with its own tumble rotation.

## Scale ladder examples
- Lung → alveolus → capillary → red cell → haemoglobin.
- Stomach wall → parietal cell → membrane → proton pump.
- Brain region → neuron → synapse → receptor.
Each step: dip-through-colour or push-through-surface transition, 0.4–0.6 s.

## Labelling
- Leaders from projected 3D anchors; max 4 at a time; 1.5 s minimum read time.
- First mention: full name; later: short name.
- Use "illustrative" for invented shapes; cite the reference model if structural data is used (e.g. PDB entry, with licence noted).

## Real structural data (optional)
- Protein shapes can come from PDB/AlphaFold models converted to meshes (ChimeraX → glTF). Record the entry ID and licence in `review/credits.md`. Simplify heavily for teaching.

## Membrane, transporter and vesicle recipes (from the demo)

`examples/demo/demo.html` (insulin moves GLUT4 to the surface) uses:

- **Bilayer.** Two InstancedMesh sheets of phospholipid heads (spheres) on a gently waving surface `surfY(x, z)`; tails implied by a translucent slab between them. Hide the head instances inside a fused transporter's footprint so the protein looks embedded, not stuck on.
- **Transporter.** A short barrel (open cylinder + torus rims) in its own colour, travelling in a fresnel vesicle (ShaderMaterial, rim alpha) from below, then fusing: vesicle scale shrinks to 0 while the barrel rises into the membrane plane.
- **Cargo entry.** Each glucose has a precomputed entry time and assigned transporter (`ENTER_N`); its path is approach -> through the pore -> drift inside. Everything is a function of t, so the film can be seeked.
- **Same-shot comparison.** Replay the identical shot with one parameter changed (signal strength 0.3, one vesicle, two entries) after a dip to the background colour. Label the change on screen and say "simplified".
- **Camera under the membrane.** Rig blend windows let the camera slide around the membrane edge to see the cytoplasm side; keep the membrane as a horizontal reference line in both views.
- **Disclaimers.** Persistent top-right tag (role `watermark`) plus an end card. Never in the caption band.
