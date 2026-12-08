---
title: Elevate Your Renders in Post | Nuke Compositing Full Workshop
source: YouTube
url: https://www.youtube.com/watch?v=ETV1VTV0vNg
author: LevelUp+ VFX
ingested: 2026-12-08
app: "Nuke"
version: "not specified"
tags: [compositing, aovs, merge, grading, deep-compositing, volumetrics, defocus, intermediate]
extraction_status: complete
frames_dir: tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/
frame_count: 23
frame_status: complete
uncertainty_frames: []
grounding: key-steps-anchored (23/23 steps, 2026-12-08)
frame_selection: explicit-timestamps (supplied to select_frames.py; NOT evidence that the frames were read -- see `grounding:`)
---

# Elevate Your Renders in Post | Nuke Compositing Full Workshop

**Source:** [YouTube](https://www.youtube.com/watch?v=ETV1VTV0vNg)
**Author:** LevelUp+ VFX
**Duration:** 51m9s | 9 section(s)

---

## Raw Data (for Claude Code extraction)

## Ingest Safeguard Report

_Auto-generated at ingest/frame-capture time — explains why `extraction_status` may be `needs-review`. Safe to delete once reviewed._

- WARNING: Caption cross-check FAILED -- which is NOT the same as the video having no captions: ERROR: Unable to download video subtitles for 'en': HTTP Error 429: Too Many Requests. The second witness was never read, so this transcript is UNVERIFIED rather than verified-clean. Re-running ingest.py on this URL may well succeed; the failure is usually transient.

---

Frames captured — see "Captured Frames" section below.


### Intro [0:00]
**Transcript (timestamped):**
[0:00] This is a render that I made in about half an hour the other day, and this is the final
[0:05] composite of that render.
[0:07] I'm Alex from Level Up Plus VFX, and in this deep dive we're going to be going over one
[0:11] of the most important parts of 3D environments that so many people overlook, and that is
[0:17] compositing.
[0:18] In order to do this, we're going to be using a program called Nuke, which is the industry
[0:23] standard compositing software.
[0:25] I'll be using NukeX, which is a paid version of Nuke, however almost everything we do
[0:29] today will be replicable in Nuke Non-Commercial and Nuke Indy.
[0:33] While some of the methods we may use today are a little advanced, this is going to be
[0:37] a great video for you to start your Nuke journey when it comes to compositing 3D scenes and
[0:43] a great intro to just using Nuke in general.
[0:46] Now we won't be going over the absolute basics today, I have a video coming out for that
[0:51] soon, but this will still be a very beginner friendly Nuke video, and if you want to recreate
[0:56] a lot of the big effects that we do for this, it should be fairly straightforward.
[1:00] This is the Level Up Plus Deep Dive, compositing, elevating your renders in post.


### Comp Overview [1:05]
**Transcript (timestamped):**
[1:05] Alrighty everyone, so now we have Nuke opened up, and I'm going to show you this, which
[1:10] is our original scene.
[1:12] I'm going to show you another version here that I made without the character.
[1:16] This was the first render of this I made.
[1:18] It was also a couple of versions old because there's nothing over here, but I just wanted
[1:24] to show off the different moods you can create with something like this.
[1:27] Of course we have our first final here, which is this nice dark and moody scene with the
[1:32] split lighting, and then I also made one that's like a sunny day that has more of an outdoor
[1:39] lighting feel to it where there's overhangs in front of our character silhouetting them.
[1:45] So we're just going to focus on the dark and moody one, which is the one we made here,
[1:50] because I think this has a lot of the knowledge that we want to use for a scene like this,
[1:55] and this goes over all the basics from anamorphic lens flares, volumetric fog, changing a scene's
[2:02] mood, and kind of time of day.
[2:05] As we can see, all this stuff is really bright back here.
[2:07] We're going to want to bring it down, and we're going to do that in a couple different steps.
[2:12] So this is the shader rebuild.
[2:14] You've probably heard of multi-pass rendering before, where you render out your different
[2:19] light passes, and then you combine them back to rebuild the shader.
[2:24] Well the reason we do this is so we can affect different things to change the way the lighting
[2:28] works.
[2:29] So for here, for example, I'm just bringing down the lights on this window because I thought
[2:33] they were just way too bright, and I'm doing the same thing over here.
[2:37] These highlights were just a little too distracting, so I went ahead and brought those down as
[2:41] well.
[2:42] And then I also used the depth pass here to bring down the background here so it wasn't
[2:47] as bright.
[2:48] Then we plus everything over, we're left with this, and then we add our glows, which make
[2:52] the lights have this nice little warm, soft, not too bright glow.
[2:57] But that is, of course, before we start adding things like anamorphic lens flares.
[3:02] So let's go down the list more, and let's talk about the main grade.
[3:07] This is where we kind of establish the main look of our scene, as you can see.
[3:11] It's a very stark difference, but this is also just like a normal color, correct, you
[3:15] know?
[3:16] This is something you could do in Photoshop or anything else.
[3:19] We just did all of our corrections.
[3:20] So that's decreasing the saturation a bit, increasing the contrast, just gamma and gain
[3:26] offsets, and then shadow control midtones to give it that different look.
[3:34] But this is where the fun stuff is.
[3:35] This is where we start adding our depth fog.
[3:37] So this is the first pass.
[3:39] This is more of the deep depth because I want the background to kind of really be hidden,
[3:43] so we're not really focusing on it.
[3:45] We're focusing on our character here.
[3:47] Then we did another level of fog, which is the big one here, and that is this.
[3:52] This is all the volumetric fog that we want to have in the foreground.
[3:56] This is using some really cool deep nodes that you can find in the Nuke Survival Toolkit.
[4:00] We'll talk about the Nuke Survival Toolkit in a later video.
[4:04] However, you should download this.
[4:06] It's free.
[4:07] It has tons of amazing features that let you really use Nuke to its full potential without
[4:13] having to build everything from scratch.
[4:15] Then finally, we did the fun stuff.
[4:17] We did our sharpen just to make it seem a little bit more sharper than it is.
[4:21] We actually pulled in focus with our Z to focus node here, so the background is just
[4:26] slightly out of focus.
[4:27] Very filmic.
[4:28] We went ahead and added over our lens flares.
[4:32] Then we finally added a little bit of chromatic aberration.
[4:35] You can just barely feel it in this scene, and that's what we want.
[4:39] We never want to go overboard with the chromatic aberration.
[4:42] Then we added our vignette and our lens effects here.
[4:47] We added some grain.
[4:48] Nice filmic grain we get in there.
[4:51] Then finally, we do our final look, which just converts the color space to the way we
[4:55] wanted it to.
[4:56] I tend to lean.
[4:57] When I'm doing a comp, I tend to often accidentally make my scenes too dark or I'm not really
[5:04] focusing stuff.
[5:05] I think when I was originally working on this one, I was working in the Rec. 709 color space,
[5:11] where I accidentally set my slider up here to be brighter.
[5:14] I was working on this brighter image a lot of the time, but I was just able to correct
[5:19] that in the end anyway.
[5:21] Let's go ahead and get to it.
[5:23] As a reminder, the shader rebuild process is meant to really help us direct our lighting
[5:27] a little bit further.
[5:28] If we look at our original and we look at the end of the shader rebuild, we can say we're
[5:32] really bringing that background down.
[5:34] We're hiding it.
[5:35] We're adding glows to our lights, but we're also bringing them down when they need to,
[5:39] they're not distracting.
[5:41] We're really allowing it to later allow us to pull focus all towards this character here.
[5:47] When we go to our sunny day scene, we can see we did a lot of the opposite of that.
[5:53] We brought our lights down across the board, but we left the background alone.
[5:59] When we do our main grade here, we really get to draw focus up here towards the top
[6:04] of the screen and finally end up with something like this.
[6:08] Meanwhile, we're doing the opposite where we're drawing our focus towards the bottom
[6:12] of the screen.
[6:14] So I guess that's where we should start.
[6:15] Let's go ahead and do a shader rebuild on this scene here.
[6:19] I'm also going to be providing this future slums tutorial image for you guys to download.
[6:24] It's going to be a fully packed EXR sequence.
[6:27] So if we go ahead and do a contact sheet, we need a layer contact sheet.
[6:35] We can actually see all the layers that are included in this render and there are quite
[6:40] a bit of them.
[6:42] So if we look at these, we have our normal RGBA, we have a depth pass, and then we have
[6:47] all the light rebuilding passes.
[6:49] We have a normal pass.
[6:51] We have a position pass, a UV pass.
[6:54] We have everything you could want.


### Setting up Multi-Pass Compositing [6:56]
**Transcript (timestamped):**
[6:56] Let's go ahead and jump straight into this and we're going to build this shader rebuild
[7:00] network for ourselves.
[7:02] So now we're back at this new node here with our read.
[7:05] We have our contact sheet.
[7:06] We can just put this up here for now.
[7:08] But we're going to go ahead and drop down a bunch of dots here.
[7:12] I don't know exactly how many we need, but we're going to link them all together.
[7:16] We'll straighten them out so it's nice and tidy.
[7:21] And in the future, I'm going to be releasing a Nuke Gizmo slash plugin thing.
[7:27] It's this scouting toolkit thing here where I have the Blender rebuild template already
[7:33] there, but that is for a future thing once I finish flushing it out because I want to
[7:39] add a couple more tools to it.
[7:41] So we have everything here.
[7:42] That is great.
[7:44] Let's go ahead and start rebuilding our shaders.
[7:47] The very first thing we're going to need to do is add a bunch of shuffle nodes now.
[7:51] So we're going to copy and paste them all around.
[7:54] And if you don't know, the way that light rebuilds work is you usually take your direct,
[8:01] your indirect, and then you multiply it by the color.
[8:05] So for example, let's go ahead and rebuild our first pass, which is going to be our diffuse
[8:11] pass.
[8:12] So let's go ahead and go into our shuffle node and we'll scroll down and we'll see diffuse
[8:16] color.
[8:17] We'll do the same thing with shuffle 17, diffuse direct.
[8:22] And then our last one will be diffuse indirect.
[8:26] So we have those three here.
[8:28] And the way this works is it's a plus and then a multiply.
[8:31] So we do a plus B. So that's our direct plus our indirect.
[8:36] And then we multiply it by our color.
[8:38] So let's go ahead, we'll set this over to multiply.
[8:44] We'll set this one to plus.
[8:47] And if we look through that, we'll let it build.
[8:50] Now let's go ahead and do the same thing with our glossy pass.
[8:54] This is also known as your roughness pass.
[8:58] And it is basically the light reflections for everything.
[9:02] So we're doing the same thing in our shuffle nodes.
[9:04] We're doing color, direct, indirect.
[9:09] And we'll go ahead and we can just copy over this little setup here.
[9:13] Plug this in like this.
[9:15] And you'll see you'll get all of the roughness.
[9:18] So you can kind of think of your diffuse pass as just your materials.
[9:22] It's your materials with your roughness set to max.
[9:24] It's just the light rays hitting a material and then bouncing towards the camera.
[9:29] Here, this is kind of the opposite.
[9:31] This is not your materials.
[9:33] This is your roughness purely ignoring the color of the materials.
[9:36] So that's hitting your material, bouncing off towards the camera based on the roughness,
[9:42] which is definitely an interesting look.
[9:44] Now what we're going to do to make this work is we're going to plus these together.
[9:49] So we're going to add these on top of each other.
[9:51] So it's going to be A plus B.
[9:54] And now we have an object that has reflections.
[9:59] Pretty cool, huh?
[10:00] And actually we'll want to set our pipes just for convenience.
[10:03] Our B pipe should always be pointing upwards.
[10:07] So we get that.
[10:08] So now we've just basically added all of the reflections on top of everything.
[10:13] So now we need to do that again for our other pass.
[10:17] So the next pass on the list here, I think, is our transmission pass.
[10:22] So this is glass.
[10:23] So you're basically adding the pass for how it calculates all the transmissive objects.
[10:29] So I don't think there are many in the scene, but let's go ahead and add them.
[10:32] So there's going to be transmission color, transmission direct, and transmission indirect.
[10:39] And then we do the same thing here.
[10:40] We're going to plus that over.
[10:43] So we'll add the plus here.
[10:44] We'll drag this all the way out.
[10:49] And now we have our transmission.
[10:52] So you can see that's kind of the big thing it's adding is stuff like here.
[10:55] It's adding this door, I think, on the windows here.
[10:59] Yeah, that's a little weird.
[11:00] I don't know what that is about.
[11:01] But you're getting your glass.
[11:05] So it's treating the things that have actual glass transmissive materials in them.
[11:09] It's actually taking those into account now.
[11:11] Now, finally, these last two passes are kind of dependent on whether or not you have any
[11:16] emissive materials in your scene.
[11:18] Now, it should be noted if we look through these, we can see that our materials have
[11:24] a lot of light bouncing off of them.
[11:26] So everything we're seeing here is actually the light bouncing off from the source and
[11:31] then hit going towards the camera.
[11:32] Now we need to actually add the sources of the lights.
[11:36] So let's go ahead and do that.
[11:38] Let's go ahead and add the emission pass.
[11:40] Now, the emission pass is interesting because you don't have to do any math here.
[11:45] You're just going to add this on top of everything.
[11:47] So we're going to do that now.
[11:48] So we're just going to go ahead and just copy this merge node.
[11:52] Then we're going to add our emission pass on.
[11:55] Now, finally, if you use an HDRI or any kind of far object in the world settings of your
[12:02] shaders, you're going to need to add one more shuffle node.
[12:06] And this shuffle node is going to be your environment node.
[12:11] It's going to be your environment.
[12:13] So as you can see here, if I look at this, we don't really have any environment lights.
[12:17] Everything's occluded.
[12:18] So honestly, we could just completely ignore this pass.
[12:22] So apparently the environment is visible right here.
[12:25] It's completely black in this version because there's no alpha.
[12:29] But if we were to take this and just plus this A over B, you would see that that's where
[12:37] our actual background is.
[12:39] That's the lighting for the scene.
[12:41] We don't need it in this case, but I'm just letting you guys know that it is there.
[12:46] OK, now that we have finished our shader rebuild, we're kind of going to come to this later.
[12:52] Something I want to do very first is I want to add some glows to my lights here.
[12:57] You can see in my original.
[12:58] I had glows to them.
[12:59] So let's go ahead and add a glow.
[13:01] Now there's a lot of different glow filter options, especially once you have the Nuke
[13:05] survival toolkit.
[13:06] I like this spin tools one here because it's glow exponential.
[13:10] And as you can instantly see, we get nice glows on everything.
[13:13] There's probably not a lot of adjustment that we're going to need to do for now.
[13:18] But we're just adding glows to our lights.
[13:21] Let's go ahead and just start working on a main grade now.
[13:25] So we can isolate this section and we can just go ahead and select everything.
[13:29] Press tab and type in backdrop.
[13:32] We type in backdrop.
[13:33] We get this nice looking backdrop here.
[13:35] If we double click it, we can call this shader rebuild
[13:39] because that's what it is.
[13:40] It's a shader rebuild.


### Main Grade [13:42]
**Transcript (timestamped):**
[13:42] So we've gone ahead and done that.
[13:43] And let's go ahead and create a new backdrop and we'll call this.
[13:47] Main grade.
[13:50] Main grade.
[13:52] And we're going to do that with a color correct node.
[13:54] So let's go ahead and do it.
[13:56] You've probably seen how to color correct a lot before.
[14:00] This is just how we're going to do it today.
[14:02] I think for one, we want to crank this contrast up.
[14:04] Let's do something like 1.2, but that makes everything dark.
[14:08] So let's also gain it up.
[14:10] So that kind of brings back the light, but you know, we have more contrast.
[14:13] We have more brightness and we kind of have just made it all a little bit harder.
[14:18] The image is harder now.
[14:20] It's a little bit more crunchy.
[14:22] You can really make out materials compared to before.
[14:26] It doesn't feel as flat.
[14:27] So I like that we use a gain of two contrast to 1.2.
[14:32] Let's go ahead and establish the grade.
[14:33] We'll use the gain in the shadows.
[14:36] The shadows are going to make up most of this, as you can see.
[14:39] Let's go ahead and push it into the blues.
[14:42] I think in general, we want to kind of a blue tone to everything here.
[14:46] So maybe I'll go with something that looks about like this.
[14:49] We'll also use that to correct the mid tones.
[14:51] I feel like this in general is just really warm still.
[14:55] So let's go ahead and we'll push this one also towards the blues, but not nearly as much.
[14:59] As you can see, look how much of a difference that made.
[15:02] It just takes down that mid tone from being so warm.
[15:05] Kind of makes it sit in a little better.
[15:07] So once we've established our main grade here, let's go ahead and fix a giant problem.
[15:13] Right now, we're feeling that the image brightness is pretty balanced,
[15:16] but that is actually a mistake.
[15:18] It's because this is so bright.
[15:21] But if you remember in our final output, that's like super dark
[15:25] because we're going to be darkening it up later.
[15:27] And we want to make sure that our foreground is still visible.
[15:29] I think it's bright enough now, but let's go ahead and finally dive
[15:33] into some of the special layers that we have to bring this background down.
[15:38] I'm going to go ahead and drop down a shuffle mode, and we'll use one of our special channels.
[15:43] So let's go ahead and shuffle in the depth pass.
[15:48] So we'll throw that into R, G and B and drop down a grade.
[15:52] Whoops, not two of them, just one.
[15:54] For a black point, that's going to be zero.
[15:57] And our white point is going to be really far away.
[16:00] We'll do something like that.
[16:01] And then now we can crank up the black point to really isolate that background area.
[16:06] Now that that's there, if we type in a, we can see there's nothing in the A channel
[16:10] because we didn't add it to our alpha.
[16:12] We need that for the next one.
[16:14] We also need to be grading our alpha as well.
[16:16] So we'll do RGBA.
[16:18] Now we'll drop down a grade node.
[16:20] It won't be plugged into that.
[16:21] It'll be plugged into this.
[16:23] We'll use this new grade as a mask.
[16:25] So if we look through this and we start dropping the gain, we can see that we can control
[16:30] the brightness of that background there.
[16:32] So let's go ahead and bring it down to something like that.
[16:35] You might need to pull the white point up a little bit further.
[16:39] So it's something like this.
[16:41] I think in general as well, we'll want to bring down the gamma and then we'll bring
[16:47] down the gain more.
[16:48] So this is basically reducing the contrast.
[16:50] When you increase the gamma and reduce the gain, you're decreasing the contrast.
[16:55] When you do the opposite, you're increasing the contrast.
[16:59] So we've gone ahead and we've done that.
[17:01] So I think something like this will probably be good.
[17:04] Maybe a little too strong.
[17:06] We can maybe play with our grade here.
[17:08] So the fall off is a little bit more natural.
[17:12] So maybe something like this.
[17:15] And now suddenly that background is not nearly as bright.
[17:19] So we have that.
[17:20] Now, there's other ways you can do this.
[17:22] I think I did a more complicated method for mine.
[17:24] I used it in the multi-pass so we could keep some reflections because I could see we're
[17:29] just bringing the reflections down with the rest of the image.
[17:33] So if we went ahead and, for example, we did this before our glossy pass.
[17:37] So right here.
[17:40] You can see what we've done, what the difference is.
[17:43] So we'll turn this color correct off.
[17:45] But you can see we get to keep the brightness of our glossy pass.
[17:49] So I actually think that is the better way to do it.
[17:52] You'll notice that it kind of is shifting the colors.
[17:54] It's making them all kind of muddy brown.
[17:56] But actually, I'm fine with that.
[17:57] That kind of matches the buildings up here.
[17:59] So that actually looks more coherent than it did previously.
[18:03] So I like that.
[18:05] So it's a big difference.
[18:06] Let's go ahead and copy this color correct back over.
[18:09] We'll throw a dot here just for our sake.
[18:12] We'll throw our color correct back in.
[18:14] So now we have this.
[18:17] So that's before that's after you've really brought down the lights there.
[18:21] And now we can see that the things that are completely shiny, though,
[18:25] like this metal air conditioning unit are losing or not losing any brightness.
[18:30] They're actually just kind of popping out a little bit more.
[18:33] I think that's probably in here.
[18:34] Yeah, yeah, it is.
[18:36] So let's go ahead and we'll use this exact same method.
[18:39] Maybe over here with the color.
[18:41] We'll see if we do that.
[18:44] Yeah, wow, that's a big difference.
[18:47] So we need to make sure we're not doing it too much, because as again,
[18:50] we're just losing all of our reflections.
[18:53] So let's go ahead.
[18:56] We'll make sure it's not too much.
[18:59] You just do this back to normal.
[19:01] You have that.
[19:04] I think that is probably good.
[19:07] Just bring the gain and the gamma down a little bit,
[19:10] keeping the reflections for the most part.
[19:13] But it's bringing that whole background area down.
[19:15] I think it's bringing it down a little too much.
[19:17] If I'm being completely honest, so maybe something like this.
[19:21] There we go.
[19:21] And that is a much more centered image.
[19:24] Something I'm noticing, though, is this light doesn't really feel like
[19:26] it's directing the light over here.
[19:29] And we'll change that with volumetrics, which is what we're going to jump into
[19:33] in the next chapter.


### Depth Fog (Far) [19:35]
**Transcript (timestamped):**
[19:35] All righty, hello, everyone.
[19:36] So things are going to look a little bit different than they did in the last
[19:41] chapter, and that's because I did the rest of the comp.
[19:44] But I realized that I wasn't recording for the fog section, the first fog
[19:49] section of two spoilers.
[19:51] So let's go ahead and let's redo it real quick.
[19:54] So we have this color correct.
[19:55] This was the final color correct we ended up going with.
[19:57] We went with a green and purple color tone.
[20:01] We're going to just keep it off for now.
[20:03] We'll recreate this fog setup.
[20:05] So a lot of this is very similar to how we isolated the depth previously,
[20:09] but we're going to do it just slightly different.
[20:11] So I'm going to recreate this section by just dragging this out here.
[20:17] And I'm going to do a dot here.
[20:19] Why won't you let me click on you?
[20:21] What's happening?
[20:22] There we go.
[20:23] So OK, let's let's do this.
[20:26] So the very first thing I'm going to do is do a shuffle node.
[20:29] And I mean, it's the exact same thing.
[20:30] This is shuffling the depth into all the passes.
[20:33] And this is grading the black point in the way.
[20:35] So I'm going to copy this, paste this here.
[20:38] We'll look through this and we'll see it's crazy.
[20:41] So let's grab a grade.
[20:43] So again, everything's just in values that are greater than one.
[20:47] So everything just looks white.
[20:49] So let's go ahead and add a grade node.
[20:51] Make sure it's set to RGBA.
[20:52] I'm not sure if we do use a mask.
[20:55] So it is important that that's set to RGBA.
[20:58] And then we'll do the same thing where we do the black point is the closest object.
[21:01] The white point is the farthest object.
[21:02] So disable this so you're not sampling values that you're changing.
[21:07] We'll do a control click here to sample.
[21:10] I know I didn't say that earlier, but it's control click to sample a color.
[21:13] And then we'll click here and we'll sample the white point really far away.
[21:17] And we'll sample.
[21:18] We can just turn this off by the way.
[21:20] We'll sample this 38 we can see here.
[21:23] So if we turn that on, we get this depth.
[21:26] We don't need these to be four digits.
[21:28] It just needs to be one.
[21:29] So we have something like this.
[21:31] Awesome. So this is going to be the mask for a depth fog.
[21:34] Now let's go ahead and actually create the depth fog.
[21:36] The way you do that is you drop down a color correct.
[21:38] Press C and then you're going to look through it.
[21:41] You're going to blur node after that.
[21:43] But our node is going to be basically the colors that of your fog.
[21:47] So your fog colors are going to be something like this.
[21:50] So we'll just keep it at 100 for now.
[21:52] And something we really want to do, though, is kill the highlights
[21:55] because the highlights are going to affect the blur a lot.
[21:58] So by doing that, you can basically see this is the difference here.
[22:02] So we want to kill those highlights.
[22:03] So the fog is much more flat merge node, and we'll use our depth
[22:08] as a mask of our color.
[22:11] So we'll set this merge node over to mask.
[22:15] If we look at that, we have our fog.
[22:17] And I think for this one, we dialed it in so it's farther away, but it's thicker.
[22:22] So I think the white point comes up.
[22:25] Black point goes deeper like that.
[22:28] We're going to merge this over our background.
[22:30] So this is going to be a over B.
[22:33] And if we look at it like this, we see that is our depth fog.
[22:37] We want this to be plus, though, because we want it to add.
[22:39] So we get something like that.
[22:41] We start getting fog and let's go ahead.
[22:44] Let's see what the values we use negative three and 26.
[22:47] So let's bring this down even more to get closer to the camera.
[22:51] And then I was already at 26.
[22:53] So that's perfect.
[22:54] So basically, the more you bring this down, the closer to the camera gets
[22:57] and the farther away the higher it goes, the farther from the camera gets.
[23:01] So now something I also did here is I used this exact same grade to grade
[23:05] the background as well one more time.
[23:08] And I just brought the background down a little bit again, just because
[23:11] I really want to focus on our main character here.
[23:14] I want this as occluded and hidden as possible.
[23:18] So we'll go ahead and drop another die here to isolate it.
[23:21] So basically, as you can see, we've done the exact same setup
[23:23] just in reverse over here.
[23:26] You look at this grade, it was just gaining it down to point seven.
[23:28] Let's see what I did.
[23:29] I did point five.
[23:31] So I was close enough and we ended up with something like that.
[23:33] So if we look at the two, you can see the difference.
[23:37] The difference is probably the blur size.
[23:39] Yeah, I did 300 over there.
[23:41] So let's do that over here as well.
[23:43] I'm blur size.
[23:43] Basically, if you increase it so much, it's taking just a general idea
[23:48] of the color you're seeing.
[23:49] So the lower you do the blur, the more that color is isolated.
[23:53] It kind of turns into a glow, right?
[23:55] It's just everything's kind of glowing.
[23:57] So the higher you do it, the more it's just taking the general color of your scene.
[24:01] The more it becomes just a flat, one solid, missed color.
[24:05] So you can go crazy high and you basically just have a single color
[24:09] as your background, or you can just do something like 300, which is what we did.
[24:16] The reason you have this color correct isn't just to kill the highlights.
[24:19] If you want the fog to be stronger, you can increase the gain.
[24:22] You can do things like contrast.
[24:24] I would recommend against that, but you can.
[24:26] Sorry, I didn't record this originally the first time.
[24:29] You can also see it with this new color grade, which is very purple.
[24:33] But trust me, it'll look in the end once we have the volumetrics,
[24:36] which we're going to do next.
[24:38] So past Alex, we'll see you there.


### Volumetric Depth Fog (Near) [24:40]
**Transcript (timestamped):**
[24:40] Welcome back to the Level Up Plus VFX workshop.
[24:43] Today, we're going to go ahead and add some foreground volumetric fog
[24:48] using a really cool tool.
[24:50] So in this render, I've included a couple of things
[24:54] from the actual Blender project.
[24:57] You can get a link to download these assets.
[25:00] It'll have the full script here, example script here,
[25:04] and it will have the camera that will have the image for this sequence.
[25:10] And one of the really cool things you will be able to use the camera for
[25:15] is some fake deep information.
[25:17] The very first thing we're going to do is go ahead and add in our camera.
[25:20] So normally you'd add a camera and you'd read from file and navigate to that file.
[25:26] I already have it.
[25:27] So I'm just copy it over.
[25:28] It's just the USDZ file.
[25:31] If we open this up here and we go ahead and we see this USDZ
[25:35] projection of the file and you'll see the camera there and it will load it in.
[25:40] So the next thing we're going to do is use deep from depth.
[25:45] It's a Nuke Survival Toolkit plugin that you can use and use just plug it in here.
[25:50] And you will be able to see we'll actually go ahead and we'll create a new section for this.
[25:54] So let's go ahead and add a backdrop.
[25:57] We'll make it a lot bigger.
[26:00] Because this has a lot of stuff going on.
[26:03] So we have the deep from depth.
[26:04] It's automatically using our depth channel information.
[26:08] And what is this good for?
[26:10] Well, we're not going to go into a deep dive today,
[26:14] but we're going to talk about what this will let us do.
[26:17] First, let's use deep recolor.
[26:20] We'll throw that down and it will want color and we'll want depth.
[26:23] We'll throw this into here.
[26:25] We'll throw the color into that channel here.
[26:28] And if we look from that, now we have our image back.
[26:31] But that's really not very useful.
[26:34] Let's go ahead and do one final note.
[26:36] And that's deep to points.
[26:39] And now this one wants a camera.
[26:41] So we're going to bring our camera down here.
[26:42] We'll plug this in.
[26:44] We'll grab the deep information from this deep recolor.
[26:47] If we look through it, you'll see something pretty cool.
[26:50] You'll get thrown out into the 3D workspace of Nuke.
[26:55] You can navigate from the 3D workspace
[26:58] and the 2D workspace by pressing tab on your keyboard.
[27:02] Something you'll notice is there are these weird stripy lines here.
[27:05] Also, everything's really dark and we'll wait for that to load in.
[27:10] There we go.
[27:11] And we can do some like this.
[27:14] It's so laggy because every time we do a change, it has to reprocess.
[27:18] But let's go ahead and just move this great note over here.
[27:20] We'll gain it up by four.
[27:23] That should make it a little bit brighter.
[27:24] So that looks about right.
[27:26] But you'll notice there are these weird stripy lines on everything.
[27:28] That's because we didn't crop our image earlier.
[27:32] And as you can see, our bounding box is going out.
[27:34] I believe this is because of our glow node.
[27:36] It is.
[27:38] So we're going to go ahead and we'll crop it in first.
[27:40] Drop crop here.
[27:42] I think that's all we need for that to be fixed.
[27:46] Let's double check.
[27:47] And it is.
[27:48] Isn't this wild?
[27:49] Let's go ahead and look through camera three and we can see.
[27:53] Oh, it just looks like a plane.
[27:55] But if we actually I've scrolled, if we actually zoom out and move in,
[28:01] you can see this is a real, really dense point cloud.
[28:06] You can actually make it more dense if you wanted to.
[28:08] But I think this is good enough for our cases, because we're just going to use
[28:12] this to place some fog cards, which is exactly what I'm going to do now.
[28:16] I think the fog card I want to go right in front or at this green line here.
[28:21] So that in our image is right over here.
[28:23] And this is going to be the start of our fog.
[28:25] So the reason we're doing all of this is that instead of having
[28:28] this fog be based on the world position pass, and it's just infinitely away
[28:33] and it gets less dense as it comes towards the camera, it can be
[28:37] at its most dense at a certain spot and get less dense towards the camera
[28:41] from that spot.
[28:43] So that's why we're doing this.
[28:44] Let's go ahead and drop that card.
[28:46] Let's go ahead and add a noise to it.
[28:48] I'm actually going to use noise advanced just because I want to.
[28:52] If you did this, you could actually animate the noise or do some cool stuff with it.
[28:57] But I'm going to use the noise advanced node.
[28:59] I think that's part of the Nuke Surveillance Toolkit, so you will need to have that installed.
[29:03] And I'm going to make sure that this is just our outputting RGB instead of RGBA.
[29:10] Finally, we'll throw down a scan line renderer.
[29:12] We'll have this be our object.
[29:14] Our camera is our camera.
[29:16] Looking at the deep through points node, we're going to go ahead and grab that card
[29:21] by double clicking on it.
[29:22] We'll bring it up.
[29:24] We're going to have to scale it.
[29:25] I have it set to use the blender command, so I'm pressing G, S, etc.
[29:29] But by a Nuke's defaults or something else.
[29:33] And we're just going to position this perfectly up by that area here.
[29:38] It's going to be something like this.
[29:39] We're going to want to make sure we're scaling it to fit our entire scene.
[29:42] So it'll be something like that probably.
[29:44] Now, if we look through the scan line renderer, we can see it's not perfect.
[29:48] So let's go ahead and let's scale it up even more.
[29:51] So I've done that.
[29:53] Keep scaling.
[29:55] Maybe switching here G to bring it up.
[29:58] And now we have that.
[30:00] So now what do we want to do?
[30:02] We want to put that over, right?
[30:03] We want that fog over our background and we want to make sure this grade is not like that.
[30:07] We'll do something like this.
[30:09] Here we go.
[30:11] So let's look through it.
[30:12] Well, we can't see anything.
[30:13] Well, of course not because we're not holding out or using any of this deep information.
[30:17] Same thing as if we were to use the depth pass.
[30:20] For example, if we actually take this, we mask out our depth mask.
[30:24] You get something that looks like this.
[30:25] So if you wanted to, you could just drop in a grade or actually let's use a color.
[30:29] Correct.
[30:30] Make sure this is set to RGBA.
[30:32] If we gained this down, maybe increase the contrast.
[30:36] You can see we're increasing that.
[30:38] Bring the gamma down.
[30:39] We can make it.
[30:41] You know, there's a wall of fog there and it can creep in and we get stuff like that.
[30:45] That's just using a normal depth pass to control our depth information.
[30:50] But I want to use the deep one because it's a node that I made.
[30:53] So big shout out to VFX Showdown, by the way.
[30:56] They are the original people who taught me a lot of the stuff I'm teaching you guys
[31:01] in this video.
[31:01] I'm just doing it in one giant workshop that I think is more of a step by step
[31:08] showing you guys how to do everything.
[31:10] So I made this node and you can get it if you downloaded the script.
[31:14] It's called Deep Blur.
[31:16] It has this alpha ad section, which were, you know, it's useful when the input
[31:21] doesn't contain an alpha channel.
[31:23] Otherwise, the suggested value is one.
[31:26] The defaults come in like this.
[31:29] Let's go ahead and throw that after our scanline renderer.
[31:32] As you'll see, you can't hook this up no matter how much you try because now this
[31:36] is a deep image and you can't plug a deep image into a normal image.
[31:40] You need something called deep to image.
[31:44] And now I could.
[31:46] But that alone doesn't do Jack.
[31:48] As you can see, it is actually having some difference there.
[31:52] You can see because the alpha is actually different.
[31:55] It's just 0.55 because that's what deep blur is saying the alpha is.
[32:00] But other than that, it's not doing anything.
[32:02] That's because before we do the deep damage, we need to do a deep holdout,
[32:08] which is actually called deep merge.
[32:10] And then you've set it to hold out.
[32:13] So we'll pop that in there.
[32:14] And this is where all this information comes into play again.
[32:17] You plug that into the deep recolor and you can see it's being held out.
[32:21] So it's like a depth pass, but instead of using the global depth coordinates,
[32:25] it's coming from where this card starts.
[32:28] And the cool thing about this deep blur node is it lets us blur the card
[32:33] in the forward and backward direction.
[32:35] So if we increase this blur, as you can see, it's blurring more towards us.
[32:41] And if we were just to set this to zero, this is just the card being
[32:44] included by the deep holdout.
[32:47] It's not very useful.
[32:48] It looks kind of weird.
[32:49] So we'll just set this blur something pretty strong actually.
[32:54] I think something like this.
[32:55] Then now if we played with the alpha add, you can see what it does.
[32:58] It adds the alpha channel in, but it also kind of controls the strength of this.
[33:03] So if we look at our final image now, go ahead and see this even stronger.
[33:09] So you can see the background is becoming more or less visible as we do this.
[33:13] The fall off of the fog changes.
[33:15] I think I'm going to leave it at something like 0.8.
[33:20] And now we need to color this information.
[33:22] So let's drop a merge node.
[33:23] We'll set this to multiply.
[33:26] And it's going to be a multiplied by B.
[33:27] And we're going to use the color correct and the blur node again, just like we did
[33:32] for the fog.
[33:33] We'll throw this in here.
[33:35] We'll look through the blur node for now.
[33:36] We're going to set this way higher than we did for our previous one.
[33:41] This could we want the global global color.
[33:44] And we also want it to be brighter.
[33:46] So I'm going to do increased in contrast just a little bit so it's more localized.
[33:51] So when you increase the contrast, the fog is going to be denser in these areas.
[33:55] And then we'll go ahead and multiply this over.
[33:58] You'll see that's what it looks like.
[34:00] And when we do the overpass, you can see that you're actually getting like this
[34:04] cool volumetric fog.
[34:06] And as I can see, I need to increase the blur more.
[34:10] So it defaults to going to a maximum of 10, but I want it to be higher so you can just
[34:17] keep scrolling when you get farther than 10.
[34:20] You'll also notice that our background is just completely black now.
[34:23] Maybe that's what you want, but it's not what I want.
[34:26] So I could do one of two things.
[34:27] I could have it be a plus or I could keep it as an over and I could just control the mix.
[34:33] So I can really dial in how much.
[34:36] But the problem with that is it lowers the overall amount of fog we have.
[34:40] So for this version, I also need to make sure my mask is still not using that.
[34:45] I will go ahead and we'll set this to over for now.
[34:49] And we can see that the reason this is so strong is because
[34:53] our deep layer was just way too strong.
[34:54] I was just basing it off of where that was falling off.
[34:58] So we'll set this to 10 for now.
[35:00] And we'll maybe just keep, keep increasing this, just keep creeping it a little bit closer to the camera.
[35:07] I want it to just barely be overlapping on our character here in the foreground.
[35:11] Like, oh, that's perfect.
[35:13] I like that.
[35:14] But obviously the alpha is too strong.
[35:18] So let's pull it back.
[35:20] So let's maybe have the alpha be something really low.
[35:23] And you get something that looks like this.
[35:25] If you set it to zero, it'll break.
[35:27] But if you set it just to barely above zero, you can see what happens.
[35:31] So it's basically a really cool function.
[35:34] So I'm going to set this to something like that.
[35:37] Maybe less, something like that fog.
[35:40] And this is the kind of fog that I actually think is cool to keep adding saturation to
[35:45] because it really gives our lights color.
[35:47] And of course, we might want to change those colors in the future.
[35:50] But I think for now, this is exactly what I want.
[35:54] Now, I also can start changing the shape of the noise.
[35:57] Obviously too small.
[35:58] It starts looking a little weird.
[36:00] But if we go bigger, usually we get some more interesting results.
[36:05] And this is also where we can see a difference between the source of the lights.
[36:11] So the source of the lights, because we're doing this color correct,
[36:14] are really what's deciding where it's the brightest.
[36:17] And as we can see, this area over by the shop, it's just not bright enough.
[36:22] We want this to be creating some more brightness.
[36:25] So I think the way I did this over here, yeah,
[36:27] so I just rodeoed it out and I graded it up.
[36:29] So I'm going to just copy that.
[36:33] I'm going to paste that right before the blur.
[36:36] We can see what that did.
[36:39] Yeah, there we go.
[36:40] And now obviously it's a little too saturated.
[36:42] So we'll pull it down.
[36:43] Something like that.
[36:45] So now we have some fog by our shop.
[36:48] It says if it's being emitted by the light of the shop,
[36:51] maybe I even can don't rank that contrast.
[36:53] Yeah, I think something flatter like this should be good for now.
[36:56] So now the one thing you will notice is that some of your edges look a little bit weird.
[37:00] So edges where there wasn't a lot of contrast before,
[37:03] but now there is, for example, this one,
[37:06] it was a dark against a lighter color.
[37:09] And now we're making it a lighter color against a dark color.
[37:12] So we're going to go ahead and just cheat it a little bit.
[37:14] We'll drop down a blur node and we're going to just crank this until that kind of goes away.
[37:20] And it just takes one and a half pixels.
[37:23] And it's basically gone, or at least the hardest part of the edge is gone.
[37:27] I'm sure there's a more sophisticated way to do that, but I think it works.
[37:32] So now we've added our foreground fog and congratulations.
[37:36] You are so far through this comp.
[37:38] Look at where you started.
[37:40] Look at where you are.
[37:41] We've changed the look of this a lot and we can always go back to our grade.
[37:46] We can make that give this a completely different look if you wanted to.
[37:49] Let's push it more towards the blue.
[37:51] Oh, I like that.
[37:52] Actually, that actually looks a lot more like our original.
[37:55] Maybe, you know, just add a little bit more color to it.
[37:59] Maybe even just bring this back.
[38:01] Maybe bring it back.
[38:05] Now we'll keep it dark.
[38:06] So finally, we could add another color correct.
[38:09] Start dialing some more looks in.
[38:12] So we'll brighten this up.
[38:13] We'll see what we're working with here.
[38:16] So doing this really crunchy look real quick contrast up gain up just to see kind of a more
[38:22] brighter, more sharper version of this image.
[38:25] We can see that I don't really like this green, but it's different than the last time.
[38:29] So I think I'm going to keep it.
[38:31] And that's because I didn't recolor this light.
[38:33] I think in my original comp, I was recoloring these lights.
[38:36] They were blue and they usually come out as a more of a white color.
[38:41] But for this comp, I thought I'd just leave them.


### Lens FX Recreation [38:43]
**Transcript (timestamped):**
[38:43] So now after that is done, we can actually start adding some lens effects.
[38:48] And not the defocus but see to focus.
[38:50] We'll throw this in here.
[38:52] We just look through it.
[38:53] It's going to be all out of whack because it doesn't know what to focus on yet.
[38:57] So we just grab our focal point.
[38:58] Let's put it on a character and boom, our character is in focus and the background
[39:03] is super out of focus.
[39:05] Something we're also going to do as well is set this to direct because that's the way
[39:10] Blender uses its defocus.
[39:12] I really think that this is too purple now.
[39:15] I think we I got a little ahead of myself.
[39:18] So maybe let's dial this back.
[39:23] We get some of that.
[39:24] Let's just throw it onto the other side and see what happens.
[39:28] Ooh, I like that a lot.
[39:31] That is a really warm gray.
[39:32] And that's interesting.
[39:34] Maybe just keep going around the circle to see what the other stuff looks like.
[39:40] All very interesting looks so far.
[39:46] We go back down to where we were at.
[39:49] Yeah, let's do a warmer gray.
[39:51] Let's do something like this today.
[39:54] All right.
[39:55] So I like this.
[39:57] So let's go ahead and we've added our CD focus.
[40:00] The next thing we're going to add is our anamorphic lens flares.
[40:05] So this is where we're going to use our emission pass against throw down a dot,
[40:09] connect it here.
[40:10] And this is like the most procedural way to do anamorphic lens flares without doing optical
[40:16] flares plugin.
[40:18] So let's go ahead and throw down an optical glow.
[40:20] We'll look at it and we'll see we're glowing all of our emission passes.
[40:24] And now I want to do a couple things.
[40:26] I want to use threshold.
[40:29] If you threshold, where's the threshold option?
[40:33] There it is.
[40:34] So we can crank in our threshold just to make sure that we're not getting some stuff that
[40:38] doesn't need flares.
[40:39] I'm going to just pull that in like that.
[40:43] There we go.
[40:45] And now we can crank our crank up our aspect ratio like that.
[40:50] And boom, you flares.
[40:51] So as you can see, you get optical flares.
[40:54] If you just crank up the aspect ratio,
[40:57] if you just merge these over, I think you plus them.
[41:00] But we'll see.
[41:03] I have to do glow only as well.
[41:06] Effect only.
[41:07] We get our optical glow lens flares.
[41:10] So now if you want them a little bit more visible,
[41:12] crank up the brightness on them, and you can really see,
[41:16] I have to remember that silly, silly,
[41:19] Rotopaint was just on one frame.
[41:21] So I'm going to set this to all frames.
[41:23] And that's going to get rid of that one underneath the shirt there.
[41:26] Now we have some cool lens flares on everything.
[41:30] Next, let's go ahead and add just a tad of bloom.
[41:32] So we're going to add a blur node, a merge.
[41:36] It's going to be A plus B.
[41:38] We're going to just plus over this blur.
[41:42] If we look at it, it's very bright.
[41:44] Now if we just blur this, we can see we're just adding a bit of bloom here.
[41:51] And so maybe something very subtle.
[41:54] Just a couple, couple frames there.
[41:56] I'm not going to set this to a point.
[41:57] I usually go with 0.33.
[41:59] I don't want it to be too much.
[42:01] You can also throw in a color correct.
[42:03] If you need to, increase the contrast.
[42:08] You can increase the gain if we need to, or decrease the gain.
[42:10] I think something like this is good.
[42:13] So it's just a little bit of bloom.
[42:15] It's making our highlights way too bright though.
[42:17] Let's go ahead and kill those highlights.
[42:20] So I just put down the gain,
[42:22] and maybe even bring down the gain in the mid-tones.
[42:25] So if we look through this, just plusing that over,
[42:30] just getting a little softer edges for very hot objects,
[42:34] which is mimicking real camera effects.
[42:38] And now if it's getting too saturated, you can always just pull the saturation down.
[42:42] We get just the ever so softer look to it.
[42:48] Let's go ahead and sharpen it up.
[42:50] Speaking of having softened it,
[42:52] throw it down a sharpened node.
[42:54] It just kind of gives it that overly sharpened effect.
[42:59] It's a little too strong by default.
[43:01] I usually pull down the size to 2, and maybe the amount to 0.5.
[43:06] But this should actually be going before our defocus.
[43:10] So the next thing we're going to add is just the slightest hint of chromatic aberration.
[43:15] We're going to use the AP tools chroma pass for that.
[43:19] Go ahead and add in the AP chroma node.
[43:21] As you can see, nothing happens.
[43:23] And for this node, the way you actually add the chromatic aberration is you change the scale.
[43:27] So if I increase the scale to 0.1, it's going to be a lot.
[43:30] Yep, that's... no, that's art.
[43:34] No, of course not.
[43:35] This needs to be a very small value.
[43:37] So 1.01.
[43:40] Still a little too strong.
[43:42] 1.001 is, I think, a little too little.
[43:47] Let's try 1.05.
[43:49] And that is perfect.
[43:51] Just the slightest bit.
[43:54] You might even bring that down a little bit further.
[43:57] Then I want our center on our input.
[44:01] Because that's how real lenses work.
[44:04] The chroma will happen more on the edges than it will on the center of the screen.
[44:09] And that's why I think maybe...
[44:13] 8.
[44:14] Yeah, that looks good.
[44:16] I like that.
[44:17] Just the slightest amount.
[44:19] It's just a slight realism factor.
[44:22] Some people don't like chromatic aberration.
[44:24] I think it adds realism.
[44:26] But that's up to you.
[44:27] Just notice that we have this giant bounding box.
[44:31] So we should do a crop node before...
[44:33] That's tracker node.
[44:35] Let's do crop node before.
[44:38] So we don't get that red edge that we were getting on the bottom.
[44:41] And now it's a blue edge.
[44:42] Why?
[44:43] Why?
[44:43] There we go.
[44:46] There we go.
[44:46] No more edge.
[44:47] Finally, let's add some lense dirt.
[44:49] You can download free lense dirt from...
[44:51] I think Action VFX has a pack of free lense dirt.
[44:54] I think that's the one I'm using.
[44:55] I actually used ponishers.
[44:58] I think one of his fibers from his surface imperfections volume.
[45:02] And then it's basically the same thing as before.
[45:04] Color correct, blur.
[45:06] As you can see, it's a lot of the same process.
[45:09] And then emerge.
[45:10] A gets multiplied by B.
[45:14] Oh, A is multiplied by B.
[45:18] And then we'll put this back over the image.
[45:21] For this one, I'll be...
[45:24] I think it's a plus.
[45:26] Yep.
[45:27] And then if we want the color to be a little bit more interesting,
[45:33] we can do something like blur this out.
[45:36] And if we want it to stand out,
[45:37] we can gain it up.
[45:39] That'll make it brighter.
[45:40] We can get it down to make it less bright.
[45:42] And something we should also do is defocus this
[45:45] because it's not really realistic for it to be in focus.
[45:49] This is basically dirt that's on the lens.
[45:51] Why would the dirt on the lens be in focus?
[45:52] So by defocusing it, we get that, which is lense dirt.
[45:56] And it looks really cool.
[45:58] Now, in general, I think that this shot is a little too bright.
[46:02] Also, this should be a cryo.
[46:05] Also, this should be cropped now again.
[46:09] I mean, you could do this at the end,
[46:10] but I just keep on throwing it on there
[46:13] just to help render times keep slow.
[46:16] So a couple of things are happening.
[46:17] I think this color grade in our main grade is just too purple.
[46:23] And I want it to not be that.
[46:25] So let's go ahead and go through the wheel again.
[46:27] And we'll see some different looks we can do.
[46:29] We can do this blue look.
[46:31] And this will be a teal look.
[46:32] I don't think this will look that great.
[46:35] Yeah, I'm not a huge fan of the teal look,
[46:38] but we can do something warm, perhaps.
[46:40] Let's do a black smash.
[46:42] We'll have B, want it to be something kind of realistic.
[46:47] So something like that.
[46:49] It should be lifting the blacks,
[46:50] but we need to do our color correction first.
[46:52] So we need to crank this contrast up again.
[46:54] If we do that, we look through the black smash.
[46:58] You'll see it's lifting our blacks up.
[47:00] So obviously, this is way too much contrast,
[47:03] but if we do it something like that, get this down.
[47:06] I think in general, the saturation is a little too much.
[47:10] Maybe something like this.
[47:12] Oh, yeah, I like this.
[47:13] I like how this is looking.
[47:14] I still not sell sold on the color.
[47:18] Let's try something a little bit more harsh.
[47:21] And something I'm noticing is I hate this up here.
[47:24] Let's go ahead and fix that right now.
[47:27] So here, we're getting this up.
[47:30] Let's go ahead and drop down another roto.
[47:34] Do a grade.
[47:37] We're going to take a peek here.
[47:41] I'll see why this is so crazy.
[47:46] Let's just grab these lights in general.
[47:50] Oh, great.
[47:50] Gain them down all the way.
[47:52] So we blur that out before, after, if we moved that completely.
[47:57] Oh, yeah, that's much better.
[47:58] Oh, yes, there we go.
[48:04] Okay.
[48:04] Yeah, that was that window is throwing me off.
[48:07] We don't have to bring it down entirely,
[48:10] but we can bring it back a little bit.
[48:13] Some other things you can do is you can add a soften node.
[48:16] In general, when you're comping CG stuff, you love this node.
[48:19] Soften is everything up.
[48:21] It's different than a defocus node,
[48:24] but if you wanted to know how, I don't have the answer.


### Grain [48:26]
**Transcript (timestamped):**
[48:27] And then finally, you can add a LumaGrain node.
[48:30] That's LumaPictures.
[48:32] You might have to download this one off Nucopedia,
[48:34] but it is free.
[48:35] And so something interesting about the LumaGrain node
[48:38] that's different than the others is you can use a mask input.
[48:42] So let's go ahead and do that.
[48:43] So originally we have this mask,
[48:45] the grain's going up, up, up, all the way into the highlights.
[48:49] And that's not realistic.
[48:50] Usually as you approach a highlight, the grain decreases.
[48:53] So let's add a cure node.
[48:54] We'll just use the LumaCure.
[48:56] Same as always.
[48:57] We're going to invert it for this one.
[48:59] Now we need to choose the areas where we don't want this grain.
[49:01] So I'm going to say it's going to be stuff that's just insanely highlighted.
[49:05] I'm going to plug the mask in here
[49:07] and make sure the mask option is selected.
[49:09] Now you could invert it as well over there,
[49:11] but now as you can see, the stuff that's really exposed
[49:15] doesn't have grain, which is much more closer to life
[49:19] than it would be otherwise.


### Final Thoughts [49:20]
**Transcript (timestamped):**
[49:21] So we are finally at the finish line.
[49:24] This has been the compositing workshop for CG,
[49:28] fixing your renders in post.
[49:30] I hope you guys enjoyed.
[49:31] If you really want to see more content like this,
[49:34] Nuke educational content or Blender content,
[49:37] go ahead and subscribe.
[49:39] If you're wondering how to render out a scene of your own
[49:41] that have all these render passes,
[49:43] go ahead and click on the video that's up in the top right now
[49:47] or click on the link in the description where I have a video
[49:50] where I show you how to install my custom Blender
[49:53] to Nuke compositing group.
[49:56] It's very straightforward and basically you just connect
[49:59] all your inputs to the output and you set an output path
[50:01] and it does everything for you.
[50:03] So it's very nice.
[50:04] I hope you guys enjoyed.
[50:06] Next month I will be releasing basically a Nuke 101 course.
[50:10] It's going to be teaching you everything you need to know
[50:12] about how to composite VFX on live action plates.
[50:16] I'm also going to be releasing follow-up videos to this one
[50:20] that address some major questions that show up
[50:23] I'm sure the comments will have a few,
[50:26] but that video will take more time.
[50:29] If you're wondering about any step in this process,
[50:32] I'm not the only resource for this.
[50:33] VFX showdown again, I use a lot of his methods here.
[50:37] They are kind of like just the standard methods,
[50:39] but you know I learned them from him,
[50:41] so I got a shout-out.
[50:42] I also want to shout out VFX4filmmakers.com.
[50:47] He's a personal friend of mine and he makes amazing new videos.
[50:50] He is my mentor.
[50:52] He taught me all of the stuff I needed to get started learning,
[50:56] and I am so grateful for having him get me into Nuke compositing
[51:01] because man oh man, I do not miss after effects.
[51:04] Anyway guys, I've been Alex from Level Up Plus VFX,
[51:07] and I'll see you guys in the next video.



---

## Captured Frames

- [2:16] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_000.jpg — shader rebuild backdrop final
- [6:40] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_001.jpg — layer contactsheet blender
- [8:30] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_002.jpg — diffuse colour direct indirect shuffles
- [8:48] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_003.jpg — plus then multiply
- [9:16] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_004.jpg — glossy pass
- [10:00] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_005.jpg — diffuse plus glossy
- [10:52] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_006.jpg — transmission
- [11:55] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_007.jpg — emission plus
- [12:38] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_008.jpg — environment pass
- [13:12] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_009.jpg — glow exponential
- [13:40] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_010.jpg — shader rebuild backdrop
- [14:30] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_011.jpg — main grade colorcorrect
- [16:06] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_012.jpg — depth shuffle grade
- [16:35] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_013.jpg — depth masked grade
- [17:46] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_014.jpg — grade before glossy
- [21:30] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_015.jpg — depth mask sampled
- [22:36] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_016.jpg — fog merge plus
- [26:30] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_017.jpg — deep from depth recolor
- [28:05] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_018.jpg — deep point cloud
- [32:20] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_019.jpg — deep merge holdout
- [34:05] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_020.jpg — volumetric fog result
- [40:22] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_021.jpg — emission glow
- [49:00] tutorials/frames/elevate-your-renders-in-post-nuke-compositing-full-workshop/frame_022.jpg — grain highlights

---

## Structured Notes

### Core Technique
A full environment comp from a Blender/Cycles multi-pass EXR. First a **shader rebuild**: for each of diffuse, glossy and transmission, (Direct + Indirect) × Color, then plus each component, plus Emission and Environment. Then a main grade, depth-masked grades, a depth-pass fog, deep volumetric fog cards (`DeepFromDepth` + `DeepMerge` holdout), lens effects and grain.

### Summary
LevelUp+ VFX rebuilds a Blender alley render (light passes `Diffuse_/Glossy_/Transmission_` `Direct`, `Indirect`, `Color`, plus `Emission`, `Environment`, `depth`) inside a backdrop labelled SHADER REBUILD. Each Blender component uses the same maths: **Merge plus** Direct + Indirect, then **Merge multiply** by Color. The components are plussed together, with Emission and Environment added on top. Because every pass is separate, corrections can go *inside* the rebuild. The author's own version put the depth-masked background darkening **before the glossy plus**, so the reflections survive the darkening. Then: a MAIN GRADE (ColorCorrect), depth-pass masks, a far depth fog (Constant colour masked by the graded depth, merged plus), and near volumetric fog. For the fog, `DeepFromDepth` turns the 2D depth into fake deep data, which positions 3D fog cards; these are rendered deep, blurred with a toolkit `DeepBlur`, held out with `DeepMerge (holdout)` and converted back with `DeepToImage`. The author credits VFX Showdown for the deep fog node. Finish: defocus, anamorphic flares from the emission pass, and luma-masked grain.

### Key Steps
1. Overview of the finished comp: SHADER REBUILD, MAIN GRADE, FOG and DEEP DEPTH PASS backdrops in sequence; the viewer channel bar lists the Blender layers rgba, depth, Environment, Glossy_Direct, Glossy_Indirect, Glossy_Color, Diffuse_Color, Diffuse_Indirect, Diffuse_Direct, Emission, Transmission_Direct, Transmission_Indirect, Transmission_Color [frame_000].
2. Inspect all layers with a `LayerContactSheet` [frame_001].
3. Diffuse: three `Shuffle`s (Diffuse_Direct, Diffuse_Indirect, Diffuse_Color) off Dots; the first Merge appears as `(over)` by default [frame_002].
4. Set the Direct+Indirect Merge to `plus` and the Merge with Color to `multiply` ("a plus and then a multiply") [frame_003].
5. Glossy: copy the same Shuffle/plus/multiply block with the Glossy layers [frame_004].
6. Plus the glossy result onto diffuse: the reflections appear on top [frame_005].
7. Transmission: same block (Transmission_Direct / _Indirect / _Color), then plus [frame_006].
8. Emission: a single Shuffle, no maths, plus onto the rebuild [frame_007].
9. Environment: Shuffle `Environment` and plus it (black here since it carries no alpha; it shows where the world/sky is visible) [frame_008].
10. Glow on the lights: a toolkit Glow Exponential (the narration names the Spin tools glow) after the rebuild [frame_009].
11. Select everything and wrap it in a `Backdrop` labelled SHADER REBUILD [frame_010].
12. MAIN GRADE backdrop: `ColorCorrect` with contrast 1.2 and gain 2 (narration), shadows and midtones pushed toward blue [frame_011].
13. Shuffle `depth` and `Grade` it (black/white point) into a 0–1 mask; grade the alpha too, or the mask won't work [frame_012].
14. Use it as a mask: `Shuffle31` (depth) → `Grade35` → **mask** input of `Grade36` after `ColorCorrect22` to darken the background [frame_013].
15. The author's preferred version puts the depth-masked Grade **inside the shader rebuild, before the glossy plus** (the crossed-out node in the backdrop), so the background darkens but its reflections are kept [frame_014].
16. Far depth fog: `Shuffle34` depth → `Grade45`, black/white point set by sampling the depth (narration: about 300 for the far point) [frame_015].
17. Fog colour (Constant/colour) masked by that depth (`Merge` set to mask), then merged over the image with `plus` (not over) so it adds light; Blurs and gain inside a FOG backdrop [frame_016].
18. Near volumetric fog, DEEP DEPTH PASS backdrop: `Crop8` → `DeepFromDepth2` (uses the depth channel) → `DeepRecolor3` (color + depth) → `DeepToPoints3` with `Camera3` imported from Blender [frame_017, frame_018].
19. In the 3D view of the point cloud, place fog cards at the right depth (Blender-style G/S hotkeys enabled) [frame_018].
20. Render the cards deep, `DeepBlur` (toolkit node, has an "alpha add" for inputs without alpha), and `DeepMerge` set to **holdout** against the DeepRecolor so the alley geometry cuts the fog [frame_019].
21. `DeepToImage` back to 2D, merge over (or plus); alpha add set just above 0, contrast/saturation for density and light colour; the result is volumetric fog in front of the character [frame_020].
22. Lens FX: a defocus node focused on the character, set to match Blender's defocus (node name unclear in the narration, 'see to focus' [transcript 38:48]), then anamorphic flares from the Emission pass with `bm_OpticalGlow` [frame_021].
23. Grain: `Soften1` → `Keyer10 (luminance key)` as a mask so `LumaGrain` sits mostly in the dark areas, not the highlights [frame_022].

### Nodes / Tools / Settings
- Blender layer names: Diffuse_Direct/Indirect/Color, Glossy_Direct/Indirect/Color, Transmission_Direct/Indirect/Color, Emission, Environment, depth [frame_000]
- `Shuffle`, `Merge2` `plus` (Direct+Indirect) and `multiply` (× Color) [frame_003]; `LayerContactSheet` [frame_001]
- `ColorCorrect` (contrast 1.2, gain 2, per narration) [frame_011]; `Grade` on depth with mask input [frame_013, frame_015]
- Deep: `DeepFromDepth`, `DeepRecolor`, `DeepToPoints`, `Camera`, `DeepBlur` (toolkit), `DeepMerge (holdout)`, `DeepToImage` [frame_018–frame_020]
- Lens/finish: `bm_OpticalGlow` [frame_021]; `Soften`, `Keyer (luminance key)`, `LumaGrain` [frame_022]
- Toolkit nodes from the Nuke Survival Toolkit (narration)

### Difficulty
Intermediate

### Foundry App & Version
Nuke (render from Blender/Cycles). Version not specified on screen.

### Tags
compositing, aovs, merge, grading, deep-compositing, volumetrics, defocus, intermediate

---

## Related Tutorials
- How to do CG Shader/Beauty Rebuild in Nuke (`how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh.md`): same plus-multiply rebuild with Redshift names; same author as the deep fog node credited here.
- Intro to Deep Compositing (`intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-.md`): real deep renders instead of DeepFromDepth; same holdout/DeepBlur fog-card idea.
- How to use NUKE to Composite Blender Renders (`how-to-use-nuke-to-composite-blender-renders.md`): Blender pass setup and template for the same pass names.
