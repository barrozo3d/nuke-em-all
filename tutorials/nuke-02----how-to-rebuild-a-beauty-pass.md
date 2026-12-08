---
title: Nuke 02 -- How to Rebuild a Beauty Pass
source: YouTube
url: https://www.youtube.com/watch?v=6vxc61zriAQ
author: Fiesta VFX
ingested: 2026-12-08
app: "Nuke"
version: "not specified"
tags: [compositing, aovs, channels, merge, grading, beginner]
extraction_status: complete
frames_dir: tutorials/frames/nuke-02----how-to-rebuild-a-beauty-pass/
frame_count: 9
frame_status: complete
uncertainty_frames: []
grounding: key-steps-anchored (10/10 steps, 2026-12-08)
frame_selection: explicit-timestamps (supplied to select_frames.py; NOT evidence that the frames were read -- see `grounding:`)
---

# Nuke 02 -- How to Rebuild a Beauty Pass

**Source:** [YouTube](https://www.youtube.com/watch?v=6vxc61zriAQ)
**Author:** Fiesta VFX
**Duration:** 9m20s | 1 section(s)

---

## Raw Data (for Claude Code extraction)

Frames captured — see "Captured Frames" section below.


### Full Content [0:00]
**Transcript (timestamped):**
[0:00] In this video, we're going to tackle the shuffle node. If you hit tab, just type in shuffle,
[0:13] you can see it here. This shuffle node, you could think of it as sort of like a switcher
[0:23] for a channel. If you think of the information coming from this image, you have all the information
[0:36] here, you have RGB, alpha, and all the AOVs that I put in, so there is diffuse, specular,
[0:46] transparency, and all that. So they're all traveling down this pipe. Shuffle will let
[0:54] you single in on one of the channels. Think of it like you're switching channels on a TV.
[1:04] So I can plug this in, and in my shuffle node, here in the input layer, I can pick one of
[1:12] the AOVs. The list here is going to change depending on what AOVs are included in this
[1:19] EXR. So for me, I only output the more basic ones, so diffuse, direct, emission, indirect,
[1:26] specular, SSS, subsurface scattering, and transmission. So what I want to do is I want to pick one
[1:37] of these. So let's say I want diffuse. If I press one, so it's only showing me the diffuse
[1:46] channel. In your shuffle node, if you go to the node tab, I can type in a label. So this
[1:58] is diffuse, so I type in diffuse. So I can see what it is. Now, again, just to organize
[2:08] things, especially if you're OC, I can hit control and create a node here. It's actually
[2:16] called a dot I just found out. And I can break it to the one side. So if I have other AOVs
[2:25] that I want to edit, I can break this again, adjust the dot, and I can now add more shuffle nodes.
[2:36] And one thing to remember, when you're copying something, so if I select this, I want to make
[2:43] a copy of it. So control C, control V. If it's not deselected, it will connect the copy directly
[2:51] to the original. But if I select this, that's control C, deselects. I have no node selected.
[3:01] Control V, it's free floating. So I can connect these up like so.
[3:12] And then this one here.
[3:15] Right? So they're all set now to diffuse, so I just have to adjust that. For this shuffle node,
[3:24] let's say I want specular. Then I'll just rename this spec. For this one, let's say I want transmission.
[3:37] Transmission. And the last one, let's go with
[3:48] subsurface scattering. Yeah. So SS.
[3:55] And now if I select these and press one, I can see the individual AOVs. So this is diffuse,
[4:03] specular transmission shuffle. Right? SSS.
[4:10] Now, the next thing you want to do is you want to bring them back together.
[4:13] So you want to merge them. Let's move this aside.
[4:19] So again, merge. Oops. Not there.
[4:24] Let's put this back together.
[4:34] Like so. There we go. Okay, so merge is A over B.
[4:40] Right? So let's first put together the diffuse and the specular passes.
[4:48] Okay? So I will select my merge node, press one, so I can see what the merge node is showing me,
[4:53] which right now is nothing because I have no connections. So I'll put B or the background
[4:59] in the diffuse and A in the specular so it goes on top. And then for the others, you make more merge
[5:07] nodes. So this and let's say transmission on top. Like so here. And then one last merge node.
[5:23] Let's have the subsurface scattering on top. There you go. Okay, and if you want to compare this,
[5:33] you can select the dot, press one, let's select the merge node, press two. And if I go back and
[5:40] forth, you see they're the same. I see the same thing. Right? So in this way, you successfully
[5:47] rebuilt the image, the beauty pass. Now you do this, break it up into these passes
[5:58] so that you have more control. Okay, so for example, I want to adjust only a particular pass. Say,
[6:08] let's say specular. Right? Anywhere in between specular and the merge node, I can add,
[6:19] let's say, something to edit this with, I can add a blur node. Right? So I can blur the specular.
[6:27] You're looking at, there you go. See, it's a bit much. But if you want like a slight bloom
[6:38] on your specular, that can work. Or maybe not a blur, it'll still glow.
[6:48] Okay, it'll still glow instead. It's deactivate blur. There we go.
[6:59] So you have a glow.
[7:06] Very, very faint sort of bloom.
[7:11] I'm doing this size.
[7:17] Okay, so let's see how that looked. Right? So you have this.
[7:26] Then for something else, let's say,
[7:30] say subsurface scattering, I can put a grade node.
[7:36] Right? And I want to maybe change the color of it. So it's more greenish.
[7:48] Okay. And then diffuse overall, so grade node again, let's bring everything down, it's too bright.
[7:58] So let's put the multiply down. There you go.
[8:07] Okay. So this is normally how it's done. You would break it up into passes and then put
[8:15] it back together again. Now what passes you're going to use, that depends on what you need to do.
[8:23] Right? Studios will usually have a set of passes that are always present. So you always have to
[8:31] have so, so, and so, and so. And then usually if there's a specific need, they'll ask for a specific
[8:36] pass. Right? But for basic, basic editing, you would need at least diffuse, specular, transmission,
[8:47] subsurface scattering, Z-depth, which we'll get into another time, and the cryptomats,
[8:56] which is more for selections. Okay, but basically I wanted to show you this. This is how
[9:03] it's done normally. Okay. There is an alternative, which I prefer, which would be like the plus
[9:10] minus method it's called, which I can tackle in a separate video. All right, that's it. Thanks.



---

## Captured Frames

- [1:08] tutorials/frames/nuke-02----how-to-rebuild-a-beauty-pass/frame_000.jpg — shuffle input layer list
- [1:50] tutorials/frames/nuke-02----how-to-rebuild-a-beauty-pass/frame_001.jpg — shuffle diffuse labelled
- [4:05] tutorials/frames/nuke-02----how-to-rebuild-a-beauty-pass/frame_002.jpg — four shuffles spec trans sss
- [5:10] tutorials/frames/nuke-02----how-to-rebuild-a-beauty-pass/frame_003.jpg — merge chain diffuse spec trans
- [5:40] tutorials/frames/nuke-02----how-to-rebuild-a-beauty-pass/frame_004.jpg — compare dot vs merge
- [6:30] tutorials/frames/nuke-02----how-to-rebuild-a-beauty-pass/frame_005.jpg — blur on specular
- [7:20] tutorials/frames/nuke-02----how-to-rebuild-a-beauty-pass/frame_006.jpg — glow on specular
- [7:50] tutorials/frames/nuke-02----how-to-rebuild-a-beauty-pass/frame_007.jpg — grade sss green
- [8:00] tutorials/frames/nuke-02----how-to-rebuild-a-beauty-pass/frame_008.jpg — grade diffuse multiply

---

## Structured Notes

### Core Technique
"Break out and rebuild": a `Shuffle` per AOV pulls each light component (diffuse, specular, transmission, SSS) out of a multi-layer EXR, the passes are recombined with a chain of `Merge` nodes so they equal the beauty again, and per-pass corrections (`Glow`, `Grade`) go between each Shuffle and its merge.

### Summary
Beginner introduction to the beauty rebuild. The viewer learns what `Shuffle` does (picks one layer of the EXR into rgba), how to fan several Shuffles off a row of `Dot`s, how to recombine them and compare against the original, and why: once split, each component can be adjusted on its own (bloom on specular, a colour shift on SSS, darker diffuse). The video ends with the "studio minimum" pass list and points to a second method, plus–minus, covered in the next video (Fiesta VFX "NUKE 03").

### Key Steps
1. Create a `Shuffle` off the `Read`; in **Input Layer** pick an AOV. The list shows only the layers in this EXR: here `rgba, diffuse, direct, indirect, specular, emission, transmission, sss` (viewer channel bar) [frame_000]. Shown: `diffuse` → rgba [frame_001].
2. Label each Shuffle on its Node tab (Label = diffuse / spec / transmission / sss) [frame_002].
3. Fan the Shuffles off a horizontal line of `Dot`s from the Read (Ctrl-click a wire to add a Dot). Copy-paste a Shuffle with nothing selected so it pastes unconnected [frame_002].
4. Recombine with a chain of `Merge2` nodes, B = the running result, A = the next pass. **The frames show operation `over`** (`Merge1 (over)`, `Merge2 (over)`) even though the narration only says "merge is A over B" [frame_003]. It works here only because the shuffled AOVs carry no alpha, so over behaves like plus. The correct operation for adding light passes is `plus` (see the VFX Showdown entry).
5. Compare the rebuild with the original: view the Read's Dot on viewer input 1 and the last Merge on input 2, then flip between them. They look identical [frame_004].
6. Per-pass edit, test 1: a `Blur` on specular before its merge gives a soft bloom (too strong, then disabled) [frame_005].
7. Per-pass edit, test 2: a `Glow` on specular instead (brightness 0.55, size 17 read from the panel) gives a faint bloom on the bright spots only [frame_006].
8. `Grade` on SSS: multiply tinted toward green turns the subsurface spring green, other passes untouched [frame_007].
9. `Grade` on diffuse: multiply 0.57 darkens only the diffuse component [frame_008].
10. Which passes to render: studios keep a fixed standard set and add passes on request. Basic minimum named: diffuse, specular, transmission, SSS, Z-depth, Cryptomatte [no frame: narration only, 8:23–8:56].

### Nodes / Tools / Settings
- `Read` (multi-layer EXR) → `Dot` row → `Shuffle` ×4 (Input Layer = diffuse / specular / transmission / sss, output rgba) [frame_001, frame_002]
- `Merge2` ×3, operation shown as `over` [frame_003]: use `plus` for light AOVs
- Per-pass corrections: `Blur` (tried, then disabled) [frame_005], `Glow` brightness ≈0.55, size 17 [frame_006], `Grade` multiply (SSS green tint [frame_007]; diffuse 0.57 [frame_008])
- EXR layers in this render: rgba, diffuse, direct, indirect, specular, emission, transmission, sss [frame_000]

### Difficulty
Beginner

### Foundry App & Version
Nuke. Version not specified on screen.

### Tags
compositing, aovs, channels, merge, grading, beginner

---

## Related Tutorials
- NUKE 03 -- How to Rebuild a Beauty Pass 02 (`nuke-03----how-to-rebuild-a-beauty-pass-02.md`): the plus–minus alternative from the same author.
- How to do CG Shader/Beauty Rebuild in Nuke (`how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh.md`): explains why `plus` (not over) is the correct operation, plus the multiply and divide variants.
- Shuffle and Channel Management (`shuffle-and-channel-management-nuke-compositing-beginner-intermediate.md`): shares `channels`, Shuffle fundamentals.
