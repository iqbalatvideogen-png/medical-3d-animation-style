# Worked example: "Make a 3D medical animation of how antihistamines stop allergy symptoms"

## Request

> 3-minute patient-education video plus a 40 s Short. Clean medical 3D, no brand names.

## Questions asked

1. Audience → patients. Reviewer → the user's pharmacist colleague (name recorded in `brief.md`).
2. Sources → user supplies a public health service page and a pharmacology textbook chapter; `deep-topic-research` adds a review article. All steps verified with `source-verification`.
3. Look → Clinical White for the Short, Bio-Glow Dark for long-form (user chose both after seeing stills).

## Mechanism sheet (gate 1, excerpt)

| # | Step | Natural / drug | Ledger |
| --- | --- | --- | --- |
| 1 | Allergen contacts immune cells in the nose lining | natural | R03 |
| 2 | Mast cells release histamine | natural | R04 |
| 3 | Histamine binds H1 receptors on nearby cells; symptoms follow | natural | R05 |
| 4 | Antihistamine occupies H1 receptors | drug | R07 |
| 5 | Histamine cannot activate occupied receptors; fewer symptoms | drug | R07–R08 |

Simplifications: receptor shape invented, histamine and drug drawn as spheres, release timing compressed. On screen: "Illustrative model · not to scale". The wording avoids describing the drug as "destroying" histamine.

## Representative sample (gate 3), 18 s

Built from `templates/scene.html` with the generic labels replaced by "Histamine", "H1 receptor", "Antihistamine" (all sourced rows).

| t (s) | Shot | Label | SFX |
| --- | --- | --- | --- |
| 0–5 | Cell field, push into one cell | "One cell" | fluid ambience, dive |
| 5–11 | Histamine binds two receptors, receptors glow, signal pulses | Receptor, Histamine | soft clicks |
| 11–14 | Antihistamine docks on the third receptor | Antihistamine | thud |
| 14–18 | Histamine approaches the occupied receptor and drifts away | "No room to bind" | muted blip |

## Disclaimers

Persistent "Educational, not medical advice." End card: "Talk to your doctor or pharmacist about allergy treatment."
