---
title: Script Organization - Part 1
source: YouTube
url: https://www.youtube.com/watch?v=0_PFVOmTZ4o
author: Foundry Learn
ingested: 2026-12-09
app: "Nuke"
version: "Nuke 12.2"
tags: [compositing, beginner]
extraction_status: complete
frames_dir: tutorials/frames/script-organization---part-1/
frame_count: 8
frame_status: complete
uncertainty_frames: []
grounding: key-steps-anchored (8/8 steps, 2026-12-09)
frame_selection: explicit-timestamps (supplied to select_frames.py; NOT evidence that the frames were read -- see `grounding:`)
---

# Script Organization - Part 1

**Source:** [YouTube](https://www.youtube.com/watch?v=0_PFVOmTZ4o)
**Author:** Foundry Learn
**Duration:** 7m8s | 6 section(s)

---

## Raw Data (for Claude Code extraction)

Frames captured — see "Captured Frames" section below.


### Benefits of organization [0:00]
**Transcript (timestamped):**
[0:00] Script Organization
[0:02] Script Organization
[0:04] In the next few sessions, we're going to talk about Script Organization. The importance of this can't be stressed enough.
[0:11] One of the big things with Script Organization is you can improve your compute and render efficiency.
[0:17] You can also improve the workflow and the scalability of your comps.
[0:21] It'll lower the threshold for making changes and reworking.
[0:24] It also has easier portability. So if you're working with multiple artists, you're working with multiple vendors or shops,
[0:30] it makes moving things around a little bit easier and it makes it easier to read the scripts as well as break them into small pieces.


### Real-world script example [0:37]
**Transcript (timestamped):**
[0:37] So let's talk about why this is important.
[0:40] This is a script that I was party to many years ago.
[0:45] And let me just show you the scale of this.
[0:50] This took days and days to render every time there was a change.
[0:54] It was also an extremely long image sequence.
[0:57] I think we were rendering something like a thousand or twelve hundred frames.
[1:01] I think we started somewhere here in the middle and then it spiders out.
[1:07] And as you can see, there are lots of things going on here.
[1:11] This is why organization is really, really important.
[1:14] We had multiple artists working on this, but this was primarily one artist doing all of this work.
[1:19] If it had been organized a little cleaner, we might have been able to divide it up.
[1:23] We also might have been able to optimize some of the rendering and reduce the total amount of time.
[1:30] But I just wanted to show you this script because this is a really good example of how big a composite might become
[1:37] for a long shot or a shot with a lot of different assets.
[1:41] You know, and every asset might need work in and of itself.
[1:47] And then finally our write node here.


### Core principles [1:50]
**Transcript (timestamped):**
[1:50] So let's talk about the major tenets of script organization.
[1:54] The first thing for me is being explicit, working pre-multiplied, working additively, and working over.
[2:02] Second to that is form should follow function.
[2:05] So when you're working in a script, the shape of the script should indicate what's going on in it.
[2:10] So let's talk about each of these individually.


### Working explicitly [2:12]
**Transcript (timestamped):**
[2:13] So when I say work explicit, I mean show the work.
[2:16] Like when you're in math class and the teacher wants to see how you got to your solution.
[2:21] Same thing here.
[2:23] So there are a lot of different ways to do things in Nuke, you know, especially being node based.
[2:27] You can, there's six, seven, eight, ten different ways to do one specific thing sometimes.
[2:32] Working explicitly shows what you're doing and it makes it easier for you when you go back to make a modification
[2:40] or for someone else that's maybe picking up the script from scratch.
[2:44] So in this case, working explicitly means to use the form of Nuke to show what's going on.
[2:51] So a quick example of this is a roto shape.
[2:55] So we're creating just a red square here.
[2:59] There's actually a couple ways to do that.
[3:01] There's more ways to do that actually.
[3:03] But this is a roto tool and a roto tool does lots of different things.
[3:08] So sometimes there's maybe a better way to show that so that you don't have to open this roto node or view this roto node to see,
[3:15] oh, it's a shape, its color is red.
[3:18] So in this case, we use a constant and then a masking operation and a roto node.
[3:24] Again, same roto node.
[3:26] We're just using it in a different way.
[3:28] So from afar, you know, zoomed all the way out here, I can tell that this is doing something very specific where this I'm not
[3:37] going to show you exactly what's going on here.
[3:40] You know, similarly here, so say we need to add a solid alpha channel to our read node.
[3:45] We can do that via the auto alpha box here, but we can also do it with a shuffle node.
[3:52] And again, from afar, I don't I don't see that that's necessarily been done to this read node.
[3:58] And so if I was to change this read node or we were to re render and maybe somebody didn't tick the alpha box on the render,
[4:05] I can actually see that that's done here without having to worry about an modification inside the property panel.


### Node graph annotation [4:11]
**Transcript (timestamped):**
[4:11] Another thing, there are some tools where you really can't show the work via the node graph,
[4:17] but new gives you other avenues to show that, you know, the first up is a sticky node, as well as a backdrop node.
[4:26] So as you can see, I use backdrop nodes all the time, both for this tutorial and in my work daily.
[4:33] You know, backdrop node lets you group things together really cleanly.
[4:37] You can drag and drag and open it up or make it smaller.
[4:41] I use it for notation and I use it to sort of clump nodes together into manageable groups.
[4:46] Sticky node kind of does the same thing.
[4:48] It just doesn't affect nodes if their nodes on top of it.
[4:50] The next thing you can do is nuke has some built in organizational tools.
[4:54] So every tool has a name option.
[4:58] Now these have to be unique based on the way nuke is built.
[5:02] But you can name them very specific things.
[5:04] So in this case, you know, if we're color correcting a face, we can name this face CC, you know, same with our transform tool.
[5:12] We can name it face match move, or we can name it face stabilize.
[5:15] That gives us, you know, a very clear indication of what that is once we zoom in on it.
[5:20] Another thing you can do is you can actually use labels.
[5:23] So every tool has a label for the most part.
[5:27] So you have your main tab here in your property panel.
[5:30] If you go over to the node tab, you'll see that you actually have a label visible here.
[5:36] And you can modify this, you can add extra lines.
[5:40] These are really handy if you have a lot of different tools that are very similar and you want to differentiate them both for yourself or for other artists.
[5:49] You can use stickies the same way too.
[5:52] You know, I very often use stickies just stuck out next to a node or set of nodes,
[5:58] either indicating that there's something different here or there's a change or that this is the node that I'm looking for later when I know I'm going to need to find it again.
[6:06] So those are a couple ways you can help organize your script that way.


### Using dots and labels [6:11]
**Transcript (timestamped):**
[6:11] Another really useful thing is to actually use the dots.
[6:15] So a dot can be created by hitting the period key and you can inject dots into your pipes.
[6:24] These are really, really handy for both organizing, you know, building nice clean flows where you don't have pipes crisscrossing each other.
[6:32] They have a label as well.
[6:34] So you can go in here and change the label and make that whatever you want it to be so that can notate what the fork of that script is, you know, or what chunk of nodes you're working on right there via labeling with that dot.
[6:49] So you can label that chunk of nodes using the dot as your label instead of using one of the other options.
[6:56] So that's what explicit means.
[6:58] It's basically just being as clean as you can and showing your work wherever you can.



---

## Captured Frames

- [0:50] tutorials/frames/script-organization---part-1/frame_000.jpg — huge script
- [1:55] tutorials/frames/script-organization---part-1/frame_001.jpg — tenets slide
- [3:20] tutorials/frames/script-organization---part-1/frame_002.jpg — roto vs constant mask
- [3:52] tutorials/frames/script-organization---part-1/frame_003.jpg — shuffle alpha vs autoalpha
- [4:30] tutorials/frames/script-organization---part-1/frame_004.jpg — backdrops sticky
- [5:10] tutorials/frames/script-organization---part-1/frame_005.jpg — named nodes
- [5:35] tutorials/frames/script-organization---part-1/frame_006.jpg — node tab label
- [6:35] tutorials/frames/script-organization---part-1/frame_007.jpg — dot labels

---

## Structured Notes

### Core Technique
Foundry's script-organisation tenets: work **explicitly** (show the work in the node graph), premultiplied, additively and with over, and let **form follow function**; annotate with backdrops, stickies, node names, labels and labelled Dots.

### Summary
This video demonstrates a technique. A Foundry Learn lesson opens on a huge production script that took days to render and could not be split between artists, then lists the tenets. "Explicit" means choosing the node layout that shows what happens from far away: a Constant + Roto as a mask instead of a coloured Roto, a Shuffle adding a solid alpha instead of the Read's auto-alpha box. Then the annotation tools: backdrops (also usable as bookmarks), sticky notes (Alt+N), unique node names, the Node tab label, and Dots with labels to build clean flows.

### Key Steps
1. A production script that "spiders out" (a backdrop says "This is why this is important"): days to render per change, one artist, impossible to divide [frame_000].
2. The major tenets: Explicit, Premultiplied, Additive, Over; Form follows function [frame_001].
3. Explicit: "creating a red shape" two ways (a Roto with colour inside, vs a `Constant` masked by a Roto); "adding a solid alpha channel" two ways; "these are the same" [frame_002].
4. The same idea for alpha: a `Shuffle` adding a solid alpha is visible in the graph, the Read's auto-alpha box is not [frame_003; transcript 3:40].
5. `Backdrop` properties: `label` ("backdrops work well too for notes - backdrops are bookmarks too"), font size 25, `appearance`, **bookmark** checkbox, `Z Order` [frame_004].
6. Sticky note ("This is a StickNote Node, we're great to use, alt+N creates a sticky"); node names such as `Face_CC` and `Face_MatchMove` (name tooltip: must start with a letter or underscore, letters/digits/underscores only) [frame_005].
7. The Node tab `label` field ("I've got a label"); the same tab holds `hide input`, `cached`, `disable`, `dope sheet`, `bookmark`, `postage stamp`, `static frame`, `use lifetime` [frame_006].
8. Dots (period key) with labels ("dots can have labels too", "another fork", "I really like this method for notating"); the Dot panel has `label`, `font` (size 20) and `hide input` [frame_007].

### Nodes / Tools / Settings
- `Backdrop`: label, font size, appearance, **bookmark**, Z Order [frame_004]
- `StickyNote`: Alt+N [frame_005]
- Node name rules (unique; letters, digits, underscore) [frame_005]
- Node tab: label, hide input, cached, disable, dope sheet, bookmark, postage stamp, static frame, use lifetime [frame_006]
- `Dot` (period key): label, font, hide input [frame_007]

### Difficulty
Beginner

### Foundry App & Version
Nuke 12.2 (taskbar shows "Nuke 12.2v1").

### Tags
compositing, beginner

---

## Related Tutorials
- 10 Ways to Organize Your Nuke Script (`10-ways-to-organize-your-nuke-script.md`): the same tools as a checklist, plus grid snapping, L to line up and / to search.
- Master Node Organization in Nuke Like a Pro (`master-node-organization-in-nuke-like-a-pro.md`): backdrops and Dots for beginners.
