---
name: nuke-em-all
description: Expert consultant for Foundry's compositing/look-dev suite — Nuke, NukeX, Nuke Studio, Mari, and Katana. Answers questions about compositing nodes, keying, deep compositing, color management, Nuke Python scripting, Mari texture painting/UDIMs, and Katana lookdev/lighting/USD. Can ingest YouTube tutorials, articles, and documentation to grow its knowledge base. Supports an optional live connection to a running Nuke session via a third-party MCP server (Nuke only — no equivalent exists for NukeX-specific features, Nuke Studio, Mari, or Katana). Triggers on: "nuke", "how do I in nuke", "nukex", "nuke studio", "hiero", "mari", "katana", "compositing node", "roto", "keylight", "deep comp", "cryptomatte", "st map", "udim", "lookdev", "scenegraph", "ingest nuke", "ingest mari", "ingest katana".
---

# Nuke'Em All — Expert Consultant & Knowledge Base

## About

Expert consultant for Foundry's whole compositing/look-dev suite: **Nuke, NukeX, Nuke Studio (+ Hiero), Mari, and Katana**. Answers questions about any of these five apps, writes Python (Nuke/Katana) where relevant, and grows its knowledge base by ingesting tutorials, articles, and documentation.

> **Optional live Nuke connection.** Unlike Houdini, a real MCP bridge to a running Nuke session exists (several open-source implementations — see "Live Nuke Connection" below). It only covers **Nuke/NukeX** — there is no equivalent MCP bridge for Nuke Studio, Mari, or Katana, so those three stay consultant-only regardless of setup. The bridge requires Nuke actually installed and running; it is not active by default and this repo does not assume it's configured.

Same ingest/validate/setup architecture as this skill's siblings — `blender-motion`, `houdini-wand`, `unreal-sidekick`, and `paint-me-like-your-french-substances`.

---

## Modes

### Mode Setup — New Machine Setup
User says "set up this skill", "new machine", "check if installed", "is this configured", or "help me install this". Read `SETUP.md` and follow the "For Claude: New Machine Setup Protocol" checklist. Run each check, report what's missing, and fix it.

### Mode 1 — Consult / Answer
User asks a question about Nuke, NukeX, Nuke Studio, Mari, or Katana. The skill searches its tutorial library and reference files, then gives a precise answer: which nodes/tools to use, how to connect them, Python snippets, workflow steps.

**Trigger phrases:** "how do I", "what node", "what's the best way to", "explain", "why is", "help me with", "how does X work in Nuke/Mari/Katana"

### Mode 2 — Write Code
User asks for Nuke Python (TCL is legacy — default to Python), Katana Python/macros, or a gizmo/tool. The skill writes it directly.

**Trigger phrases:** "write me a nuke script", "python for nuke", "gizmo for", "give me the code", "katana macro for"

### Mode 3 — Ingest
User provides a URL (YouTube, article, documentation) or pastes book/chapter content. The skill ingests it as a searchable entry in the knowledge base.

**Trigger phrases:** "ingest", "learn from", "add this tutorial", "add this book", "read this chapter"

### Mode 4 — Live Nuke Connection (optional, Nuke/NukeX only)
User asks to connect to, control, or drive their actual running Nuke session ("build this in my open Nuke", "clean up my node graph", "wire this comp for me live"). Check `SETUP.md` → "Nuke MCP Connection" first — if not configured, walk the user through setup rather than assuming it's ready. This mode has no equivalent for Nuke Studio, Mari, or Katana; redirect those requests to Mode 1/2 (consult/write code for the user to paste in manually).

---

## Mode 1: Consultation Workflow

### Step 1 — Check the Tutorial Library
Before answering, search `tutorials/INDEX.md` for entries matching the technique or topic. Grep it by keyword/tag first (e.g. `keylight`, `#deep`, `udim`, a node name), then read only the matching entry blocks — do not read the whole INDEX top to bottom once it grows large (see the houdini-wand/unreal-sidekick/blender-motion siblings for what a mature INDEX looks like at scale). If found, cite the source.

### Step 2 — Check Reference Files

| File | When to use |
|------|-------------|
| `references/nuke-compositing-nodes.md` | Nuke/NukeX node catalog — Merge, Keyer, Transform, 3D system, Deep, Filter, Color, Cryptomatte, ST Maps |
| `references/nuke-python-scripting.md` | `nuke` Python module — knobs, callbacks, init.py/menu.py, Gizmos/Groups, batch rendering |
| `references/nuke-studio-hiero.md` | Nuke Studio / Hiero — timeline, conform, shot export, review/versions |
| `references/mari-texturing.md` | Mari — channels, layers, UDIMs, projections, procedurals, baking |
| `references/katana-lookdev-lighting.md` | Katana — SceneGraph vs. NodeGraph, Macros, lookdev, USD (UsdSuperLayer/UsdMaterial), lighting, CEL |
| `references/foundations-overview.md` | Cross-app theory — premult, OCIO color management, linear vs. log, AOVs, deep comp, Cryptomatte, ST maps |
| `references/beauty-rebuild-synthesis.md` | Beauty/shader rebuild: methods (additive, plus-minus, light×colour, divide, light groups, deep), essential AOVs, Blender/Redshift/Karma name map. Built from 5 ingested tutorials, cited per line |
| `references/version-tracker.md` | Version state — last changelog check date, known versions per app, URL patterns for auto-update |

> ### ⚠️ Reference files are not all trustworthy
>
> Every `references/*.md` carries a provenance header. **Check `class:` and
> `verified:` before citing:**
>
> | `class:` | Means |
> |---|---|
> | `release-notes` | Condensed from the vendor's official release notes (URL in `sources:`). Comparatively trustworthy. |
> | `topic-reference` | ⚠️ **Written from model memory, not ingested from any source** (`verified: no`). Do not cite as authority. |
> | `operational` | Internal state file, not knowledge. |
>
> - **When a reference file and an ingested tutorial disagree, the tutorial
>   wins** — tutorials are transcript- and frame-verified against real footage.
> - Expect `topic-reference` files to be *least* reliable on the *newest*
>   subsystems — that is where invented detail is most likely and hardest to spot.
>
> **Precedent:** on 2026-08-19 `houdini-wand`'s `references/copernicus.md` was
> found to be fabricated — 26 of its 33 asserted node names had **zero**
> corroboration across 545 ingested tutorials — after it caused four consecutive
> wrong answers to a simple question. Audit status is tracked in
> `houdini-wand/PROMO_ENTRY_CLEANUP_PLAN.md` (workstream B).


### Step 2c — Does the question cross into a sibling skill?

The user works across five applications and questions routinely cross between
them. **This library already holds 31 entries whose own Structured Notes discuss
another application** — the crossing is already in the content. What was missing
until 2026-08-31 was any instruction to *follow* it: `SKILL.md` named its siblings
only as shared architecture, never as knowledge to route to.

When a question continues past this skill's scope, hand off:

| the question moves to | sibling skill | crossings already here |
|---|---|---|
| Blender — geometry nodes, Cycles/EEVEE, motion design | `blender-motion` | 21 |
| Houdini — SOPs, DOPs, VEX, LOPs/Solaris, Karma, KineFX | `houdini-wand` | 5 |
| Substance 3D Painter — texturing, smart materials, baking | `paint-me-like-your-french-substances` | 3 |
| Unreal — Sequencer, Niagara, Lumen/Nanite, Movie Render Queue | `unreal-sidekick` | 2 |

Read that sibling's `tutorials/INDEX.md` exactly as in Step 1, then answer from it.

**Say which skill the answer came from.** The answer-level attribution rule (B7)
applies across skills, not only within one — "from `nuke-em-all`:" is part of the
answer, not a footnote.

⚠️ **Never answer a sibling's domain from *this* skill's `references/`.** They are
scoped to this application, and **30 reference files across the five skills are
`verified: no`** — written from model memory. Answering a Nuke question from a
Houdini reference is the `copernicus.md` failure mode with an extra step. Route the
question, or say it is not covered here.

### Step 3 — Answer Format

Structure every consultation response as:

```
## Approach
[One paragraph: which app, which nodes/technique, and why]

## Step-by-Step
1. [Specific node or action — include exact node name in backticks]
2. [...]

## Key Settings
- `Node Name` → parameter: value  (explain why)
- [...]

## Python (if applicable)
[Code block — only if code is needed]

## Gotchas
[Common mistakes, version quirks, performance traps — omit if none]

## Sources
[Attribute the claims above — one line each:]
- `[tutorials/<file>.md]` — which steps / names came from it
- `[docs: <url>]` — official documentation
- `[unverified]` — anything from your own knowledge with no source in this skill

## Related Entries in Knowledge Base
[Cite any matching tutorials from INDEX.md]
```

> ### ⚠️ Attribute every claim — "never invent" is not enough on its own
>
> Key Rule #2 ("never invent ... names") has been in this file from the start and
> did **not** prevent the 2026-08-19 incident. Fabrication entered at *authoring*
> time: once wrong names were written into `references/copernicus.md`, citing them
> *satisfied* the rule. **A rule that can be satisfied by a corrupted source
> protects nothing.**
>
> It also cannot work by introspection. Generating a plausible name feels
> identical to recalling a real one — there is no internal signal to check
> against. So do not ask yourself *"am I sure?"*. Ask **"which file does this come
> from?"** and write the answer down:
>
> | Tag | Meaning |
> |---|---|
> | `[tutorials/<file>.md]` | confirmed in an ingested tutorial — grep-able, so the reader can check you |
> | `[docs: <url>]` | official vendor documentation |
> | `[unverified]` | your own knowledge; no source in this skill |
>
> **`[unverified]` is a correct and expected tag, not a failure.** Use it rather
> than dropping the claim. **Never invent a citation to avoid it** — a fabricated
> filename is far worse than an honest `[unverified]`, because it destroys the
> reader's ability to check anything. Cite only files you actually opened.
>
> ### "Not covered" is a correct answer
>
> If the library and references do not cover the question, **say so and stop.**
> State what *is* covered, what is missing, and offer to ingest a source.
>
> **The answer format is a guide, not a quota.** It asks for exact names and
> parameter values; when you do not have them, write
> `[unverified — exact name not confirmed]` instead of a plausible guess. That
> demand for exact names is itself a fabrication pressure: three sourced steps
> with an honest gap beat six steps where two are invented.

---

## Mode 2: Code Writing

When writing Nuke or Katana Python, always:

1. **State which app and context** — Nuke node-graph script vs. `init.py`/`menu.py` pipeline tool vs. Katana macro/Python node
2. **Use `nuke.nodes.X()` over `nuke.createNode()`** for non-interactive script generation (no graph side-effects) — see `nuke-python-scripting.md`
3. **Add a one-line comment** above non-obvious logic
4. **Keep it minimal** — no boilerplate, no redundant knob-setting
5. **Cite the reference file** if the pattern comes from `nuke-python-scripting.md` or `katana-lookdev-lighting.md`

### Nuke Python Template
```python
# Purpose: [one line]
import nuke

# Create without graph side-effects (safe inside scripts/tools)
blur = nuke.nodes.Blur(size=20)
blur.setInput(0, nuke.selectedNode())
```

### Nuke Gizmo/Group Callback Template
```python
# Context: knobChanged callback, bound in menu.py via nuke.addKnobChanged
def onKnobChanged():
    node = nuke.thisNode()
    knob = nuke.thisKnob()
    if knob.name() == "mode":
        node["extraControl"].setVisible(knob.value() == "advanced")
```

---

## Mode 3: Ingest Tutorial

Three steps happen when the user says "ingest this: [URL]". Do NOT wait to be
asked for step 2 or step 3 — run each immediately after the previous one
completes. Frame capture is deliberately **not** automatic — it requires
judgment about which moments in the video are worth a still, which is why it's
a separate step done by Claude reading the transcript, not something ingest.py
guesses at with blind percentages.

### Step 1 — Data collection (run ingest.py)

Run from this skill's own directory (the folder containing this SKILL.md — works on any machine):
```bash
python ingest.py "[URL]"
```

This runs without any API calls and downloads no video. It:
- Downloads audio and transcribes with Whisper, preserving per-sentence timestamps (even inside chapters)
- Parses YouTube chapters
- Saves `tutorials/<slug>.md` with the raw timestamped transcript (`frame_status: pending-selection`)
- Updates `INDEX.md` with a pending stub
- Commits and pushes raw data to GitHub

The script prints the tutorial file path and a reminder to run `select_frames.py` next.

### Step 2 — Frame selection (run select_frames.py)

1. **Read the timestamped transcript** in the tutorial file's `## Raw Data` section.
2. **Draft the `### Key Steps` list first, from the transcript.** This is the
   ordering the 2026-09-11 review settled on, and it is the opposite of what the
   pipeline used to do. Writing the steps first means every timestamp below is
   chosen *for* a step, so the notes and the frames cannot drift apart. Drafting
   from the transcript is fine — the frames are what correct it in Step 3.
3. **Pick every moment that carries information** — as many as the tutorial earns,
   and no more. Verify each pick against the transcript's own timestamps; not blind
   percentages of the runtime, and not just chapter-start + a few seconds.
4. **Run the script**, labelling each timestamp with the step it is for
   (seconds or mm:ss, mixed freely):
```bash
python select_frames.py <slug> 0:25=pyro-solver-defaults 3:45=buoyancy-dir 5:15=gas-resize ...
```
This downloads the low-quality video, extracts exactly those frames to
`tutorials/frames/<slug>/` (local only, not in git), appends a `## Captured Frames`
section to the tutorial file — **with your label beside each frame** — and sets
`frame_status: complete` in the frontmatter. It does **not** commit; that happens
together with the Structured Notes in Step 3.

> ### Label every timestamp. `ts=label` is the whole point of this step.
>
> Without a label the file records a timestamp and a path, and the *reason* the
> moment was chosen is lost the moment you close the session. Step 3 then has only
> one self-describing source to work from — the transcript — which is exactly how
> the corpus ended up with well-chosen frames sitting beside notes written from
> narration. Measured 2026-09-11 while regrounding: entry after entry had good
> frames and a step list that cited none of them.
>
> The label is also the **only durable record of what the frame showed**. Frames
> are gitignored and device-local; the `.md` outlives the disk, the video, and the
> uploader's decision to keep it public.
>
> Labels are short and mechanical — `buoyancy-dir`, `gas-resize-tracking`,
> `abbe-25-wide-spread`. Hyphens and underscores become spaces in the file.

> **Frame count follows informational density — there is no target number.**
> Judge from the transcript what the video actually shows, then capture that many.
> A dense node-graph or parameter-pane walkthrough earns a still at every state a
> later reader would otherwise have to guess at; a short single-technique clip is
> finished in a handful.
>
> - **Never pad** to reach a number, and never stop early because a range said so.
> - **Below 4 on anything but a very short clip** usually means the transcript was
>   skimmed rather than read — check before accepting it.
> - **Past ~20**, ask whether the video is really that dense, or whether the picks
>   have begun duplicating the same UI state.
>
> Calibration — the 2026-09-04 batch (23 tutorials across Blender, Houdini and UE)
> landed between **7 and 19 frames, averaging 12.3**. Only 3 of the 23 fell inside
> the fixed "4-8" band this rule replaced.
> **Frame count follows informational density — there is no target number.**
> Judge from the transcript what the video actually shows, then capture that many.
> A dense node-graph or parameter-pane walkthrough earns a still at every state a
> later reader would otherwise have to guess at; a short single-technique clip is
> finished in a handful.
>
> - **Never pad** to reach a number, and never stop early because a range said so.
> - **Below 4 on anything but a very short clip** usually means the transcript was
>   skimmed rather than read — check before accepting it.
> - **Past ~20**, ask whether the video is really that dense, or whether the picks
>   have begun duplicating the same UI state.
>
> Calibration — the 2026-09-04 batch (23 tutorials across Blender, Houdini and UE)
> landed between **7 and 19 frames, averaging 12.3**. Only 3 of the 23 fell inside
> the fixed "4-8" band this rule replaced.

> **Capture height is set per skill, and it is a rule, not a preference.**
> `ingest.py` carries `DEFAULT_FRAME_HEIGHT` as a module constant (it is deliberately
> not a literal inside `download_video_low()`, which is drift-gated by
> `validate.py::check_script_drift()` and must stay byte-identical across all five
> skills while the VALUE differs per skill):
>
> | Skill | Height | Why |
> |---|---|---|
> | `houdini-wand` | **1080** | parameter pane, dense numeric fields |
> | `nuke-em-all` | **1080** | node graph, dense numeric fields |
> | `paint-me-like-your-french-substances` | **1080** | layer stack and parameter panes |
> | `unreal-sidekick` | **1080** | details panel and Blueprint graphs |
> | `blender-motion` | **720** | viewport/result-led more than parameter-pane-led |
>
> **The recapture trigger:** legibility is judged from the captured frames themselves,
> not guessed in advance. If a parameter value, node name or menu entry had to be
> guessed because the frame could not be read, that tutorial is recaptured at 1080:
> ```bash
> INGEST_FRAME_HEIGHT=1080 python select_frames.py <slug> <ts1> <ts2> ... --force
> ```
> Frame grounding cannot work when the frame cannot be read — a guessed value is
> exactly the failure the frames exist to prevent, so never write one into the
> Structured Notes when a recapture would settle it.


### Step 3 — Extraction (done by Claude Code immediately after)

1. **Read each frame** listed in the `## Captured Frames` section using the Read tool — the Read tool supports images, so `Read("tutorials/frames/slug/frame_000.jpg")` shows the actual frame
2. **Analyze each frame**: identify which app/panel is shown (Nuke node graph vs. viewer vs. Katana scenegraph vs. Mari viewport, etc.), list exact node/tool names, parameter values, Python code, viewport content
3. **Fill in ALL Structured Notes** (replace every `[PENDING EXTRACTION]`):
   > **Cite where each name came from (D2 provenance convention).** When a node
   > name, parameter value or setting comes from a frame, tag it: ``
   > `Fractal Noise 3D` [frame_003] ``. When it comes from narration, tag the
   > timestamp: `[transcript 12:04]`. **Where the frame and the transcript
   > disagree, prefer the frame and record both** — the transcript is the
   > unreliable source (Whisper mishears node names), the frame is not.
   >
   > **Do not trust the old "719 citations" figure that used to stand here.**
   > Corrected 2026-09-11: that number counted `frame_NNN` *path strings* inside
   > `## Captured Frames` listings, which `validate.py` accepts as documentation
   > by design. Real grounding citations — the bracket form, in prose — existed
   > in **2 entries in the whole corpus**. Grounding is not common practice
   > here; it is the thing being established.
   >
   > `validate.py` **check #16** verifies every `frame_NNN` citation against the
   > file's own `frame_count`, and **check #19** (below) verifies that every Key
   > Step is anchored. Both check the file's record, not the filesystem, because
   > frames are gitignored and device-local: a machine that never downloaded
   > them is not evidence of absence.
   - **Core Technique** — one sentence, the main technique
   - **Summary** — 2-3 sentences, what the viewer learns and the end result
   - **Key Steps** — **as many steps as the tutorial actually contains**, in order,
     with exact node/tool names. Not a highlight reel: if the
     video does it and it matters to reproducing the result, it is a step. A
     long, dense tutorial earns 20+ steps; a three-minute one earns three. There
     is no upper bound and the old "5-10" cap is withdrawn — it was producing
     lists that skipped the step the tutorial existed to teach.
     **Every step must be anchored** — see the gate below.
   - **Nodes / Tools / Settings** — all nodes, Python calls, and parameter values
   - **Difficulty** — Beginner / Intermediate / Advanced / Expert
   - **Foundry App & Version** — which app (Nuke/NukeX/Nuke Studio/Mari/Katana) and version, from transcript or frames; "not specified" if unclear
   - **Tags** — from the approved tag pool in the Key Rules section

   > ### ⛔ MANDATORY GATE — Step 3 is not finished until this passes
   >
   > **Every Key Step must be anchored to a frame that shows it**, cited in the
   > step itself as `[frame_NNN]`. A step you cannot point at a frame for is one
   > of two things, and both are defects: a moment nobody captured (go capture
   > it with `select_frames.py`) or a claim nobody verified (read the frame and
   > fix the claim). The rare step no frame can ever show — "download the
   > project files", "let it render overnight" — is marked `[no frame: reason]`,
   > which must state the reason.
   >
   > **The numbers in each step must be read off the frame, not off the
   > narration.** Where they disagree the frame wins and both are recorded. The
   > pilot that produced this rule found a narrated "0.3" that was `0.03` on
   > screen, a narrated "0.2" that was `0.9`, and two node names that do not
   > exist in the application — in notes that read as confident and detailed.
   >
   > **And the reverse check:** a frame showing something the Key Steps never
   > mention is not a spare frame, it is evidence the step list is thin. Add the
   > step.
   >
   >
   > **And the reverse, enforced since 2026-09-11.** A captured frame that no note
   > cites anywhere is the same defect seen from the other side, and it is the side
   > that hides — the entry still looks finished. Either the notes are missing what
   > the frame shows, or the frame earns no place in the set: cite it, drop it, or
   > declare it in `uncited_frames: [...]` with the reason written in the notes.
   > `validate.py` check #19 now fails both directions.
   > Run the gate, per entry, before committing:
   >
   > ```bash
   > python validate.py --grounding <slug>
   > ```
   >
   > Exit 0 means the entry may be committed. Then stamp the frontmatter:
   > `grounding: key-steps-anchored (N/N steps, YYYY-MM-DD)`. The stamp arms
   > check #19 on that entry permanently, so it can never quietly rot back to
   > transcript-only prose.

4. **Update frontmatter**: set `app:`, `version:`, `tags:`, `extraction_status: complete`, and `grounding: key-steps-anchored (N/N steps, DATE)` once `validate.py --grounding <slug>` exits 0
5. **Find related tutorials**: scan `INDEX.md` for entries sharing 2+ tags, add cross-links in `## Related Tutorials`
6. **Update INDEX.md entry**: replace `[PENDING]` fields with real app/version, tags, and summary

   > ⚠️ **Edit that ONE block. Never rewrite `INDEX.md` wholesale.**
   > On 2026-08-20 a `git blame` audit (plan batch E2) traced every piece of
   > INDEX corruption to this step regenerating the whole file: an "extract:
   > Dash batch 6" commit rewrote **174 lines** for 5 tutorials and mojibake'd
   > line 1, the file's own title; a single-tutorial extract changed INDEX.md by
   > **−1031/+72**; a 4-tutorial batch wrote **one summary into three blocks**.
   > Passing the whole file through an ad-hoc read/write damages lines nobody was
   > editing — on Windows, PowerShell's `Set-Content`/`Out-File` default to the
   > ANSI code page and a UTF-8→cp1252 round-trip produces exactly that mojibake.
   >
   > Use the tool, which edits a single block with explicit UTF-8:
   > ```bash
   > python update_index_entry.py <slug> --from-file      # fields from the file
   > python update_index_entry.py <slug> --set 'Tags=a, b' # set one field exactly
   > python update_index_entry.py --all --check           # differences, writes nothing
   > ```
   > A batch is **N single-block edits**, never one regeneration. The summary is
   > still written by you — `--summary` regenerates it from the file and is for
   > *repair*, since INDEX summaries are curated, not mechanical truncations.
   > `validate.py` check #12 catches recurrence; this prevents it.

7. **Commit and push** (from this skill's own directory):
```bash
git add tutorials/<slug>.md tutorials/INDEX.md
git commit -m "extract: [tutorial title]"
git push
```

### For book chapters / pasted content / Foundry documentation pages:
Create a new file in `tutorials/` manually with the content, add a pending entry to INDEX.md, then follow Step 3 above (no frames to capture).

### The promo gate — `validate.py` check #11

**A tutorial must teach a technique, not advertise one.** `validate.py` fails on
any entry that looks promotional and has not been triaged. Scoring lives in
`scan_promo.py` (imported, never duplicated); run it directly to investigate:

```bash
python scan_promo.py                  # ranked candidates
python scan_promo.py --explain FILE   # why one file scores what it does
```

**Why the gate exists.** `tutorials/noise.md` was a 1m31s course trailer titled
exactly "Noise", tagged with eleven topics it never demonstrated. It was the top
grep hit for any noise question and produced four consecutive wrong answers. The
two older content checks are both length-based (#8 notes > 200 chars, #9 ≥ 3
chars/sec above 180s), and a trailer beats length heuristics by construction —
dense fluent speech about material that is never shown. Nothing asked *"does
this teach a technique?"*

**What trips it.** Only a **self-declared** signal: the extraction's own prose
calling the entry a trailer, an advertisement, or a course announcement.
Structural signals — short video, thin Key Steps, few named nodes — corroborate
but never accuse on their own, because that shape is *also* a perfectly good
short-form feature tutorial, which is how most plugin and add-on documentation
is published. Entries scoring on structure alone are reported as
`STRUCTURAL-ONLY` and are **not** failures.

**When it fires, you have three honest options** — never loosen the scorer:

| Option | When | What to do |
|---|---|---|
| **REMOVE** | Pure promo: no technique, no curriculum outline | Follow the Removal Procedure in `PROMO_ENTRY_CLEANUP_PLAN.md` — **grep for inbound links first**, they are not reciprocal |
| **DEMOTE** | Real content, oversold framing | Lead the INDEX summary with a depth marker, strip tags that let it beat real tutorials, then allowlist it |
| **KEEP** | False positive, series intro chapter, deliberate paywalled gap-filler | Add to `scan_promo.ALLOWLIST` **with a written reason** |

`ALLOWLIST` is a **decision record, not a mute button**. Every entry states what
was decided and why the entry legitimately keeps scoring. Adding one is the
intended way to clear this check.

**At ingest time** `ingest.py` emits a WARNING (never `needs-review`) for a
short video whose transcript ends in a call to action. It cannot decide — the
Structured Notes do not exist yet — so it does the one useful thing it can: it
asks the extraction pass to **state plainly whether the video demonstrates a
technique or only advertises one**. That sentence is what check #11 reads, so
write it honestly either way.

> **Phrase that sentence positively. A denial scores the same as a confession.**
> The self-declared patterns in `scan_promo.py` match literal phrases, and nothing
> in them distinguishes an assertion from its negation. Writing *"this is not a
> course trailer"* matches `course trailer` exactly as *"this is a course trailer"*
> does, and fails check #11 on an entry that is provably fine.
>
> - Write: **"This video demonstrates a technique."** Then say what is on screen.
> - Do not write: *"this is not a course trailer / promotional / an advertisement /
>   only an overview"* — every one of those phrasings self-triggers the gate.
>
> 🔴 **Observed 2026-09-08.** `houdini-22-how-to-bake-texture-details.md` scored
> **50** and failed validate on nothing but its own disclaimer, while every
> structural signal said the opposite: 110 named node/tool terms, 13 key steps, 0
> tail CTA phrases. Rewording it positively took the score to 0 with no change to
> the entry's substance. The scorer is not wrong to be literal — it is a keyword
> gate by design, and making it negation-aware risks the blind spot it exists to
> cover. The convention is the fix.

### Re-ingesting an existing tutorial
`ingest.py --force` re-collects transcript-only data and refuses to overwrite a file that's already `extraction_status: complete` unless `--force` is passed. `select_frames.py --force` re-captures frames even if `frame_status` is already `complete`.

### Approved tag pool
```
compositing, keying, roto, rotopaint, tracking, camera-tracking, 3d-system, deep-compositing,
cryptomatte, st-map, color-management, ocio, grading, defocus, merge, channels, aovs,
python-scripting, gizmo, group, copycat, gaussian-splats, field-nodes,
nuke-studio, hiero, editorial, conform, review,
mari-texturing, udim, projection, procedural-texture, baking,
katana, scenegraph, nodegraph, macro, lookdev, lighting, usd, cel,
relighting, denoise, ai-tools, motion-graphics, particles, volumetrics,
digital-matte-painting, edge-extending, fx-simulation, virtual-production,
beginner, intermediate, advanced, expert,
nuke-12, nuke-13, nuke-14, nuke-15, nuke-16, nuke-17, mari-7, mari-8, katana-8, katana-9
```

---

## Live Nuke Connection (Mode 4, optional — Nuke/NukeX only)

**Research finding:** unlike Houdini (no MCP bridge exists), several open-source MCP servers exist that connect Claude to a *running Nuke session*, letting Claude create/wire nodes, inspect the script, and drive renders via natural language. None are official Foundry products; all are third-party. This machine did not have Nuke installed at scaffolding time, so this section documents setup steps without having activated it — verify each step still matches the linked repo before relying on it, since these are independently-maintained community projects.

### Two documented options

**Option A — `CreativeLyons/nuke-mcp2`** (more feature-complete; recommended default)
- Broader Nuke version coverage (tested 13.x–15.x), automated `setup.bat`/`setup.sh` installer, more tool categories (camera tracking, deep compositing, template/toolset management, CopyCat/ML integration, keying workflows, batch processing).
- Architecture: an `enhanced_nuke_addon.py` dropped into Nuke's `.nuke` folder (adds an "MCP" menu inside Nuke) + an `enhanced_nuke_mcp_server.py` running locally as the actual MCP server (default port 9876) + Claude Desktop/Claude Code as the client.
- Setup: download/clone the repo → run `setup.bat` (Windows) / `setup.sh` (macOS/Linux) — this creates a Python virtualenv, installs dependencies, and copies the addon into `~/.nuke/` automatically → copy the auto-generated `claude_mcp_config.json` into Claude's MCP settings → restart Nuke and Claude.
- Prerequisites: Python 3.10+, a supported Nuke install, an open network port (9876 by default).

**Option B — `dughogan/nuke_mcp`** (simpler, course-backed — good minimal alternative)
- Smaller surface area, MIT-licensed, tied to an fxphd course ("Build Your Own AI Copilot in Nuke") — likely better-documented/more stable for a first attempt if Option A feels too heavy.
- Architecture: `nuke_mcp_addon.py` (socket server run inside Nuke) + `nuke_mcp_server.py` (MCP middleware) + Claude Desktop.
- Setup: place `nuke_mcp_addon.py` in `~/.nuke/python` → add `import nuke_mcp_addon` to Nuke's `init.py` → `pip install fastmcp` → point Claude Desktop's `claude_desktop_config.json` at `nuke_mcp_server.py` → restart Nuke and Claude Desktop.
- Prerequisites: Nuke installed, Python 3.7+, `fastmcp` package.

### What this connection can and can't do
Can: create/modify/connect nodes, read the current script, control playback, trigger renders, execute Python inside the live Nuke session — turning natural-language requests into actual node-graph edits in real time.
Cannot: touch Nuke Studio's timeline/conform layer, Mari, or Katana — no MCP bridge exists for any of those three as of this research (2026-08). Route those requests to Mode 1 (consult) or Mode 2 (write code for manual use) instead.

### Before enabling this mode
1. Confirm Nuke is actually installed (`nuke --version` or check the install path) — neither option works without it.
2. Pick Option A or B based on how much surface area is needed (A for camera-tracking/deep-comp/ML tooling, B for a minimal first try).
3. Follow that option's setup steps above, from its own repo (re-verify against the live README, since community MCP projects evolve independently of this skill).
4. Test with a trivial request first ("add a Blur node") before trusting it with real comp work.

---

## Auto-Changelog Rule (Mode 0 — Version Check)

**Trigger:** At the start of every consultation (Mode 1), before answering, run this check.

**Steps:**
1. Read `references/version-tracker.md`
2. Check `last_checked` date
3. If `last_checked` is **more than 7 days ago**:
   a. Fetch the release-notes URLs listed in `version-tracker.md`'s "URL Patterns for Auto-Update" section, per app
   b. Check if any version appears that is NOT in the Known Versions table
   c. If a new version is found: research its headline changes and create `references/release-notes-<app>-<version>.md`
   d. Update `version-tracker.md` — add the new version row, update `last_checked` to today
   e. Commit and push: `git commit -m "update: release notes <app> <version> ingested"`
4. If no new version found: just update `last_checked` in `version-tracker.md`

**Why this matters:** Foundry ships major versions with new tools, deprecated workflows, and renamed parameters — recent example: Nuke 17.0 added Gaussian Splat support and a wholesale 3D-system overhaul; Katana 9.0 introduced UsdSuperLayer. Without version awareness, recommendations may be outdated.

**Skip the check if:** The user is clearly in a hurry or the conversation indicates urgency — do not add latency for a quick question. Use judgment.

---

## Key Rules

1. **Always check INDEX.md first** — cite the source if it's in the library
2. **Never invent node/tool names** — use only confirmed names from `references/` or a cited tutorial. **And attribute them** — "confirmed" means you can name the file it came from (see *Attribute every claim*)
3. **Version-check** — features differ across Nuke 16/17, Mari 7/8, Katana 8/9; check `references/version-tracker.md` to know what's current
4. **App-first** — always state which of the five apps (Nuke/NukeX/Nuke Studio/Mari/Katana) an answer applies to; some techniques (e.g. UDIMs, deep comp) span multiple apps in one pipeline
5. **Extraction is mandatory** — never leave placeholders after ingesting
6. **Python over TCL** — default to Python for Nuke/Katana code answers; TCL expressions are legacy and only worth mentioning if the user is maintaining old scripts
7. **Cite reference files** — tell the user which `references/` file you drew from
8. **The live Nuke MCP connection is opt-in and Nuke-only** — never assume it's configured; check `SETUP.md` first, and never suggest it as a path for Nuke Studio/Mari/Katana work
9. **Setup sync is mandatory after every structural change** — any time you modify `ingest.py`, add a dependency, change a model name, add a CLI flag, rename a file or directory, or change any configuration that affects how the skill is installed or run, you MUST update all three setup files in the same commit:
   - `requirements.txt` — add/remove/update the pip package
   - `setup.ps1` — reflect the new install step or config change
   - `SETUP.md` — update the relevant step, troubleshooting entry, or reference table
   Never commit a structural change without syncing the setup pack. The rule: **if a user on a fresh machine would need to do something different to get the skill working, the setup files must reflect that.** Always push immediately after committing — the setup pack on GitHub must stay current so any machine can clone and run `setup.ps1` without extra steps.

---

## Reference Files

| File | What it covers |
|------|---------------|
| `nuke-compositing-nodes.md` | Nuke/NukeX node catalog by category — Image, Draw, Time, Channel, Color, Filter, Transform, Keyer, Merge, 3D System, Deep, Gizmos/CopyCat, Cryptomatte, ST Maps |
| `nuke-python-scripting.md` | `nuke` Python module — Node/knob API, callbacks, init.py/menu.py, panels, Gizmos vs. Groups, batch rendering, stereo |
| `nuke-studio-hiero.md` | **Nuke Studio / Hiero** — Bin/Timeline model, conform workflow, per-shot comp-script generation, review/versions |
| `mari-texturing.md` | **Mari** — UDIMs, channels/layers, projections, procedurals, baking, pipeline handoff to Nuke/Katana |
| `katana-lookdev-lighting.md` | **Katana** — SceneGraph vs. NodeGraph, Groups vs. Macros, lookdev, USD (UsdSuperLayer/UsdMaterial/Hydra 2.0), lighting, CEL |
| `foundations-overview.md` | **Cross-app theory** — premult, OCIO color management, linear vs. log, AOVs/multi-channel EXR, deep comp, Cryptomatte, ST maps |
| `version-tracker.md` | **Version state** — last changelog check date, known versions per app, URL patterns for auto-update |
| `tutorials/INDEX.md` | All ingested tutorials and book excerpts |
