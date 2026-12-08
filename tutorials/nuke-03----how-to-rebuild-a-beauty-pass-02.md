---
title: NUKE 03 --  How to Rebuild a Beauty Pass 02
source: YouTube
url: https://www.youtube.com/watch?v=uY0lGB55f-8
author: Fiesta VFX
ingested: 2026-12-08
app: "Nuke"
version: "not specified"
tags: [compositing, aovs, merge, channels, grading, beginner]
extraction_status: complete
frames_dir: tutorials/frames/nuke-03----how-to-rebuild-a-beauty-pass-02/
frame_count: 9
frame_status: complete
uncertainty_frames: []
grounding: key-steps-anchored (10/10 steps, 2026-12-08)
frame_selection: explicit-timestamps (supplied to select_frames.py; NOT evidence that the frames were read -- see `grounding:`)
---

# NUKE 03 --  How to Rebuild a Beauty Pass 02

**Source:** [YouTube](https://www.youtube.com/watch?v=uY0lGB55f-8)
**Author:** Fiesta VFX
**Duration:** 7m14s | 1 section(s)

---

## Raw Data (for Claude Code extraction)

Frames captured — see "Captured Frames" section below.


### Full Content [0:00]
**Transcript (timestamped):**
[0:00] This video, I wanted to show you what I mentioned earlier. The alternative way of putting together the beauty pass, it's called the plus-minus method.
[0:10] And what that entails basically is using merge nodes, math with merge nodes. So it's minusing and plusing the AOVs.
[0:25] Okay, so let's get a shuffle. Remember, the shuffle is sort of like your channel switcher, right?
[0:37] I'm going to connect this and there you go. Like so. And let's say we want to work on a specific AOV.
[0:51] Let's say specular, right? So I'm going to grab my specular. You can see that's my specular. That's my fully image.
[1:01] And I'm going to make a merge node, sorry. And I'm going to switch this to minus.
[1:10] So essentially what I'm saying is I want to subtract this from this. Okay, so I want to subtract the specular from the main image.
[1:26] Right? So A goes into here and B goes into this one. And now if I look at my merge node, what you get is this.
[1:43] So it is this main image, right? The beauty pass without the specular. Okay.
[1:52] And then down below, you get another merge node. And then you just add it back in.
[2:01] Right? This one now becomes a plus. There you go.
[2:06] If I look at this, it's exactly the same as the original image. Okay, it's got my specular back.
[2:14] But I can now plug nodes in between this shuffle and the plus.
[2:23] So like before, if you want to do a glow, you can do that.
[2:39] There you go. Too much.
[2:50] There you go. So only the really bright spots glow. Okay. So you can do that this way.
[2:58] The advantage of doing it this way is you're not breaking out stuff that you might not really need and then just bring them back together pointlessly.
[3:08] Right? So if I know, like I only really want to adjust the specular, I don't have to break everything out.
[3:14] I don't need to break out of the fuse, the subsurface scattering, transmission, you know, indirect pass, shadow passes, or all that.
[3:23] Okay, I'm just dealing with one thing at a time.
[3:28] And then let's say if you're done with this, let's get a backdrop.
[3:39] And let's label this guy. So this will be spec.
[3:47] Right? I can even change the font size.
[3:53] The spec. There you go.
[3:59] And then if I want to edit something else, let's say I want to edit, you know, again, the subsurface scattering.
[4:08] You would just do this again. So shuffle.
[4:18] But you're continuing from here. Right.
[4:25] So you grab this shuffle.
[4:31] And then let's shuffle out.
[4:35] The subsurface scattering.
[4:39] See, that's what I'm shuffling out.
[4:41] And then a merge node.
[4:44] Same thing.
[4:49] Center minus.
[4:54] See, so now what they have is missing subsurface scattering.
[5:02] And then you do a plus.
[5:15] Right, so whichever one case of the things you have to remember here is if it's addition doesn't matter which is a which is B right so
[5:28] 10 plus 10, 10 plus five is the same as five plus 10 right.
[5:33] But you'll have to pay attention even you're doing the minus. So minus is always a minus B. Right. So 10 minus five is different from five minus 10 right.
[5:47] So you just have to make sure.
[5:49] Okay, and the same idea applies.
[5:53] Okay, once you get this set up, I can add something else here.
[5:59] So let's try grading that.
[6:03] Maybe you want the subsurface dimmer or brighter.
[6:09] Right, so you can edit it that way.
[6:13] Then the other backdrop.
[6:15] Again, this is really, really useful.
[6:19] People will thank you for using it.
[6:25] And this will be as it says, right, and let's say.
[6:33] Okay, so this is a plus minus method and sure there's another name for it. I just call it the plus minus. It should actually be minus plus but there you have it.
[6:44] Okay.
[6:46] And it eventually once you get used to it, it's less confusing. Right. It's a bit more organized when you see it.
[6:54] Okay, so this only does that is only does that. And it you do it in sequence.
[7:00] Okay.
[7:02] So you could use both ways, the one where you break everything out, or you could use this.
[7:08] My preference is this.
[7:10] Right. And that's it. Thank you.



---

## Captured Frames

- [0:45] tutorials/frames/nuke-03----how-to-rebuild-a-beauty-pass-02/frame_000.jpg — shuffle from beauty
- [1:45] tutorials/frames/nuke-03----how-to-rebuild-a-beauty-pass-02/frame_001.jpg — minus merge beauty without spec
- [2:08] tutorials/frames/nuke-03----how-to-rebuild-a-beauty-pass-02/frame_002.jpg — plus merge back
- [2:52] tutorials/frames/nuke-03----how-to-rebuild-a-beauty-pass-02/frame_003.jpg — glow between shuffle and plus
- [3:55] tutorials/frames/nuke-03----how-to-rebuild-a-beauty-pass-02/frame_004.jpg — backdrop spec
- [5:05] tutorials/frames/nuke-03----how-to-rebuild-a-beauty-pass-02/frame_005.jpg — sss minus result
- [5:20] tutorials/frames/nuke-03----how-to-rebuild-a-beauty-pass-02/frame_006.jpg — sss plus chain
- [6:10] tutorials/frames/nuke-03----how-to-rebuild-a-beauty-pass-02/frame_007.jpg — grade on sss
- [6:40] tutorials/frames/nuke-03----how-to-rebuild-a-beauty-pass-02/frame_008.jpg — two backdrops in sequence

---

## Structured Notes

### Core Technique
"Plus–minus" (subtract and add back): take the beauty, `Merge` **minus** one AOV out of it, correct that AOV, then `Merge` **plus** it back in. Only the passes being changed are broken out; the rest stays inside the untouched beauty.

### Summary
The author's preferred alternative to breaking out every pass. For each AOV to edit, a `Shuffle` pulls it from the stream, a `Merge (minus)` removes it from the beauty (A = beauty, B = pass; Nuke's minus is A − B), and a `Merge (plus)` adds the corrected pass back. With no correction the result equals the original exactly. Each edit sits in its own labelled `Backdrop` and the edits are chained one after another down the main stream (spec first, then SSS). The video stresses operand order: plus is commutative, minus is always A − B, so the beauty goes into A and the pass into B (output = beauty without the pass).

### Key Steps
1. From the Read, branch a `Shuffle` (Input Layer `specular` → rgba). The EXR has `rgba, diffuse, direct, indirect, specular, emission, transmission, sss` [frame_000, frame_001].
2. Add a `Merge2` with operation `minus`: A = the beauty stream (straight down from the Dot), B = the specular Shuffle; minus is A − B. The viewer shows the beauty without specular (sphere and spring lose their highlights) [frame_001].
3. Below it, a second `Merge2` with operation `plus`: B = the minus result, A = the specular pass. The image matches the original again [frame_002].
4. Insert corrections between the Shuffle and the plus. Here a `Glow` (tolerance ≈0.155, brightness 1, size 15 from the panel) so only the brightest highlights glow [frame_003].
5. Wrap the group in a `Backdrop` labelled `SPEC` (font size raised) [frame_004].
6. Continue **from the output of the SPEC group**: Shuffle `sss`, Merge `minus` (beauty now without SSS) [frame_005].
7. Merge `plus` the SSS back [frame_006].
8. `Grade` on the SSS between Shuffle and plus: multiply 0.6, later 2.38 to brighten it [frame_007, frame_008].
9. Second `Backdrop` labelled `SSS`; the two groups stack in sequence on the trunk [frame_008].
10. Rule given: plus is order-free, but minus is always A − B, so the beauty goes into A and the pass into B (wiring shown in frame_001). Swapping the inputs gives the wrong result [no frame: narration 5:15–5:47].

### Nodes / Tools / Settings
- `Shuffle` (Input Layer specular / sss) [frame_001, frame_005]
- `Merge2` operation `minus` (A = beauty, B = pass; A − B) [frame_001]; `Merge2` operation `plus` [frame_002, frame_006]
- `Glow`: tolerance ≈0.155, brightness 1, size 15 [frame_003]
- `Grade` multiply 0.6 → 2.38 on SSS [frame_007, frame_008]
- `Backdrop` per edited pass (labels SPEC, SSS) [frame_004, frame_008]

### Difficulty
Beginner

### Foundry App & Version
Nuke. Version not specified on screen.

### Tags
compositing, aovs, merge, channels, grading, beginner

---

## Related Tutorials
- NUKE 02 -- How to Rebuild a Beauty Pass (`nuke-02----how-to-rebuild-a-beauty-pass.md`): the break-out-everything method this video offers an alternative to.
- How to do CG Shader/Beauty Rebuild in Nuke (`how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh.md`): uses the same subtract-and-add idea (`from`) to find the leftover the passes don't cover.
