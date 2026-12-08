---
title: How to do CG Shader/Beauty Rebuild in Nuke | AOVs | Nuke Guide #nuke #compositing #cg #shaders
source: YouTube
url: https://www.youtube.com/watch?v=st2i80rzoWY
author: VFX SHOWDOWN
ingested: 2026-12-08
app: "NukeX"
version: "not specified"
tags: [compositing, aovs, merge, channels, grading, intermediate]
extraction_status: complete
frames_dir: tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/
frame_count: 24
frame_status: complete
uncertainty_frames: []
grounding: key-steps-anchored (18/18 steps, 2026-12-08)
frame_selection: explicit-timestamps (supplied to select_frames.py; NOT evidence that the frames were read -- see `grounding:`)
---

# How to do CG Shader/Beauty Rebuild in Nuke | AOVs | Nuke Guide #nuke #compositing #cg #shaders

**Source:** [YouTube](https://www.youtube.com/watch?v=st2i80rzoWY)
**Author:** VFX SHOWDOWN
**Duration:** 21m59s | 11 section(s)

---

## Raw Data (for Claude Code extraction)

## Ingest Safeguard Report

_Auto-generated at ingest/frame-capture time — explains why `extraction_status` may be `needs-review`. Safe to delete once reviewed._

- **CRITICAL:** Empty transcript in chapter 'Outro'
- WARNING: Caption cross-check FAILED -- which is NOT the same as the video having no captions: ERROR: Unable to download video subtitles for 'en': HTTP Error 429: Too Many Requests. The second witness was never read, so this transcript is UNVERIFIED rather than verified-clean. Re-running ingest.py on this URL may well succeed; the failure is usually transient.

---

Frames captured — see "Captured Frames" section below.


### Intro [0:00]
**Transcript (timestamped):**
[0:00] Hello everyone, welcome back to the channel.
[0:02] And today in this video, we are going to take a look at the shader rebuild, also we call
[0:06] the beauty rebuild inside nuke.
[0:09] So as you can see, I have this car pass and we are going to rebuild this entire CG shader.
[0:14] I already rebuild the shader using these three types of shader rebuild.
[0:20] So as you can see in the first one, we are only using the plus operation and in the second
[0:24] one, we are using plus and multiply.
[0:27] And in the third one, we are using plus, divide and multiply.
[0:31] First of all, why we are building this shader rebuild instead of directly using this CG
[0:36] in our plate.
[0:38] And the second question is why we are using these three, why we have these three types
[0:44] of shader rebuild.
[0:45] What's the advantage of using plus and what's the advantage of this plus multiply and what
[0:50] is the advantage of this thing and why we are doing this.
[0:53] So we will cover all these questions and we will take a look at the advantage of all these
[0:59] three types of shader rebuild.
[1:01] So let's get started.
[1:03] So as you can see, first of all, I have, I already share this car Ferrari car project


### Ferrari car exr [1:06]
**Transcript (timestamped):**
[1:08] file.
[1:09] So if you don't know, I will reach out again in this, in the video description, I already
[1:13] share in my discord server.
[1:15] So if you don't know, you can check that out.
[1:17] I also built this basic AB comp.
[1:21] So what you have to do, you have to do a shader rebuild, then you can grade a always to match
[1:25] with your plate.
[1:26] So this is the plate and this, this is the raw CG look like you have to add shadow and
[1:32] match the color and everything to this backplate.
[1:35] So we will going to take a look how to build this first, first pipe, the shader rebuild
[1:39] because we have this multipass EXR.
[1:41] So we have to rebuild this entire beauty with all those expectular color and all those passes.
[1:48] First of all, if I click here, first of all, let's see how many passes we have.


### AOVs/Multipasses [1:50]
**Transcript (timestamped):**
[1:54] So just add layer context sheet.
[1:59] And as you can see, so this car render, I rendered myself using redshift render and redshift
[2:06] is giving us all, all passes, all passes that you can imagine redshift can give us, but
[2:12] I rendered what I need.
[2:14] So I rendered all these passes to diffuse lighting, specular lighting, refraction, refraction
[2:22] filter and refraction, reflection filter and reflection, diffuse filter, GI, refraction
[2:30] raw, refraction, refraction raw, reflection raw, okay, and GI raw, diffuse lighting raw,
[2:38] and we have this AO pass, okay, and we have a depth and normal, the position and the puzzle
[2:45] mat.
[2:46] Basically we have ID, ID mats for each pass, each of the thing.
[2:49] ID mat, this one will show ID mat.
[2:51] This is another ID mat, this is another ID mat and this is the shadow mat.
[2:54] Okay, so we have every pass that we need in this one.
[2:58] And we will also going to take a look why we have this raw passes here.
[3:02] As you can see, we have this GI raw, reflection raw, all that things.
[3:06] And we also have this filter, this filter and this diffuse filter, all that stuff.
[3:11] As you can see in the plus one, what we are going to use.


### Shader Rebuild (Plus Operation only) [3:12]
**Transcript (timestamped):**
[3:14] So in the plus one, it's very simple, we just see, you just need to use light passes.
[3:18] So as you can see, what I mean by it just a basic passes, just like we have this diffuse
[3:23] lighting, it just contain the lighting, light direction in this entire scene.
[3:28] It contain all the lights and with the object color itself.
[3:31] So as you can see, you can see the red color and you can see the light direction.
[3:34] We see the shadow here.
[3:35] We have this, we have a GI.
[3:37] So it's basically a bounce light.
[3:39] So the GI also contain the car color and the light direction, light bounces.
[3:44] We are using plus because in CG rebuild, we always have to use plus operation.
[3:49] We don't need to do any screen or see screen or anything like that.
[3:52] So as you can see, when I merge, we look like this.
[3:54] Okay, the next passes, we have a reflection.
[3:57] So we have this reflection, reflection and we have this specular.
[4:02] So we have all the specular direct indirect everything.
[4:05] So we just plus everything together.
[4:08] And in the end, if I'm compare with beauty, we have one to one result.
[4:13] As you can see, I'm doing one to one and it's matching pixel to pixel.
[4:18] We have some, no, there are some issue with the viewer, but as you can see, it's totally
[4:23] matching.
[4:24] So this is very basic basic stuff, basic CG rebuild, you can imagine.
[4:28] So it's very basic.
[4:30] What is the advantage of this thing?
[4:31] You can set up very quickly.
[4:33] And if you don't want to do, you know, in-depth matching and all that stuff, it's very good
[4:39] to go.
[4:40] But if you want to tweak color separately, I mean, in this diffuse lighting, we have
[4:45] light direction also, but we also have color of this car.
[4:48] I mean the red color.
[4:50] So if you just want to affect the color, so what you have to do, you don't have, you don't
[4:54] have any, any control.
[4:56] So in CG, in, in, in general, in comping in general, you need more control as much as
[5:01] you can.
[5:02] So you need control on every passes inside your comp workflow.
[5:06] What I mean by that, if I just add a grid and if I view it here, if I do this, as you
[5:14] can see, it's not properly effect.
[5:16] I'm just changing the, this thing, I'm changing the color of this red to this, but I'm also
[5:23] affecting the light, light direction.
[5:25] As you can see, but I don't, I want to separate the app.
[5:28] I want to separate a light and the color.
[5:32] I want to separate them out.
[5:33] So this setup is, is not going to help us.
[5:36] We need to do some different math to get the, get the separation.
[5:41] So as you can see in this plus multiply, what I have here.


### Shader Rebuild (Plus, Multiply) [5:42]
**Transcript (timestamped):**
[5:45] So as I show you, we have this process called filter passes.
[5:49] As you can see, we have this filter passes.
[5:51] So there, there is a big advantage of using them, using them.
[5:54] What is the filter passes?
[5:55] Basically it's called raw color pass.
[5:57] We are using the 3D software.
[5:59] We are basically applying in any image texture to a material and then that material we apply
[6:03] on object.
[6:04] So that texture is coming.
[6:06] It's like this.
[6:07] So we call a diffuse color in red chip.
[6:10] It's called diffuse filter.
[6:12] So it's the same thing, diffuse filter.
[6:14] I mean filter or color, it's the same thing.
[6:15] So it's a diffuse color.
[6:18] You can also call.
[6:19] So we have this diffuse filter and in, in this one, we only see the color.
[6:23] There is no shadow.
[6:24] There is no light, nothing, only the color information and the texture.
[6:28] See, I use this Ferrari logo.
[6:29] That's why I can only see this logo, nothing else, no specular, nothing, only the color.
[6:35] We have this diffuse lighting.
[6:37] If I view this, so this contain only the light direction, only the lighting.
[6:40] As you can see with, there is no color here.
[6:43] Only the light, you can see the shadow here and the light here, nothing as you know, specular,
[6:47] nothing, only the raw, diffuse lighting.
[6:50] So if we combine these two together, what we get?
[6:53] We will get diffuse lighting just like we are using here.
[6:57] So this is the combined pass and this is the separate, separate two things and we are combining
[7:02] here with multiply.
[7:03] So that's why we are using here multiply to combine all these together.
[7:07] So now we are separate.
[7:08] We have separate options here.
[7:09] As you can see this thing, this thing, we are combining here.
[7:12] If I add one grades, so we can control each, each pass individually.
[7:16] As you can see, we have more control here.
[7:19] Change as you can see now, technically I'm only adjusting the light.
[7:23] The car color is remaining the same as you can see and it's doing proper job.
[7:28] So if I add a warm color, maybe cool color, so as you can see it's properly behaving.
[7:34] So and same here, if I want to change the car color itself, so let's see if I add a
[7:41] U shift just to show you.
[7:44] As you can see, I changed the car color, but the light, it remains same.
[7:48] As you can see, I only change the car color from red to green.
[7:52] So that is the advantage of using a raw passes.
[7:55] Robases contain only the light.
[7:57] There is no color information, there is no texture information.
[8:00] So that is the idea of using this Robases.
[8:03] So in the red ship, it's called raw.
[8:05] Some other renders, it may call different, but you just need to know when to use and
[8:10] where to use these things.
[8:11] If you see something like this, you have to know this is a raw pass.
[8:14] Okay, the similar stuff here, we have a GI raw and if you come here, just like in the
[8:22] diffuse, we contain the light direction, light and the color.
[8:26] So in the same, the GI, we contain the bounce light and we contain the color.
[8:30] So what does that mean?
[8:31] We have to use a diffuse filter again and the GI raw, we have to multiply.
[8:36] Then we get this, what we have here in the GI.
[8:40] See the GI and this combined GI, same because we have GI raw.
[8:44] This contains only the bounce light, no color.
[8:46] So as you can see in the car, we have no color, but in the ground, we have because it's a
[8:49] bounce light.
[8:50] And here we are combining, we are getting exactly the same result and then we are plus.
[8:54] Make sure you always have to plus every pass in the end.
[8:57] As you can see in the end merge, I'm plus everything.
[9:00] Yeah, see, I think I forgot to plus this thing.
[9:04] So make sure you do a plus here and plus for here.
[9:10] So it's technically and mathematically correct to do a plus operation.
[9:14] Don't do any other operation.
[9:16] The similar stuff here, the reflection filter.
[9:18] So it's the same, just a color.
[9:19] There is no reflection and we have reflection raw, reflection raw.
[9:23] So as you can see, it's only contained the reflection and if I combine them together,
[9:26] you can see the reflection here and the color from here.
[9:29] Now you can see all this and then we are merging here.
[9:32] Okay.
[9:33] So we have a reflection.
[9:34] So the reflection is this reflection filter.
[9:36] We have a reflection raw.
[9:38] We are combining them together.
[9:39] Not going to give you a big effect.
[9:41] As you can see, if I'm view from here and your reflection, so it's not, it's not the
[9:47] big thing.
[9:48] As you can see, if I view from this reflection raw and the reflection filter, I mean, the
[9:53] final one, as you can see, it's very subtle change, but this is mathematically correct.
[9:57] You have to do this multiply thing and then we can merge it here.
[10:02] And in the end, as you can see, I have this specular thing, but I don't have anything.
[10:08] I just have the specular lighting.
[10:10] So in the next one, we will see what to do with this specular thing.
[10:13] We don't have a specular raw specular thing.
[10:17] So I what I did, I just directly merge this and if I could view from this to beauty, they
[10:22] are matching one to one again.
[10:24] This is second method of shader rebuild.
[10:26] So in this one, you have more control on the color side of the object and the light side
[10:31] of the object.
[10:32] As you can see, we have you have separate control for each of them.
[10:36] Okay, now the last one.


### Shader Rebuild (Plus, Divide, Multiply) [10:38]
**Transcript (timestamped):**
[10:38] So this one we are using just like in the end, we are using plus, but we are also using
[10:42] the divide and multiply.
[10:43] So why we are using this one?
[10:45] Let's see.
[10:46] And sometimes you don't have these things, what you call, see, if I view it here, like
[10:53] sometimes you don't have diffuse lighting raw.
[10:56] In this one, I have this diffuse filter.
[10:58] And in this one, we have a diffuse lighting, but, but I need raw process.
[11:02] So in some renders, you don't have option that.
[11:05] So, or maybe you don't get it from the lighting.
[11:07] So this is the raw lighting.
[11:09] If you don't have access, you can make it.
[11:11] If you have a certain passes, just like you need a diffuse color and you need a light
[11:16] diffuse lighting.
[11:17] So we just need to do a divide.
[11:19] And this is our diffuse lighting raw.
[11:22] So then we are doing divide and then we are doing a multiply.
[11:27] And for add a dot, so here we have a diffuse lighting only.
[11:31] And here we have a diffuse color, like diffuse filter.
[11:34] We are multiplying, we are getting diffuse lighting again.
[11:38] So as you can see from here to here, it's the same.
[11:40] Just like I said, we have here and if I do these things here, so just like we have diffuse
[11:47] lighting raw, we can change the light here.
[11:51] Tee-ee-tee-lee.
[11:52] So in this divide multiply thing, we are basically recreating the pass that we need.
[11:58] So we are recreating the raw passes basically.
[12:01] So that is the whole idea of using divide and multiply thing.
[12:04] So here again, GI and diffuse filter.
[12:07] So if I divide them, we get GI raw.
[12:10] And then using this GI raw and this diffuse color or diffuse filter, we are just multiplying,
[12:17] we're getting diffuse GI, proper GI as you can see.
[12:22] But we break this to get a GI raw and then we are placing this and so we get GI raw and
[12:29] the diffuse filter, we are multiplying them to get the GI pass.
[12:33] So and then we are just placing them.
[12:36] So in the end, if I show you here, in the end, if I add a dot here and add a dot here.
[12:44] So here what you have, we have a GI and here what we have, we have a diffuse lighting and
[12:49] we just pressing just like in the top, we have a GI and you have diffuse lighting.
[12:55] We are just pressing here.
[12:57] We break these things a lot to get more control basically.
[13:01] So here we have a dot here.
[13:03] So here we have a GI raw.
[13:06] So here we have lighting raw and here we have a diffuse lighting and here we have a GI
[13:11] raw and here we have the GI only.
[13:14] So we are breaking things so we can do a correction here, here and then here you can do separating.
[13:20] So that is the advantage.
[13:21] So that is the whole idea of using divide multiply.
[13:24] Similarly here also reflection and the reflection filter, but we need reflection raw.
[13:30] So we are doing divide.
[13:31] So we get only the reflection without color and here is the color.
[13:35] So we just multiply.
[13:36] So we added a color back.
[13:39] So if you don't have that drop passage, you can create inside new.
[13:42] If you have a certain passes just like I have here, so reflection, so reflection, reflection
[13:48] filter, just do a divide and then multiply.
[13:52] Here is not that much effective, but I'm just, I just want to show you the workflow and here
[13:57] is the, here is the thing, the specular lighting.
[14:01] I'm using the diffuse lighting here to do a from operation to remove this color in this
[14:08] specular and then I'm doing a plus.
[14:11] So I get what I have here to here.
[14:14] So I have separate control over here.
[14:16] So if I, we are there only specular, we have a color here.
[14:21] I think if I do this, let me check.
[14:23] I don't know.
[14:24] I'm just checking.
[14:25] Yes.
[14:26] Using a diffuse filter and doing a from and doing this.
[14:29] Yeah.
[14:30] See this thing also working.
[14:31] I don't know if this is correct or not, but I just want to show you the math.
[14:34] So let's see if I, let's see if this is working or not.
[14:40] I don't know about this specular thing because I don't have that specular raw or specular
[14:45] filter.
[14:46] So I'm just trying with this thing.
[14:48] So let's go here final and if I change the hue, so the color of this car should change,
[14:53] but, but not the specular.
[14:57] Yeah.
[14:58] As you can see, it's working.
[15:00] So if I zoom in, you can see the specular is same.
[15:04] Only the car color is changing.
[15:06] So I think it's working.
[15:08] So if I change this thing to diffuse lighting, yeah, I think this is much better.
[15:14] I think diffuse lighting is giving us proper result.
[15:17] I guess.
[15:18] Yeah.
[15:19] I'm only changing the hue.
[15:22] I'm not doing anything extra crazy thing.
[15:25] So we separate this thing and this thing.
[15:28] And if I add a grade here, yeah, see this thing is break now because need to off this
[15:36] because we are using from.
[15:37] So we have some negative value as you can see.
[15:41] So if I leave it here and yeah, this thing is not this thing is not going to work because
[15:48] we need a proper passes, but I just want to show you.
[15:51] So we can remove this thing.
[15:53] We can just leave it like this.
[15:54] We need a specular direct specular indirect or we need a specular like specular filter
[16:01] like this.
[16:02] We have a reflection.
[16:03] So we can use that in the end.
[16:04] We are passing everything.
[16:05] And as you can see, this thing and this thing is matching.
[16:09] So this is the this is the way you can do your CG rebuild.


### Overview [16:13]
**Transcript (timestamped):**
[16:13] It's all about getting more control.
[16:15] So this thing you have very basic control over your all over your AOVs and this thing
[16:20] have more control as you can see.
[16:22] But the third one is have a lot more control.
[16:25] So you basically have a lot more flexibility when you are matching or when you are rebuilding
[16:30] your shader.
[16:31] But the question comes in the mind why we are rebuilding the shader why we are not just


### Why Shader Rebuild [16:32]
**Transcript (timestamped):**
[16:37] using this beauty layer on our plate directly just like I have here.
[16:40] So as you can see it's not going to match.
[16:42] So you may think let's add a grader and we can try to match like this.
[16:46] But it's it's very hard to do that because we need to affect all individual passes separately
[16:53] just like the specular and the color and the GI and all that stuff.
[16:57] Another question comes in your mind then why we are not doing this all these things inside
[17:01] 3D software while we are rendering and if you get any correction then you can do certain
[17:06] changes in the 3D render itself.
[17:09] It's totally doable.
[17:11] We can do that.
[17:12] But the thing is if you do any small changes like if I reduce some specular if I reduce
[17:18] this green color if I shift this green color a little bit we have to render everything
[17:23] again full frame.
[17:25] So that will cost a lot of time and a lot of computer power and it's not it's not it's
[17:31] not a very good idea to you know do any small changes and render entire thing again in in
[17:36] your 3D render it will take a lot of time.
[17:38] So that's why we are doing this easy rebuild so you can you know on the fly you can do
[17:43] any changes that we want just like if I do any changes here it will affect in the end
[17:48] pipe.
[17:49] So that is the idea as you can see.
[17:51] So this change if I want to do in a 3D package I can do easily there is no question about
[17:56] that but I have to render everything again and it will take a same amount of time it
[18:01] will take a lot of time so it's not it's not practical at all to do this type of small
[18:06] changes in in your 3D software.
[18:10] So it's good to do in Nuke and best way to do in Nuke just rebuild your shader like this
[18:14] and do your comp after that.
[18:16] This is the one example if I want to show you the I want to show you this another so


### CG City Scene Shader Rebuild Flow [18:18]
**Transcript (timestamped):**
[18:20] this is this is the scene which I work in my past tutorial if you have not checked I
[18:25] will put a link so you can check that out.
[18:28] So as you can see in this one we have some numbers of passes as you can see here so but
[18:35] I will I want to show you something so so if I come here so I build entire shader here
[18:40] same as we have but in this one we have to check what passes we have so we have diffuse
[18:45] direct diffuse indirect we have indirect I think this one is specular or something and
[18:52] we have this one is reflection or something I don't know it's called only indirect we
[18:57] have specular direct specular indirect and we have shadow matte so ignore the shadow
[19:01] matte I just turn off just view it from here and if I check from beauty as you can see
[19:06] the it's not matching some passes are missing so in that case what you can do you can do
[19:11] one trick I already did that you can plus every passes as you can see I had a rainbow
[19:16] but you have to connect it from top only okay because in the below I added a correction
[19:23] so just seem to connect all these things and still it will not match from here to here
[19:28] so what you have to do you can do from operation to get what is the left behind I mean what
[19:34] is the difference between this one and this one so it will show me this is the missing
[19:39] passes that we need and it's not in the CG rebuild it is there in the beauty but it's
[19:46] not in the CG rebuild we can do a from operation and then we can add entire thing plus if I
[19:53] do that then it will gonna match one to one as you can see now it's totally matching one
[19:59] to one with the beauty so this is a little small hack sometime it will give you some
[20:03] weird result so make sure you do it properly I mean try to avoid these things so if you
[20:09] don't have passes just look at the passes what you have but this is this is the proper
[20:14] workflow of doing a CG rebuild so and this is I just want to show you if you want to
[20:19] see the full breakdown tutorial of these things I already posted I will provide the link so


### Ferrari Comp look [20:25]
**Transcript (timestamped):**
[20:25] you can check that out and make sure you can download this one so we want to do a practice
[20:29] I have provided plate EXR and the ref so this is what I come as you can see and this is
[20:36] this is a slap comp and this is what I did so as you can see in my compound it's not
[20:41] it's not perfect so it's how it's our own mistakes so the first thing is stick the shadow shadow
[20:47] is not correct in the in this one shadow is long and soft and blue in my one the shadow
[20:54] is not that much long and not the soft and not even blue it's very hard and it's very
[21:01] look cut out and you can see so we have to do some changes and we have to you know make
[21:05] manual shadow because I think in the render I forgot to add context see we even don't
[21:12] have a contact shadow here so we have to take care all this thing in comp otherwise everything
[21:18] I have all the passes whatever you need to do a CG rebuild so from here to here so this
[21:24] is this is the way you can go and we also provided this length distortion also we can
[21:30] check that out entire script I hope you find this is useful I will share this to my patreon
[21:37] and it's very easy to build just just check the tutorial again if you are missing anything
[21:42] so it's very easy I provided all the passes because I know what passes I need to do to
[21:48] make a proper CG rebuild that's why I rendered this one myself so if you have any questions
[21:54] please let me know in the comment and we will see you in our next one have a great day


### Outro [21:55]


---

## Captured Frames

- [0:28] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_000.jpg — three rebuild trees
- [2:20] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_001.jpg — layer contactsheet redshift
- [2:50] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_002.jpg — layer list raw filter
- [3:50] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_003.jpg — plus only tree
- [4:15] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_004.jpg — plus only vs beauty
- [5:18] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_005.jpg — grade on diffuse lighting shifts both
- [6:20] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_006.jpg — diffuse filter view
- [6:42] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_007.jpg — diffuse lighting raw view
- [7:05] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_008.jpg — multiply tree
- [7:46] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_009.jpg — hue shift car colour
- [8:40] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_010.jpg — gi raw x diffuse filter
- [9:08] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_011.jpg — final plus merges
- [9:30] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_012.jpg — reflection filter x raw
- [10:22] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_013.jpg — plus multiply vs beauty
- [11:20] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_014.jpg — divide multiply tree
- [12:12] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_015.jpg — gi divide filter
- [13:12] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_016.jpg — broken out dots
- [14:10] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_017.jpg — specular from diffuse
- [15:40] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_018.jpg — negative values after grade
- [16:08] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_019.jpg — divide tree vs beauty
- [18:45] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_020.jpg — city scene passes
- [19:16] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_021.jpg — rainbow plus all raw
- [19:38] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_022.jpg — from leftover
- [19:58] tutorials/frames/how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh/frame_023.jpg — leftover matches

---

## Structured Notes

### Core Technique
Three levels of CG shader (beauty) rebuild from Redshift AOVs, each giving more control: **PLUS** (add the combined lighting passes), **PLUS_Multiplay** (lighting raw × filter/colour, then plus), and **PLUS_Divide_Multiplay** (rebuild the raw pass yourself with lighting ÷ colour, then × colour, then plus). The video also shows how to find and add back what the passes miss (sum all raw passes, `from` the beauty, add the leftover).

### Summary
On a Redshift Ferrari render the author builds three side-by-side rebuild trees (backdrops `PLUS`, `PLUS_Multiplay`, `PLUS_Divide_Multiplay`; spelling as on screen) and shows each matches the beauty pixel for pixel. Plus-only is quick but a grade on DiffuseLighting changes light and car colour together. Multiplying DiffuseLightingRaw (light only, white car) by DiffuseFilter (colour/texture only) separates them, so a `HueShift` on the filter recolours the car without touching the light, and a `Grade` on the raw changes only the light. When a renderer gives no raw pass, divide the lighting pass by the filter to make one. Specular had no filter pass. An experimental `from` against DiffuseLighting gave negative values under a grade, so the author called it "not going to work". The final section, a city scene, shows the practical side: per-pass masked grades (luminance `Keyer`, Object_ID AOV) and a leftover fix: plus every raw pass, take that `from` the beauty to see what is missing, and plus the difference so the rebuild matches 1:1. The author warns to avoid relying on it. Rationale: matching CG to a plate needs per-component control, and re-rendering for every small change is too slow.

### Key Steps
1. Overview: three rebuild trees side by side. On screen: `PLUS_Divide_Multiplay` backdrop and its tree [frame_000].
2. Check the AOVs with a layer contact sheet. Redshift layers: rgba, DiffuseLighting, SpecularLighting, RefractionsFilter, Refractions, ReflectionsFilter, Reflections, DiffuseFilter, GI, RefractionsRaw, ReflectionsRaw, GIRaw, DiffuseLightingRaw, AO, Depth, N, P, PuzzleMatte…PuzzleMatte_4, Shadows [frame_001, frame_002].
3. **PLUS tree**: Shuffle the combined passes (GI, DiffuseLighting, Reflections, SpecularLighting, Refractions) and chain `Merge (plus)`. Always plus, never screen [frame_003, frame_004].
4. The plus-only limit: a `Grade` on DiffuseLighting changes the car colour and the light together (red goes dark/desaturated) [frame_005].
5. **PLUS_Multiplay**: DiffuseFilter = surface colour/texture only, no light or shadow (the ground plate shows in it) [frame_006]. DiffuseLightingRaw = light and shadow only, car white [frame_007].
6. `Merge (multiply)` DiffuseLightingRaw × DiffuseFilter (bbox union) gives DiffuseLighting again [frame_006, frame_008].
7. Separate control: `HueShift` on DiffuseFilter turns the car green while lighting and shadows stay the same [frame_009].
8. Same for GI: GIRaw × DiffuseFilter = GI, then plus. Every branch ends in a plus into the trunk [frame_010, frame_011].
9. Reflections: ReflectionsRaw × ReflectionsFilter = Reflections (subtle on this car, but "mathematically correct") [frame_012].
10. SpecularLighting has no filter/raw, so it is plussed as is. The PLUS_Multiplay result matches the beauty 1:1 [frame_013].
11. **PLUS_Divide_Multiplay** (when the renderer gives no raw pass): `Merge (divide)` DiffuseLighting ÷ DiffuseFilter = a reconstructed lighting raw, then `Merge (multiply)` by DiffuseFilter again [frame_014].
12. Same for GI ÷ DiffuseFilter and for Reflections ÷ ReflectionsFilter; dots break the tree so each raw and each colour can be graded separately [frame_015, frame_016].
13. Experiment: `Merge (from)` DiffuseLighting against SpecularLighting to strip colour from the specular, then plus [frame_017]. A Grade there pushes the result negative, so the author drops it ("this thing is not going to work… we need proper passes") [frame_018].
14. The PLUS_Divide_Multiplay result matches the beauty [frame_019].
15. Practical city scene: per-pass correction stack on `diffuse_direct`: `Keyer (luminance key)` as a mask for a Grade, `Shuffle` of `Object_ID_AOV` → `HSVTool` (alpha) → `Merge (mask)` → `FilterErode` (alpha) as masks for further Grades/Saturation [frame_020].
16. Leftover fix: the passes don't add up to the beauty (some missing). Plus **all raw passes from the top, before any correction** (the "rainbow" of wires) [frame_021].
17. `Merge (from)` that sum against the beauty gives the leftover (here small specks) [frame_022].
18. Plus the leftover into the corrected rebuild; it now matches the beauty 1:1. The author warns it "sometime will give you some weird result… try to avoid" and render the right passes instead [frame_023].

### Nodes / Tools / Settings
- Redshift AOVs: DiffuseLighting, DiffuseLightingRaw, DiffuseFilter, GI, GIRaw, Reflections, ReflectionsRaw, ReflectionsFilter, Refractions, RefractionsRaw, RefractionsFilter, SpecularLighting, AO, Depth, N, P, PuzzleMatte(_1…_4), Shadows [frame_001, frame_002]
- `Shuffle` per pass; `Merge2` operations used: `plus`, `multiply` (bbox union), `divide`, `from`, `mask` [frame_003–frame_020]
- Per-pass edits: `Grade` [frame_005, frame_018], `HueShift` [frame_009], `Keyer` (luminance key), `HSVTool`, `FilterErode`, `Saturation` as masked corrections [frame_020]
- Backdrop names on screen: `PLUS`, `PLUS_Multiplay`, `PLUS_Divide_Multiplay` [frame_000, frame_004, frame_013, frame_019]
- Viewer in `sRGB (ACES)` (ACES colour management) [frame_003]

### Difficulty
Intermediate

### Foundry App & Version
NukeX (title bar). Version not shown. Viewer process sRGB (ACES).

### Tags
compositing, aovs, merge, channels, grading, intermediate

---

## Related Tutorials
- NUKE 02 / NUKE 03 -- How to Rebuild a Beauty Pass (`nuke-02----how-to-rebuild-a-beauty-pass.md`, `nuke-03----how-to-rebuild-a-beauty-pass-02.md`): the beginner break-out and plus–minus methods; this video explains why plus (not over) and adds the multiply/divide levels.
- Elevate Your Renders in Post (`elevate-your-renders-in-post-nuke-compositing-full-workshop.md`): the same plus-multiply idea with Blender/Cycles naming ((direct + indirect) × color); its author credits VFX Showdown.
- Intro to Deep Compositing (`intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-.md`): same author; a CG rebuild per layer before turning each layer deep.
- How to use NUKE to Composite Blender Renders (`how-to-use-nuke-to-composite-blender-renders.md`): shares `aovs`, per-component grading.
