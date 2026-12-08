---
class: corpus-map
verified: yes
sources:
  - "tutorials/nuke-02----how-to-rebuild-a-beauty-pass.md"
  - "tutorials/nuke-03----how-to-rebuild-a-beauty-pass-02.md"
  - "tutorials/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh.md"
  - "tutorials/elevate-your-renders-in-post-nuke-compositing-full-workshop.md"
  - "tutorials/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-.md"
  - "tutorials/intro-to-nuke-for-3d-artists---full-vfx-course.md"
  - "tutorials/how-to-use-nuke-to-composite-blender-renders.md"
  - "houdini-wand/tutorials/designing-destruction-wk8-10-aovs.md"
last_verified: 2026-12-08
version_basis: "methods are renderer/version independent; Karma names from Houdini 22 karmautils.py as read for D:/Tools/BackToBeauty"
# Synthesis of the ingested beauty-rebuild tutorials (2026-12-08). Every method and
# rule below cites the entry it comes from. Lines tagged [unverified] are my own
# reasoning, not shown in any tutorial.
---
# Beauty rebuild (shader rebuild / back-to-beauty): methods, passes, Karma mapping

## 1. The methods

| # | Method | Maths | Gives you | Source |
|---|---|---|---|---|
| A | **Additive rebuild** | Shuffle every light AOV, chain `Merge plus` | each light component gradeable alone | Fiesta 02 (frames show `over`, which only works because AOVs have no alpha), VFX Showdown "PLUS", Intro to Nuke for 3D Artists |
| B | **Subtractive (plus–minus)** | `Merge minus` = A − B: beauty into A, pass into B, correct, `plus` back | touch only the passes you edit; untouched light stays inside the original beauty, so nothing is lost | Fiesta 03 |
| C | **Light × colour (plus-multiply)** | (direct + indirect) × colour, then plus the components | light and surface colour separate: hue-shift the colour without changing the lighting, grade the light without changing the colour | VFX Showdown "PLUS_Multiplay" (Redshift Raw × Filter), Elevate (Blender Direct/Indirect/Color) |
| D | **Divide-multiply** | lighting ÷ colour = raw light, then × colour | method C when the renderer has no raw pass | VFX Showdown "PLUS_Divide_Multiplay" |
| E | **Light groups** | the same components split per light (LPE tag) | relight per lamp in comp | Karma "Split per LPE Tag" (houdini-wand wk8-10); per-light passes in Intro to Nuke for 3D Artists |
| F | **Deep** | do A–E per element in 2D, copy alpha, premult, precomp, `DeepRecolor` onto the deep EXR, `DeepMerge` | automatic holdouts between overlapping/semi-transparent elements; deep fog cards, DeepCrop, deep defocus with no edge artefacts | Intro to Deep Compositing; fake deep from a depth pass (`DeepFromDepth`) in Elevate |

**These are layers, not rivals.** C and D are A with more control per component; E is A/C done per light; F wraps any of them per element. B is the only real alternative to A: it edits the beauty in place instead of replacing it.

## 2. Rules every source agrees on

1. **Always `plus`** to add light passes. Not over, not screen (VFX Showdown; Intro to Nuke for 3D Artists).
2. **`minus` is ordered:** Nuke's minus is A − B, so the beauty goes into A and the pass into B (Fiesta 03, frame_001). `from` is the reverse, B − A (VFX Showdown uses it for the leftover).
3. **Check the rebuild against the beauty before grading anything.** Flip viewer inputs (Fiesta 02); compare 1:1 (VFX Showdown).
4. **Leftover:** if the passes don't add up, sum all raw passes *before any correction*, `from` the beauty, plus the difference into the corrected rebuild. Treat it as a safety net: the fix is to render the right passes (VFX Showdown).
5. **Order sets what a correction affects.** A depth-masked darkening placed before the glossy plus darkens the surfaces but keeps their reflections (Elevate).
6. **Alpha:** unpremult/grade once on the whole rebuild, copy the **original** alpha back, premult once. Summed per-pass alphas are wrong (Intro to Nuke for 3D Artists; Deep workflow). Blender denoises each pass separately, so colour passes need the template's premult step (Blender→Nuke template entry).
7. **Utility passes stay out of the rebuild stream.** Remove crypto, take it from a side branch when needed (Deep workflow). Depth should be rendered without anti-aliasing for fog/defocus (Intro to Nuke for 3D Artists).
8. **Render only what you'll use;** every AOV costs render time (houdini-wand wk8-10).

## 3. Which passes, by priority

| Priority | Passes | Why / source |
|---|---|---|
| **Rebuild core** | diffuse, specular/reflection, transmission/refraction, SSS, emission (+ environment/background if visible) | they sum to the beauty; Fiesta 02 minimum list; Elevate; Karma core |
| **Colour/light split** (method C) | direct + indirect per component **and** a colour (filter/albedo) pass | VFX Showdown, Elevate |
| **Per-light** (method E) | core passes split per LPE tag | Karma wk8-10 |
| **Utilities** | depth (no-AA), Cryptomatte, P (world position), N, motion vectors | masks, fog, defocus, relight, motion blur; Fiesta 02 minimum includes Z and crypto; Karma wk8-10 minimum: emission, crypto, depth, diffuse per light |
| **Advanced only** | shadow / beauty-unshadowed, AO, Object ID | "unshadowed is for advanced compers" (wk8-10); Object ID masks (VFX Showdown city scene) |
| **Deep** | a deep EXR beside the 2D multi-pass EXR | Deep workflow; costs disk and speed (precomp the heavy layers) |

## 4. Same idea, three renderers

| Component | Blender/Cycles (Elevate) | Redshift (VFX Showdown) | Karma (Houdini 22 names) |
|---|---|---|---|
| diffuse | Diffuse_Direct + Diffuse_Indirect, × Diffuse_Color | DiffuseLightingRaw × DiffuseFilter; GIRaw × DiffuseFilter | `combineddiffuse` (= direct + indirect, colour already in), or `directdiffuse` / `indirectdiffuse` |
| reflection | Glossy_Direct + Glossy_Indirect, × Glossy_Color | ReflectionsRaw × ReflectionsFilter; SpecularLighting (no filter) | `combinedglossyreflection` (+ direct/indirect) |
| refraction | Transmission_Direct + _Indirect, × _Color | RefractionsRaw × RefractionsFilter | `glossytransmission` |
| emission | Emission | (emission pass) | `combinedemission` |
| other | Environment | GI, Shadows, AO, Depth, N, P, PuzzleMatte | `sss`, `volume`, `visiblelights`, `coat` (a control pass inside reflection), `albedo`, `shadow`, `beautyunshadowed` |

**Karma consequence [unverified: my reading of the names above, check on a real render]:** Karma has a colour pass only for diffuse (`albedo`), so method C/D is possible only for diffuse: `combineddiffuse ÷ albedo` = diffuse light, × (graded) albedo. Watch for divide-by-zero where albedo is black and for edge pixels, where VFX Showdown's own divide/`from` experiment produced negative values. Reflection, refraction, SSS and emission stay additive (method A). Per-light control comes from LPE tags (method E), which Karma supports natively.

## 5. How D:/Tools/BackToBeauty compares (2026-12-08)

- **Has:** method A with Karma core components, the leftover check (`RES_leftover`, matching rule 4), and light-group split (method E, built in the Houdini shelf tool).
- **Missing:** method B (subtractive, edit-only-what-you-touch); method C/D for Karma diffuse via albedo; the explicit single unpremult / copy-original-alpha / premult stage (rule 6); a crypto `Remove` on the rebuild stream (rule 7); a deep branch (method F: DeepRead + DeepRecolor per element); depth no-AA guidance; CG vs Studio OCIO config choice.
