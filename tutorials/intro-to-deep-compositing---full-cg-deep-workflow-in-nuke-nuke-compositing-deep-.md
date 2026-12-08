---
title: Intro to Deep Compositing - Full CG Deep Workflow in Nuke #nuke #compositing #deep #houdini
source: YouTube
url: https://www.youtube.com/watch?v=n04QrSqhTZo
author: VFX SHOWDOWN
ingested: 2026-12-08
app: "NukeX"
version: "not specified"
tags: [compositing, deep-compositing, aovs, merge, defocus, volumetrics, advanced]
extraction_status: complete
frames_dir: tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/
frame_count: 22
frame_status: complete
uncertainty_frames: []
grounding: key-steps-anchored (22/22 steps, 2026-12-08)
frame_selection: explicit-timestamps (supplied to select_frames.py; NOT evidence that the frames were read -- see `grounding:`)
---

# Intro to Deep Compositing - Full CG Deep Workflow in Nuke #nuke #compositing #deep #houdini

**Source:** [YouTube](https://www.youtube.com/watch?v=n04QrSqhTZo)
**Author:** VFX SHOWDOWN
**Duration:** 45m8s | 10 section(s)

---

## Raw Data (for Claude Code extraction)

Frames captured — see "Captured Frames" section below.


### Intro [0:00]
**Transcript (timestamped):**
[0:00] Intro, Hello Everyone, Welcome back to a channel.
[0:10] And today's video I'm going to show you this fully CG deep compiliting tutorial.
[0:15] So this is the third part of this tutorial series.
[0:18] In the previous one, I show you the basic comp structure in deep.
[0:21] And some of the merge technique and how how we are handing the deep pipe in a basic way.
[0:26] So today I have a full CG shot with deep so as you can see I will quickly play and show
[0:31] you so this is the final output what I did one of my friend actually made this entire
[0:35] shot he is a mid FX artist in a mill so he made this entire scene and it's not very high
[0:43] quality render but it's get the job done as you can see the simulation looks very nice
[0:48] and he also added this chip and this is the sky and I did overall this shot look dev.
[0:56] The result is as you can see here so we will see how we can merge all these layers so we
[1:02] have many layers and in deep we will see how we are merging and how we are doing a shot
[1:09] look dev in a deep how to you know and the main thing is what is the advantage of using
[1:15] deep in this kind of shots and if you pay attention I also added some birds here so
[1:21] this is also a CG bird he give me so it's looking very nice in the background so let's
[1:27] quickly see so as you can see this is the entire script for this shot but we are not


### Slap Comp & Deep Layers [1:29]
**Transcript (timestamped):**
[1:33] going to look at this one now I will quickly show you this small script so what we call
[1:38] the slap comp so as you can see in this one I have every passes as you can see how many
[1:43] layers we have 1 2 3 4 5 6 7 8 9 9 layers we have and we also have this sky setup here
[1:52] so this is the exactly same sky what he use in his render so he is 16k I don't know why
[1:57] but he use this one so I ask him to give me this 16k render 16k sky also the match move
[2:03] camera the render camera which he use the sky setup is very simple just adding this
[2:09] one to the very big sphere and we rendering through scanner render so as you can see we
[2:15] have a camera and it's properly you know rendering the HDR so as you can see so this is the sky
[2:24] this is the sky setup here it's very simple very basic and here as you can see just like
[2:29] in my previous deep series I show you we are getting 2 passes like this is the one EXR
[2:36] with all the multi layers multi passes and this is the deep only so this contain only
[2:41] deep but I think in this one as you can see it's only contain the deep pass and nothing
[2:45] is there so we are merging this using deep recolor so similarly we are merging we are
[2:52] combining deep and 2d EXR 2d normal multi pass EXR and now it's becoming a deep deep
[2:59] pipe so now basically just merging all this passes together and as you can see they are
[3:04] properly merging as you can see there is no issue they are properly merging together
[3:09] because we have a proper deep setup here and as you can see these flashes here and as
[3:15] you can see we have this stone and this is a full stone what I mean by that we don't
[3:19] have a stencil here so we have a full stone here so if I merge here as you can see because
[3:25] we have a deep properly going inside the water turn this thing off as you can see yeah this
[3:31] one as you can see so this back layer is going back as you can see and the rock is coming
[3:35] on top as you can see this back layer is going backside this one also so this is the advantage
[3:41] of deep and we have a full rock here and if I show you as you can see step by step so
[3:48] we have many layers here for this one also for this splashes for the boat also and we
[3:54] have this white water as you can see if I show you see we have very nice white water and
[4:00] finally we have this small birds as you can see this is also deep but we are not using
[4:06] this this deep pass here because it's not it's not required to do to use this deep pass
[4:11] so I mean only using this EXR your deep to image and then emerging on a plate so this
[4:16] is the raw CG as you can see so this is coming from lighting itself so this is the render
[4:23] itself with the sky and just for just to show you as you can see we have all we have this
[4:30] range so if I expose this down so as you can see how much I did so minus three negative
[4:36] three stop so we have this kind of look as you can see very dark so this is what I did
[4:42] just because I want to see the range and what kind of look I can go for this shot so as you
[4:47] can see because in the because this is HDR we have very nice sun here so I thought let's
[4:53] make this you know golden hour look so that's why in the final as you can see if I show
[5:00] you this one first of all so this and in the final output so as you can see so this is
[5:08] the look I I I decide to go before going this this kind of look I collect some references


### References [5:12]
**Transcript (timestamped):**
[5:16] so as you can see I have a bunch of references here so if I can show you as you can see so
[5:21] this type of references I have this golden golden hour you know ship and the ocean I
[5:25] search it so I came up a lot of good references as you can see so so in this one we can see
[5:31] the water see how reflective water is and you know see the bird silhouetted so and as
[5:38] you can also see the boat so in this one it's completely you know different kind of location
[5:45] different kind of time and everything and as you can see in this one we have this you
[5:49] know God Ray this coming through the cloud and as you can see the ocean specs and as
[5:54] you can see it's very it's it's looking very good so as you can see this is under seen
[5:59] but in this one we don't have anything but we can see this big lens flare you can see
[6:03] that in the red one you can see and here you can see big see that big lens flare but I
[6:09] see the specs and the light how things are going see the heads in the background in here
[6:14] also see the God Ray because of the clouds we can see a little bit here and in this short
[6:20] as you can see we have this this kind of you know lens effect we're getting and the specs
[6:25] as you can see so I decide to add a similar kind of stuff and in this one you can see
[6:29] the ocean and you know overall though we can see the overall exposure so as you can see
[6:35] in this shot you can see the exposure so see this is getting very silhouetted because it's
[6:39] very bright so the camera can't you know expose both things together so the camera has to
[6:44] expose one thing that's why the boat is getting very dark so I collected some references just
[6:51] to you know get the idea what kind of look I have to go for it okay coming back to the


### Comp Script Walkthrough [6:55]
**Transcript (timestamped):**
[6:56] comp so as you can see I have this script here so I will I will tell you what I did for this
[7:03] entire script and I will also give you this render passes I mean the full this deep passes
[7:09] but I'm not gonna give you the full range I mean it's very big to 10 frame I will give
[7:14] you some hundred or fifty frame maybe so you can build your own comp and you can see all
[7:18] the passes and how you can manage to get get your own look okay so let's go from the top
[7:24] as you can see I have this sky set up here and I'm doing some correction on the sky and
[7:29] I will show you so I have a precomp here so this is my final sky if I show you this one
[7:34] of this all these things so this is the sky and I did this correction to get this kind
[7:39] of look and I also added some exponential glow here just a little bit to get this proper
[7:46] exposure what I have in my mind and as you can see here if I zoom in a bit okay so as
[7:51] you can see in the right side I have this sky and in the left side I have a match more
[7:56] camera so the pipe is going all the way to down here so you can you can make your own
[8:01] feel but this is this is how I do so as you can see on the top I have a few backdrops
[8:07] so this is the far ocean and this is the mid ocean and this is the near ocean the near
[8:12] to camera and then I have a ship then I have a rock so think about in a depth I have a
[8:18] video also how to comb you know proper in a depth way so because the ocean is very far
[8:24] away so that's why it's coming the first one because we have a ocean inner breakable
[8:30] layer so this is the far one this is a very close one so stuff like that as you can see
[8:35] this one also that's why I always view your layer in a depth way first I'm merging this
[8:40] back ocean the ocean and then this mid one and this close one so we have a three ocean
[8:45] layer and then I'm merging the ship and then this rock so that's how I set up the script
[8:52] so you can see this far ocean mid ocean and this near ocean I mean this near to camera
[9:00] and then we have a ship and the main hero rock if you have a CG you have to do a CG
[9:05] rebuild because this is the ocean thing so we have very few passages here so but I did
[9:10] the CG rebuild as you can see and this one reflect contain these things and this all
[9:14] the refract contain this thing I merged all these together and I get exactly same beauty
[9:20] and I also did this on pre-mult and here is merging and did some correction and all that
[9:25] stuff here and then copying the original alpha doing a pre-mult doing a pre-comp here and
[9:32] then I'm using a deep recolor to add a deep pass to make your make this a deep deep pipe
[9:38] now so the same thing I'm doing for this this part also so this is a I think this is a white
[9:43] water ship white water so again as you can see the shader rebuild here here and then I'm
[9:48] doing deep recolor and then combining with deep as you can see now they are properly integrating
[9:54] here it will not look here but in the end it will look very good so the similar setup is here
[10:00] emerging some extra passes here some normal pass and all that and you also have a crypto but what
[10:06] I did here I added a to remove note remove the crypto from this pipe and if I need a crypto I
[10:10] can pick it from here basically add a dot and I can use crypto matter but in this CG rebuild I
[10:17] don't need anything so again do a CG rebuild do your correction and add your deep to recolor I
[10:23] mean deep recolor and add your deep pipe and merge everything in deep so as you can see this one
[10:27] again this ocean part emerging in a deep similarly this one this front one also emerging in a deep
[10:33] as you can see on this see this one so this part I break it so as you can see this near ocean have
[10:40] a two layers this ocean again CG rebuild and doing a precom and deep recolor and again he
[10:48] give you also give me some this internal passes so I just did a deep merge as you can see we can
[10:54] see a little bit as you can see and here we have this white water as you can see so again
[11:00] CG rebuild this entire thing as you can see and doing copy alpha and then primal ten this thing
[11:09] and deep recolor okay so I'm merging this separately and then this entire thing merging you
[11:15] know main pipe where we have the ocean layer and this ocean layer and everything is merging on
[11:21] this constant so as you can see I have this black constant and I use this deep from image to make
[11:28] this constant in a deep so now the constant in a deep and the value is I put it way higher so so
[11:34] this will be my background so it's empty but I have to you so if you are managing proper B
[11:39] pipe so we have to do this so now ocean is coming in a pipe and the background we don't have anything
[11:45] but we are merging so we can only see the ocean nothing is there with the proper alpha as you
[11:49] can see now after that same set of shader rebuild do your color matching and all that deep recolor
[11:56] and deep merge in this one as you can see we have a full ship as you can see even ship is
[12:03] inside the water that part we still have that but when we merging it's properly merging inside
[12:08] water as you can see and it's properly hold out and everything and again for the rock also as
[12:14] you can see we have a full water here again we did a CG rebuild here okay you can check that and I
[12:20] think he also give me some you know falling rock dust smoke layer so I also merge it in a deep so
[12:28] with a rock also as you can see this is it is a rock I use and if I show you the original one so
[12:34] this is really dark I did some correction based on the short look so that's why it looked like very
[12:39] desaturated look but it will look good in the end so deep recolor merging this thing so as you can
[12:45] see the smoke layer is merging here and then this rock is merging on a ocean as you can see it's
[12:53] going properly merging in a in a correct position as you can see we have a full rock I told him to
[12:59] render full rock and everything just to you know show you the advantage so as you can see it's going
[13:04] inside properly so till here everything is deep everything is merging properly and then I did some
[13:10] correction here so I will show you what I did here so this is the head and atmosphere we have here
[13:16] and this is the overall CC tab where I did the short look so if I view here we have this haze and
[13:23] as you can see and for the haze what I use I use a depth pass so if I show you I have a depth pass
[13:30] here we can also use deep but I use deep in a you know for different kind of tasks I will show
[13:36] you what where I use deep so I use this node deep to slice I will you can find this tool in the
[13:42] project file also okay I will provide the project file so you can see the node so we can get this
[13:47] deep I did some you know normalization and for the haze so if you watch my tutorial I have a video
[13:54] about how to add depth haze in your scene so in that one I told you how to do many methods but in
[14:00] this one I use this blur one I use I blur the actual environment and then I key mix it here very
[14:07] less amount as you can see so we have a proper depth using this mask input so this is a mask I have
[14:13] and again I'm using this depth input to convert this from deep to image this is necessary because
[14:20] I'm using a deep here and why I'm using I will tell you because of this deep focus okay so I have
[14:28] to merge this in a deep deep merge and in this backdrop I did that overall short look down
[14:35] just like I show you here in the top I merge everything and I did expose down okay so I can see
[14:41] we have a sun here so it will you know golden hour look I can go with that in this backdrop in the
[14:47] overall CC exactly did the same thing I first of all I have this exposure as you can see minus one
[14:54] so as you can see in this if I view this primalt I have this look and I have this black match here
[15:00] also but if I on this thing you get this look so if I disable this everything so this is the before
[15:09] this is the after this is the overall grade and I did a remove and then here is the de-focus setup
[15:15] so what I did I use this deep input from here so I did deep recolor because we did color grading
[15:21] in a deep in a 2D way here everything so I'm adding a and then I'm using this a PXF de-focus
[15:29] when you're de-focusing using deep we don't have many options you can use this node or if you have
[15:34] that PG bokeh you can use that one but I think in the nuke we have this bokeh if I show you not
[15:43] this one in the nuke 14 I think we have that PG bokeh built in so you can use that but that one is
[15:49] very slow very slow so you can use this one this one is faster and it's give you better result now
[15:54] because it's have very very nice feature I will provide you link so you can watch the
[15:59] tutorial about this it's very good and I use this one Compositing Pro is sharing this kernel so I
[16:04] use this kernel to get the bokeh but as you can see if I go to the lens simulation the focal length
[16:11] for this shot is 24 millimeter and the f-stop is very high so you you're not gonna see any you know
[16:17] de-focus it's very less it's very sharp because it's CG so we have to do a little bit of de-focusing
[16:23] so I did a little bit of de-focus to you know just to make this thing very soft so otherwise it will
[16:29] look very CG as you can see the render sample is not that much so it's not very high quality render
[16:36] first of all so we have to manage something so that's why I did a little bit this thing so everything
[16:41] will go into blend as you can see so we're not gonna see this less sample render you will see this
[16:49] if I own this one you will see this nicer looking specs okay after that what I did I did a little
[16:55] light wrap as you can see and then I did a pre-comp so make sure you always do a pre-comp as you can
[17:00] see I have done a pre-comp here and where it need to be I did a pre-comp as you can see everywhere
[17:06] I did a pre-comp for the heavy layers as you can see the ocean layers and all that here but for the
[17:10] rock on the for the ship I didn't because it's not that much heavy I can my machine can handle but I
[17:17] what I'm being lazy so I thought let's let's run it like that but make sure you always do a pre-comp
[17:23] before you rendering for you rendering in your final shot so as you can see here I did a pre-comp
[17:28] for this shot so if I play this one so now this is the look in this one and if I merge this directly
[17:34] the background as you can see we have this background what we did and now it's merging like this so
[17:39] if I view this one now okay and the slap comp slap comp with exposed down version as you can see we
[17:47] came up from here to here as you can see in this one in this slap comp as you can see we have this
[17:54] wrong son and that's why I added a proper specs reflection as you can see just like if you check
[18:01] the references we have this thing the reflection so the specs is very you know looking very good
[18:09] so we have to do something like here so I did this in a comp because here we have so we have
[18:16] information but not too much as we can see so see we have a little bit here little bit here but we
[18:21] have to boost thing and we have to add manually so I did it in comp you can check the comp when I
[18:26] share the comp and also as you can see the photo ship this is the ship if I explore down if I
[18:31] expose up this is a ship we have for the ship I also did grading and doing some relighting also
[18:38] because we have a strong sun here it should catch some light so as you can see in the edges we get
[18:44] some highlighted area so I did a relight on the ship also but not for the rock I did a light wrap
[18:51] a bit here but I think it's too much you can reduce it but I left it like this because I will tell you
[18:57] why but as you can see this is the setup we have and as you can see also the sky is shifting in
[19:02] this slap comp we have sun right here but in the final we have sun here because I want to align this
[19:08] thing to this thing to this thing but here it's coming here so I just basically shifted to add here
[19:16] let's go to the flow so we came here so everything is merging here now everything is 2D as you can
[19:21] see with proper hazing and all if I turn off the hazing now you will see the difference so
[19:27] but for that I have to switch the pipe so I have to make this live then if I off this one now
[19:33] you will see see how big difference is with it without see it's not too much but it's give you
[19:40] the thing and here it's blending properly the sky the horizon horizon line as you can see
[19:47] and I did a subtle plaques if I show you it's very subtle it's very subtle but I did it so it
[19:55] will look good in the end it will not want to look here at all so I just turn off this one the 2D
[20:00] we will see later so then I added this bird so as you can see for the bird it's not that complicated
[20:07] I have this thing I have alpha so I'm just using alpha I don't need color because I just want a
[20:13] silhouetted bird that's it so the same thing I did a blur this thing expose this down so
[20:19] as you can see blurring creating adding a alpha and then basically masking so I have this a bird
[20:26] with that background color and they are I mean they are moving right then I did a blur because
[20:33] it's too sharp nothing is going to sharp and did a little bit grading then putting it over so
[20:39] we basically have this bird blending with the background very nicely okay and then we have this


### Lens Effects [20:45]
**Transcript (timestamped):**
[20:46] all the lens effects and all that stuff here so let's see one by one so in the first one I added
[20:51] a bit of glow if I view this one as you can see on the sun so here what I did I did a saturation key
[20:58] to key out highlighted areas like this and did a pre-mult here and added a glow as you can see for
[21:05] this only this part as you can see I did a glow and I reduced the saturation bit and also the in
[21:12] the multiply reduced the amount 0.4 and on top if I remove this one it's too strong so I reduce it
[21:17] that much because it's too strong here and here so I reduced it and now I did a second one in this
[21:24] one I blurred the environment and then I clamped this one because I don't want this very bright area
[21:31] so clamp that one graded that one and again multiply very less amount just putting it over
[21:37] so this one is doing overall hazing thing lifting everything as you can see if I just
[21:43] on this one as you can see it's everything lifting properly very nice way then I will come to this
[21:49] flare for that flare just like I can this input going to disconnect for the flare I use this one
[21:57] this is called spot flare but before using spot flare I have I have to see some references so as
[22:03] I said we can use this one but I use this like God rest because in this shot we have cloud and
[22:10] it's coming through the cloud so in my shot also we have that cloud thing here as you can see so I
[22:16] want to you know show it's coming from there something like that so I use this spot flare
[22:22] to get my look so if I if you use this spot flare now so the default it will look like this
[22:30] and I made look like this so we have to play around with the settings and you can reduce this
[22:37] shimmer to get what I have and I don't use the glow also so now I have this look as you can see
[22:44] without the glow and I use very less shimmer and get that look and you can use you know here
[22:51] gain gamma all that stuff and you can you have a position so you can animate this position
[22:56] so for the position what I did I use this reconstructed ready I will show you how I use
[23:01] how I use that one that I have to go on the top and as you can see I have this sphere here
[23:07] and in this one you can see the sun is here right so we need this position
[23:11] what I did I use this one axis here and I manually align this one so on the sun position as you can
[23:18] see so my son is here so I'll animate the axis there okay so then what I can do I can use re
[23:26] so 3d so I think it should yeah see this tool reconstruct it's very old but it's very good
[23:34] in sometimes so you can put your camera here so sorry we have to put a camera so
[23:41] connecting the actual camera match the camera and the axis
[23:47] and image itself it's not important but we can put it here okay so we put everything here
[23:52] so now all I have to do just create a keyframe that's it and as you can see based on the
[23:58] based on the camera animation and based on the axis position we are getting the keyframes and
[24:07] if I view this thing as you can see we're getting x y and x y z also so as you can see now it's
[24:15] based it's animated I show you the pre-con and if I play the pre-con you will see it's
[24:23] properly moving with this thing so what I did I just delete this one so what I did here I use
[24:30] this thing here in the bottom and I basically just copy paste that 2d animation in my flare I use I
[24:38] basically copy and paste this one here that's it and now I have this flare then I redo this amount
[24:44] and plus it over you can you don't have a lot but you can just over this thing but I did normal
[24:50] plus so as you can see if I just use my pre-con for the better performance I use that and we have
[24:58] this flare now let it load okay so as you can see though this is the without the spot flare and this
[25:04] is with spot flare so as you can see the difference it's a big difference so I put it that much amount
[25:09] and then I add a overall diffusion very subtle very less amount but I did very 0.5 and then I added
[25:18] a crop leaving some extra pixels and then I added this lens dot so this lens dot is coming from
[25:25] action wave effects I think they are giving this for free so you can check that out and I will try
[25:29] to add a link there so you can add so I use these two lens lens dot and the similar thing I did a
[25:36] reformat little bit of blurring removing the saturation I don't need the color so I removed that
[25:42] and then I did I same the background I blurred the background and multiply over
[25:49] so I get this proper lighting in the lens dot then I add a multiplier I redo the amount so
[25:55] as you can see this is the lens dot I have in the shot okay after that lens dot I did I added a
[26:02] chromatic aberration if I zoom in a bit you can see so here also so this is the chromatic aberration
[26:12] I added using this ap chroma if you have a new server toolkit then you have all the tools what I
[26:19] use here and also then I added a camera shake so this is also like if you have a server new server
[26:26] toolkit you also have this BM camera shake it's very good actually it's very good make sure you
[26:31] use that and then I use this new clean distortion I added a lens distortion in this shot as you can
[26:36] see so that much I need a lens distortion because in the CG everything very you know linear so I
[26:43] need that lens effect as you can see so I use this lens basically I do a redistort and I use this
[26:52] dominator to you know bend the image a bit to get this look and in the end I added I added a grain
[26:59] I use this luma picture luma grain so if I zoom in a bit you can see so blending everything very
[27:05] nicely see it's very good so I reduce the amount because there's too much in the beginning then
[27:13] I reduce the amount so now it's very acceptable I guess as you can see and then then the thing is I
[27:21] need to reframe the shot because this is a 1080p and he aligned it like this and I need some black
[27:30] bars here so if I remove I did crop and did a reformat okay so I have get a black bar on top
[27:40] and bottom but then I need to rebalance reposition the shot basically so I did a transform and as
[27:47] you can see I re-position the shot a bit so I put it I think more sky and less ground kind of thing
[27:57] so before this so sky is looking way too much so I did a little bit transform to you know fit the
[28:03] shot properly so as you can see that much I did then I basically render this thing so as you can see
[28:08] now this thing is matching but this thing is matching but I have another render in that one as you
[28:15] can see I added a 2d fog layers as you can see I show you different train as you can see some
[28:22] in a far away on this ship and some here nearby to this rock also and I use deep to to properly do
[28:30] a holdout and you know I will show you how I use that thing so if I zoom in a bit and go up I have


### 2D Fog layer holdout with Deep [28:36]
**Transcript (timestamped):**
[28:38] this 2d fog setup here first of all I have this setup this fog it's coming from action vfx so you
[28:45] have to purchase that thing so this is the fog layer as you can see here to get the luminance to
[28:51] get the alpha because it's wide alpha here we need this I desaturate this thing and I did a
[28:56] transformation by basically the mirror to get the proper angle because my ship is here so I want
[29:00] this area need to be very clean so that's fine and here I did a setup so as you can see I'm using
[29:08] a deep here we have this fully deep setup so we can properly do a holdout and everything so I will
[29:15] explain you this area a bit because it's very nice to you can you can do this in comp so as you can
[29:21] see we have a card here and in this card basically you know we just have this image and we are rendering
[29:27] through scanner render and we have this proper camera but the position is important where you want
[29:32] to you know merge this thing so if I take a deep merge normal deep merge and connect this
[29:39] to this deep we have so now I view this only without holdout just combine so we should see this thing
[29:54] I think it's there but it's on top yeah it's there if I expose down then you will see so it's there
[30:01] but it's very less amount okay what I did I basically did this thing and did a holdout
[30:11] so as you can see just remove this thing so as you can see now it's properly hold out in a deep
[30:18] so what I mean by that if I select the card and if I change the position of this card as you can see
[30:25] it's coming in front slowly slowly slowly and now it's coming very close to this rock object as you can see
[30:41] see it's like it's basically slicing and it's coming close to rock but as you can see the thing is
[30:48] thing is we have this very hard cut so we need to smooth that thing so I use this note called deep blur
[30:55] so if I on this so basically do a like smooth things up if I make this a back a bit then you
[31:04] will see what I mean so as you can see now now so as you can see now we have a properly you know
[31:13] depth wise slicing in here we have very less and properly in the Z depth we are getting this fall off
[31:18] so that's how I use for this ship as you can see increase the value decrease the value so you
[31:28] will see how it's slicing see so we are changing the deep value here basically so as you can see
[31:35] we are nicely going through the ship so I made it a hundred and then I did a holdout here okay
[31:44] but now if I remove now we have deep to image here and the same thing I did a color here for this
[31:50] thing and then we have this thing so the similar setup I use I saw I used twice for the far one
[31:57] and for the close one so the similar setup here if I show you so this is the close one and then I
[32:03] combine them together and I did a pre-comp but as you can see in this one and this one we have
[32:10] removed from the top and this one also so the reason I will tell you why if I just view this
[32:18] entire thing on the comp so you will see what is going to do so first of all the haze is added
[32:26] very nicely as you can see everywhere here also but for the sky is totally messed up as you can
[32:32] see is very blown out and you can see these lines and everything we don't need that we don't need
[32:39] a haze on the sky we just need haze on the ground level I mean the ocean level okay so we need haze
[32:45] on the y axis basically we don't need that much we can keep it that much haze only so we need to
[32:52] remove this thing so the here you can do two things one you can do basically do a roto and
[32:58] we can basically remove these things okay but we are using the deep so what I did I I used deep to
[33:04] cut the top area for the back for the back haze and for the front also so we have this nice
[33:12] alpha as you can see we don't need to do any roto anything like that so let me show you how I did
[33:17] this so as you can see we did this hold out and we have this top haze here and as you can see I have
[33:24] another scan line render with the with the card if I merge this card here you will understand what I
[33:33] did if I go to the 3d space so as you can see so this this card this straight this straight card is
[33:44] our element and this angle one is basically we are rendering rendering this one for the hold out
[33:52] purpose okay so with the same camera as you can see I'm rendering this one and I'm using this card
[33:59] to do a hold out as you can see again so if I do a hold out but but the thing is we need this
[34:07] deep blur without this it will do a hold out but it it's not smooth it's very sharp so I use this
[34:14] one to do the fading thing so I basically did a hold out using deep for the toy I remove the top
[34:21] one so the same thing the same setup for this close one also so I did hold out now as you can see the
[34:28] rock we have a mist in the close and we are far away and some is going behind also the rock
[34:35] very nice using deep so the same setup here apply as you can see so now the advantage is
[34:42] in the I have this 3d plane so I can do how I want so if I can increase here this plane so it
[34:50] will you know properly stenciling and it's very good to do this way so then I do the same thing
[34:56] then I merge this thing together now we have this look exactly matching with the precomp as you can
[35:01] see so that's how you can use a deep in your advantage and now as you can see we only have
[35:08] haze on the ground level as you can see only this part not the entire sky we don't want to
[35:13] change the sky exposure and all that stuff okay so that's how I added this thing and as you can
[35:19] see the pipes so I'm taking a deep from here all the way here making this angle so these are
[35:25] deep pipe is coming and this is the camera and everything is properly merging here and so this
[35:32] is the short look but one thing you have to understand you have to check I mean basically the exposure


### Scopes [35:33]
**Transcript (timestamped):**
[35:38] your short exposure is correct or not okay for that in the nuke we have a tool so if you go any of
[35:44] this black dot now just go there in the window you have the scopes so open the waveform and
[35:54] everything is see so if you are using any editing software like davinci resolve or premier pro you
[36:02] have this waveform monitor waveform so it will basically show you the color information if I show
[36:07] you this so this is the vector so this vector information so this vector is basically show us
[36:13] the where my color is on this scene where my where my color is and how saturated they are I mean
[36:20] it basically show you the hue hue angle and the saturation level how saturated my scene is if
[36:27] your scene have a lot more saturation then this will come out where less saturation it will come
[36:32] down as you can see if I reduce this one as you can see it's going down if I increase this camera
[36:39] so my saturation is decreasing and as you can see it's going inside as you can see when it's going
[36:46] in the center that means there you don't have any saturation it basically desaturated and if I add
[36:51] a hue correct I show you if I add a hue shift and if I shift this thing the rotated angle as you can
[37:03] see this thing is rotating so it will show you it will tell you where is your color is I mean see
[37:10] as you can see we are now in a green way as you can see green and little bit magenta as you can
[37:14] see this bike is going in the magenta direction as you can see now we are changing now we are in a
[37:20] red and cyan so as you can see we are in a red and cyan so you can rotate this even more so we
[37:31] have a proper see now we are red and cyan so that's how we can you can read your image with this
[37:38] vector scope and this waveform is basically show you the exposure value as you can see from 0 to 100
[37:45] so if I show you my previous slap comp I have another slap comp here so as you can see the exposure
[37:52] value of this thing so it's coming from 0 to 100 and if I show you the final one as you can see
[38:00] so it's bit so this is bit of contrast that's why it's if your scene is from starting from 0 to
[38:06] 100 that means you have very contrasty scene so as you can see it's very contrasted scene as you
[38:11] can see and in the new one compound as you can see it's lifted here also that's why as you can see
[38:19] the value is starting from 10 to 100 as you can see nothing is clipped little bit of clipping is there
[38:25] but if I push this one if I push the exposure as you can see nothing is going above the 100 mark
[38:33] and you can also click here so you can see the individual color rgba rgb so now here and here
[38:42] as you can see so you can so this so this this waveform is very good so you can read your exposure
[38:49] is good or not so you need a proper range from 0 to 100 so it will balance and you can you know
[38:56] so this is a shadow this is a halide and in between this is your mid tone so you can see in real time
[39:02] how this is affecting so it's very good you should use the scopes okay so this is the this is the
[39:10] breakdown of this shot so this is the entire script for this shot I will provide you this script
[39:14] so you can check how I did and how I add this specs here the reflection using this I use this
[39:21] kyler to do that thing and for this for this now so the main advantage of using deep is like using a
[39:28] you know deep deep focus if I connect now here I will show you the advantage of using this thing


### Advantage using Deep Defocus [39:32]
**Transcript (timestamped):**
[39:34] so let's see if I connect so this is my deep in input so as you can see if I just explore down a
[39:39] bit so you can see a bit more so as you can see we have proper deep so we can use a whole node
[39:44] called deep crop if I add this one remove this one remove this one remove this one on this one only
[39:50] now if I increase this value you will see what will happen increase a bit as you can see we are
[39:56] cropping and as you can see we are cropping and we are seeing the stone fully because we have a
[40:02] proper deep combined as you can see and now the rock is gone now you can see the behind ocean right
[40:08] you can see the behind pixels as you can see what I mean by that if I do a deep focus now we should
[40:14] see behind we should see the behind ocean because in real life you do a lot of deep focus for the
[40:20] foreground so you can see the behind stuff but if you do in a 2d way you don't have data
[40:26] to see the behind but in the deep you can see it quickly if I off this lens simulation as you can
[40:32] see first of all it's doing very good job as you can see there is no edge artifact and as you can
[40:37] see you can see every pixel by focus here now you will see everything here almost zero artifact
[40:44] as you can see this is normal image and this is a deep de-focus as you can see you're doing
[40:52] very good job okay let's increase the amount so I'm now focusing on the backside back of the ocean
[40:59] so you get the idea what I mean I think it's too much let's reduce this thing okay so as you can
[41:07] see now we can see this line this horizon line is going all the way inside this rock if I view it
[41:11] here you can see here till here right now if I view it here see there is a rock here here we can see
[41:19] this continue line so just like I said if I do a deep crop now see we are seeing this pixel
[41:28] this original pixel here the big advantage of using deep as you can see here also we are seeing
[41:34] this pixel this is the advantage of using deep deep focus like that information behind as you can
[41:43] see here also if I mark this area we can see till here this wave but if I view see it's gone
[41:49] we don't have here we can see till here right from here to here but in deep de-focus we can see it
[41:56] everything and as you can see the de-focus it's very nice I mean it's very good in deep there is no
[42:02] edge artifact nothing like that as you can see it it's work it just work properly so if I put it
[42:08] here also like that so but it's it will look miniature currently but I'm just showing you the
[42:14] advantage of using deep in this situation so I exaggerate the bokeh and everything you can use
[42:21] de-focus also here in every pixel you get very nice result as you can see if I zoom in a bit
[42:29] if I place on a single pixel like this like as you can see I'm placing on this pixel
[42:37] see focus it on this pixel if I view this original now see this pixel is here here and as you can see
[42:43] there is no edge artifact see you can see this pixel properly from here to here so that is the
[42:50] huge advantage of using deep as you can see here there is no edge artifact see it's properly
[42:55] doing a de-focus behind behind stuff and not in the front one it's too good so because we have
[43:02] a proper deep setup here so everything is reacting properly so that's how you can use deep but not


### using deep for multiple task [43:10]
**Transcript (timestamped):**
[43:10] just for the de-focus area okay so that is the one thing you can use deep just like I show you
[43:16] you can use deep in a 2d way like this you can do hold out and you can you know properly do
[43:21] uh depth uh depth stenciling you can use depth I'm I'm sure uh instead of using deep you can use
[43:31] depth pass and you can do that but if you have a deep it's more flexible because you are working
[43:36] in a fully 3d space as you can see we are working in a fully 3d space so you can instead of this
[43:41] plane you can add any geo or anything like that if you want to do a stencil thing if you have a
[43:46] model for the ship so you can add it here and you can do stencil like this what I did here okay
[43:52] so that is the advantage of using deep so I hope you guys are enjoying and if you have any questions
[43:57] please let me know I will give you this script but not the full frame range I will give you some
[44:03] frames so you can check every passage and you can also check this deep slab comp so you can get
[44:11] the idea of this deep flow and what I did and how I did to do this to achieve this look I will show
[44:19] you one more time okay so as you can see let it full play so while this is playing I am just I just


### Outro [44:21]
**Transcript (timestamped):**
[44:27] want to say thank you for watching and if you have any questions please let me know in the comment
[44:31] below and let me know which next tutorial do you want we are also planning to make more deep tutorial
[44:39] me and my friend who made this simulation we are planning to do another shot and it's it will be
[44:45] very you know action pack so stay tuned for that it will come very soon for now you can you can use
[44:56] this and do your first deep comp and you can show me in my server also okay so again thank you for
[45:03] watching we will see you in the very next one have a good day



---

## Captured Frames

- [2:40] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_000.jpg — deep read plus exr deeprecolor
- [3:30] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_001.jpg — rock through water deep merge
- [8:10] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_002.jpg — backdrops far mid near ocean
- [9:15] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_003.jpg — cg rebuild per layer
- [9:35] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_004.jpg — copy alpha premult precomp deeprecolor
- [10:08] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_005.jpg — remove crypto
- [11:30] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_006.jpg — constant deepfromimage bg
- [12:08] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_007.jpg — ship in water holdout
- [13:45] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_008.jpg — deep slice haze
- [15:30] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_009.jpg — deep defocus pxf
- [16:58] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_010.jpg — light wrap precomp
- [21:05] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_011.jpg — saturation key glow
- [22:40] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_012.jpg — spot flare
- [23:55] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_013.jpg — reconstruct sun axis
- [27:05] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_014.jpg — grain
- [29:45] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_015.jpg — fog card deep merge
- [31:10] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_016.jpg — deep blur fade
- [33:45] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_017.jpg — holdout card 3d
- [36:20] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_018.jpg — vectorscope
- [38:00] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_019.jpg — waveform
- [39:58] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_020.jpg — deep crop
- [41:56] tutorials/frames/intro-to-deep-compositing---full-cg-deep-workflow-in-nuke-nuke-compositing-deep-/frame_021.jpg — deep defocus compare

---

## Structured Notes

### Core Technique
Full CG deep workflow: every render comes as a **deep EXR plus a normal 2D multi-pass EXR**. Do the CG/shader rebuild and corrections in 2D per element, copy the original alpha, premult and precomp, then `DeepRecolor` the 2D result onto its deep pass and combine all elements with `DeepMerge`, so holdouts between elements (rock in water, ship in ocean) are automatic. Deep is also used for fog/haze cards (`DeepMerge` holdout + `DeepBlur`), haze slicing, `DeepCrop` and deep defocus (`PxF_DeepDefocus`).

### Summary
VFX Showdown walks through a Houdini ocean shot (rock, splashes, three ocean layers far/mid/near, ship, sky precomp). Each element has a deep read and a colour EXR joined with DeepRecolor, then all are deep-merged in depth order. Pattern per element: CG rebuild → corrections → copy original alpha → Premult → precomp (for heavy layers) → DeepRecolor → DeepMerge. Cryptomatte is removed from the rebuild stream with `Remove` and taken from a side branch only when needed. A black `Constant` through `DeepFromImage` (depth set very high) gives the background a deep layer. Haze comes from a depth/position slice. Fog cards rendered with `ScanlineRender` are held out with `DeepMerge (holdout)` and softened with `DeepBlur`. A horizontal card held out in deep removes the haze from the sky. Finish: deep defocus (PxF_DeepDefocus, compared with DeepCrop to show no edge artefacts), light wrap, saturation-key glow, `SpotFlare` on the sun tracked with `Reconcile3D`, lens distortion, `LumaGrain`, and checks with the vectorscope/waveform. Rationale: deep makes holdouts and defocus between overlapping, semi-transparent elements (water, spray, fog) correct with no edge fringing, which 2D depth passes cannot do.

### Key Steps
1. Read each element twice: `DeepRead` (deep EXR) + `Read` (2D multi-pass EXR, scene_linear), and join them with `DeepRecolor` (inputs depth and color) [frame_000].
2. Stack all elements down a `DeepMerge` (combine) chain; the rock correctly sits inside and behind the water with no masks [frame_001].
3. Organise per element in backdrops: far ocean, mid ocean, near ocean, rock, ship, sky [frame_002].
4. Per element: CG (shader) rebuild with the available passes, plus corrections such as a Blur/Grade [frame_003].
5. Copy the original alpha back, `Premult`, precomp (a `Write`/`Read` pair behind a `Switch`), then `DeepRecolor` onto the element's `DeepRead` and `DeepMerge` [frame_004].
6. `Remove` the Cryptomatte channels from the rebuild stream (pick crypto from a Dot branch only when a matte is needed) [frame_005].
7. Background as deep: a black `Constant2` → `DeepFromImage2` with depth set very high so it stays behind everything (on-screen note: "just to follow the B structure") [frame_006].
8. Result: the ship sits in the water with correct holdouts from deep [frame_007].
9. Haze: a depth/position slice (`Depth_Slice1` gizmo, input depth_or_pos_img) → `Grade53 (alpha)` → `Blur23 (all)` as the haze matte [frame_008].
10. Defocus from deep: `DeepRecolor` the graded 2D image back to deep (grading happened in 2D) and feed it to `PxF_DeepDefocus` (deep + mask inputs, bokeh), switchable via `Switch1` [frame_009].
11. Light wrap and precomp the heavy layers (oceans) for speed [frame_010].
12. Sun glow: `Keyer (saturation key, alpha)` → `Premult1` → `Glow_Exponential` → `Saturation3` → `Multiply4` (≈0.4, narration) → `Merge3 (plus)` [frame_011].
13. Sun flare: `SpotFlare` gizmo (glow off, shimmer low), merged with plus [frame_012].
14. Find the sun's 2D position over time with `Reconcile3D` (an Axis placed on the sun, executed over the frame range) and paste that animation into the flare position [frame_013].
15. Lens distortion and `LumaGrain` with a mask at the end [frame_014].
16. 2D fog layer held out with deep: a `Card` rendered via `ScanlineRender`, `DeepMerge (holdout)` against the scene deep, then `DeepBlur` and `DeepToImage` [frame_015].
17. Without `DeepBlur` the holdout edge is a hard cut; DeepBlur (size ≈100, narration) smooths where the fog meets the rock and ship [frame_016].
18. Remove haze from the sky: a flat card placed in 3D (same camera) and used as a deep holdout cuts the top of the haze, leaving it only at ocean level [frame_017].
19. Check the result with the Vectorscope (hue/saturation) [frame_018].
20. Check exposure with the Waveform (0–100: shadows, midtones, highlights) [frame_019].
21. Why deep defocus: `DeepCrop` (znear/zfar) isolates any depth range cleanly, showing there are no edge artefacts [frame_020].
22. `PxF_DeepDefocus` panel (filter bokeh, focus plane, size, max size) gives clean defocus through overlapping water and spray [frame_021].

### Nodes / Tools / Settings
- `DeepRead`, `Read`, `DeepRecolor` (depth/color inputs), `DeepMerge` (combine / holdout) [frame_000, frame_001, frame_015]
- Per element: rebuild → `Copy` (alpha) → `Premult` → precomp (`Write`/`Read`, `Switch`) → DeepRecolor [frame_004]
- `Remove` (crypto) [frame_005]; `Constant` → `DeepFromImage` [frame_006]
- `Depth_Slice` (gizmo), `Grade (alpha)`, `Blur` [frame_008]
- `PxF_DeepDefocus` (bokeh, focus plane, size, max size) [frame_009, frame_021]; `DeepCrop` (znear/zfar) [frame_020]
- `Keyer (saturation key)`, `Premult`, `Glow_Exponential`, `Saturation`, `Multiply`, `Merge (plus)` [frame_011]; `SpotFlare` [frame_012]; `Reconcile3D` [frame_013]; `LumaGrain` [frame_014]
- `Card`, `ScanlineRender`, `DeepBlur`, `DeepToImage` [frame_015–frame_017]; Vectorscope / Waveform scopes [frame_018, frame_019]
- Viewer `sRGB (ACES)`; NukeX title bar [frame_000]

### Difficulty
Advanced

### Foundry App & Version
NukeX (title bar), ACES viewer. Version not shown. Renders from Houdini.

### Tags
compositing, deep-compositing, aovs, merge, defocus, volumetrics, advanced

---

## Related Tutorials
- How to do CG Shader/Beauty Rebuild in Nuke (`how-to-do-cg-shaderbeauty-rebuild-in-nuke-aovs-nuke-guide-nuke-compositing-cg-sh.md`): same author; the rebuild done per element here before DeepRecolor.
- Elevate Your Renders in Post (`elevate-your-renders-in-post-nuke-compositing-full-workshop.md`): the same DeepBlur fog-card holdout, using fake deep from a depth pass (DeepFromDepth) when no deep render exists.
