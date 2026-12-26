---
name: medical-3d-animation-style
description: "Produces medical and biology 3D animation for education: translucent cells and membranes with fresnel shading, instanced cells and molecules, receptor and drug mechanism-of-action sequences, organ and tissue cutaways, physiology processes (blood flow, nerve signals, immune response) and scale journeys from organ to molecule, in 16:9 and 9:16. Enforces accuracy rules (sourced claims, schematic labels, no dosing or treatment advice, on-screen disclaimers, sensitive-content limits). Includes a runnable Three.js scene template. Use when the user asks for a \"medical animation\", \"mechanism of action video\", \"how a drug works\", \"inside the cell\", \"Nucleus Medical style\", \"Amerra-style 3D\", \"anatomy explainer\", \"physiology animation\", \"biology 3D\", or \"patient education video\"."
---

# Medical & Biology 3D

Explain the body and its molecules with clean, lit 3D: translucent membranes, instanced cells, simple but recognisable proteins, and mechanism sequences where each step is a visible physical event (bind, open, block, release). Accuracy comes first: every structure and step is sourced, simplified on purpose, and labelled as illustrative.

## When to use

- Mechanism of action (receptor agonist/antagonist, enzyme inhibition, channel blocking, transporter, antibody binding).
- Cell biology (membranes, organelles, transport, division, signalling), physiology (circulation, nerve impulse, digestion), immune processes.
- Patient and student education, pharma explainers with medical review.

## When not to use

- Cute flat science with mascots: `kurzgesagt-style`.
- Hand-drawn pharmacology boards: `whiteboard-sketch-style`.
- Machines and devices (non-biological internals of medical equipment): `branch-education-cutaway-style`.
- Data about disease trends: `visual-capitalist-data-style`.

## Inputs

Read `brief.md`, `research/ledger.md`, `script/script.md` if present. Otherwise ask once:

1. Topic, the exact mechanism or process, and audience (patients, students, clinicians).
2. Sources: guidelines, textbooks, reviews, product labels (links). Who will medically review the script and frames (name/role)?
3. Restrictions: brand names allowed? Any blood/surgery imagery limits?
4. Aspects, length, look (see Variations).

## Workflow

1. **Mechanism sheet.** Fill `templates/moa-sheet.md`: structures, the step-by-step mechanism, what is simplified, and a source for every step (rows in `research/ledger.md` with status verified via `source-verification`). **Gate:** user (and named reviewer) approve the mechanism sheet.
2. **Scale and look plan.** Choose the scale ladder (organ → tissue → cell → membrane → molecule) and the variation. Block the proteins and cells as simple shapes at relative sizes; mark where scale is exaggerated. **Gate:** approve blockout stills.
3. **Representative sample (10–20 s).** Adapt `templates/scene.html` (cells → membrane → receptor → blocker). Render both aspects into `review/samples/`. **Gate:** approve look, motion and disclaimer placement.
4. **Shot list.** One shot per mechanism step in `storyboard/shots.json`; each shot cites its ledger row.
5. **First full scene → medical review of frames → production.** Fix every reviewer note before building the rest. Export `events`. Run the checklist. Hand off to `video-assembly-render`.

## Style bible

### Palette (default "Bio-Glow Dark")

| Role | Hex | Notes |
| --- | --- | --- |
| Background | `#0B3A45` centre → `#03141A` edges | radial; never pure black |
| Cells / tissue | `#F28FA8` fresnel rim | centre almost clear |
| Nucleus | `#7A3FA0` | inner, lower rim power |
| Membrane lipids | heads `#F6C9D3`, core `#B8607A` | instanced spheres on a curved sheet |
| Receptor / protein | `#2EC4B6` off, `#7CFFE9` active (emissive) | state change = colour + glow |
| Natural ligand | `#FFD166` | small sphere |
| Drug | `#4C8DFF` | distinct shape (fused spheres), never same silhouette as ligand |
| Signal / ions | `#FFE9A8` pulses | |
| Blood | cells `#C3243B`, plasma `#E9B872` | keep red for blood only |
| Labels / leaders | `#F2F7F8`, `#BFF5EC` | |

Light variation for print-like clinical look: background `#E4FFF6` → `#AADED1`, tissue warm `#FDD0C5`, labels `#204C3D`.

### Materials and light

- Fresnel shader for membranes and cells: alpha = base 0.05–0.1 + rim 0.8–0.9 · (1 − |n·v|)^2–2.5; `depthWrite: false`. Works with `InstancedMesh` (use `instanceMatrix` in the vertex shader).
- Proteins: `MeshStandardMaterial`, roughness 0.3–0.45, soft emissive for activity.
- Light: warm key upper-left, cool cyan rim from behind, hemisphere fill pink/teal. ACES tone mapping.
- Depth: floating particles at 25–35 % opacity, slight fog; background cells out of focus (smaller, dimmer).

### Scale journeys

- Organ → tissue → cell → membrane → molecule; one jump per 4–8 s.
- Transitions: push into a translucent surface and dip through its colour (0.4–0.6 s), or a match-cut on a round shape.
- State the scale change on screen ("Inside one cell") the first time.

### Mechanism grammar

- Each step is one physical event with its own sound: approach (2 s, ease-out with gentle wobble), bind (click, receptor glows), signal (pulses inward), block (drug docks with a heavier thud; next ligand approaches and is turned away), release.
- Show the natural process first, then the drug's effect on that same process from the same camera.
- Never imply speed or concentration with motion unless sourced; label "timing illustrative".
- Leaders point to the moving object each frame (project 3D positions); max 4 labels at once.

### Camera

- FOV 35–40° (16:9), 50–58° (9:16). Slow orbits ≤ 15°, push-ins 10–20 %. Lock during binding moments.

### Type

- Kicker 28 px caps `ILLUSTRATIVE MECHANISM`; titles 52–80 px 800 weight; labels 38–42 px; disclaimer 22–24 px on a soft dark band.

### Sound

- Fluid ambience bed (low-passed noise), soft clicks for binding, deeper thud for drug docking, a muted blip for blocked binding, gentle pulses for signalling. Calm, non-alarming music.

## Accuracy and safety rules

1. Every structure and step has a cited source (guideline, textbook, peer-reviewed review, regulatory label). No source, no shot.
2. Use "illustrative", "simplified", "not to scale" on screen when shapes, sizes or timings are invented.
3. Persistent small disclaimer: "Educational, not medical advice." For patient videos add "Talk to your doctor or pharmacist" in the end card.
4. No dosing, no treatment recommendations, no efficacy claims beyond the cited sources; no before/after miracle framing.
5. Brand and product names only with the user's permission and verified label information.
6. Sensitive imagery: no gore; surgical scenes stylised (matte tissue bands, no blood pooling) unless the brief requires and the platform allows it; age-gate decisions are the user's.
7. A qualified reviewer approves the mechanism sheet and the first full scene; record name/date in `brief.md` `## Decisions`.

### Demo

`examples/demo/` holds a finished 36 s, 16:9 film, "How Insulin Opens the Door": a dive from a field of muscle cells into the membrane, insulin binds its receptors, vesicles carry GLUT4 transporters up to fuse into the membrane, glucose enters through them; then the same shot with a weak response (insulin resistance, simplified) where one transporter arrives and glucose stays outside. Schematic, not to scale; no drugs, treatment or dosing; a persistent disclaimer tag and an end card. Silent with captions from `cc.srt`. Rebuild from the library root: `python3 tools/make_demo.py medical-3d-animation-style --gl swiftshader --workers 2`.

## Variations

1. **Bio-Glow Dark** (default): teal-black, pink fresnel cells, teal receptors.
2. **Clinical White**: high-key `#F4FBFA` studio, matte tissue, navy labels `#12304A`. For patient education and hospital use.
3. **Warm Tissue**: burgundy `#4F0A1E` to rose `#E7C1C3`, wet highlights, gold molecules. For physiology and blood flow.
4. **Atlas Section**: slate `#343C46` → `#B6C3D8` gradient, ivory bone, red muscle, orthographic orbit. For anatomy.
5. **Microscope**: transmitted-light look, pale `#C8ECF4` field, dark nuclei, slight chromatic fringe. For cell biology classes.

## Quality checklist

- [ ] `templates/moa-sheet.md` filled; every step links to a verified ledger row.
- [ ] Reviewer approval recorded for the mechanism and first scene.
- [ ] Disclaimer visible throughout; "illustrative / not to scale" where applicable.
- [ ] Ligand, drug and protein are distinguishable by shape and colour (colour-blind check).
- [ ] Natural process shown before the drug's effect, same framing.
- [ ] No dosing/treatment advice; no unsourced efficacy claims.
- [ ] Labels follow moving objects and stay in safe areas (check `__scene.texts(t)`).
- [ ] Both aspects composed; deterministic render; no console errors.

## Common mistakes

- Drugs that "attack" or "destroy" in a battle metaphor that misdescribes the mechanism.
- Molecules drawn the same size as cells without a scale note.
- Glowing everything: reserve glow for the state change.
- Showing the drug's effect without the normal process first.
- Medical claims written from memory.
- Disclaimer strip along the bottom edge: it collides with captions. Put the persistent tag top-right and the full disclaimer on the end card above `CCB`.
- Showing the "diseased" version in a new shot: replay the same shot with one parameter changed so the difference is the only thing that moves.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Translucent objects pop/flicker | `depthWrite: false`, render opaque objects first, keep transparent layers few. |
| Instanced fresnel renders black | Use `ShaderMaterial` with `#ifdef USE_INSTANCING` and `instanceMatrix`; check normals. |
| Membrane looks like a carpet of balls | Lower camera elevation, add the core sheet colour, use depth fog and fewer, larger heads in close-ups. |
| Labels drift off moving molecules | Project the mesh's current world position each frame. |
| Reviewer flags inaccuracy | Update the sheet first, then the scene; never patch only the visuals. |
| CPU WebGL (swiftshader) takes 15-40 s a frame | Thousands of instanced spheres plus MSAA are the cost. Keep instances near 2,000 at 10x7 segments, use `MeshLambertMaterial` for lipid heads, and turn `antialias` off for the final render (the demo reads `?aa=1` for previews). |
| Proteins look stuck on top of the membrane, not through it | Cut the bilayer: hide head instances with z > cut and clip the core plane with `material.clippingPlanes` (`renderer.localClippingEnabled = true`), sweeping the cut in over ~1.5 s. Make transporters slightly see-through (opacity ~0.8, `depthWrite: false`) so cargo in the channel shows. |
| A callout's leader runs through its own label | Put the label on a shelf at the leader's end, on the side away from the leader, and shift it sideways to stay in the safe area instead of flipping its alignment (template `callout`). |

## Works with

- Receives from: `video-explainer`, `deep-topic-research`, `source-verification`, `story-architecture`, `retention-scriptwriting`.
- Uses: `deterministic-canvas-engine` (render), `camera-direction-cinematics`.
- Hands off to: `voiceover-direction` (calm, reassuring read), `sound-design-mix`, `video-assembly-render`, `video-quality-review`.
- Alternatives: `kurzgesagt-style`, `whiteboard-sketch-style`, `branch-education-cutaway-style`.

Files: `templates/scene.html` (receptor blocker MOA), `templates/moa-sheet.md`, `references/bio-recipes.md`, `examples/antihistamine-request.md`.
