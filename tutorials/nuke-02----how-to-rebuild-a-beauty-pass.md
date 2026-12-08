---
title: Nuke 02 -- How to Rebuild a Beauty Pass
source: YouTube
url: https://www.youtube.com/watch?v=6vxc61zriAQ
author: Fiesta VFX
ingested: 2026-12-08
app: "[PENDING]"
version: "[PENDING]"
tags: []
extraction_status: pending
frames_dir: tutorials/frames/nuke-02----how-to-rebuild-a-beauty-pass/
frame_count: 0
frame_status: pending-selection
uncertainty_frames: []
---

# Nuke 02 -- How to Rebuild a Beauty Pass

**Source:** [YouTube](https://www.youtube.com/watch?v=6vxc61zriAQ)
**Author:** Fiesta VFX
**Duration:** 9m20s | 1 section(s)

---

## Raw Data (for Claude Code extraction)

Frames are not captured yet. Read the timestamped transcript below, pick moments
that actually show a technique/result worth a still (not blind percentages —
even within a named chapter, verify the real moment against its timestamps), then run:
  python select_frames.py nuke-02----how-to-rebuild-a-beauty-pass <ts1> <ts2> ...
(seconds or mm:ss). This appends a "Captured Frames" section and updates the
frontmatter before you write the Structured Notes below.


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

## Structured Notes

### Core Technique
[PENDING EXTRACTION]

### Summary
[PENDING EXTRACTION]

### Key Steps
[PENDING EXTRACTION]

### Nodes / Tools / Settings
[PENDING EXTRACTION]

### Difficulty
[PENDING EXTRACTION]

### Foundry App & Version
[PENDING EXTRACTION]

### Tags
[PENDING EXTRACTION]

---

## Related Tutorials
[PENDING EXTRACTION]
