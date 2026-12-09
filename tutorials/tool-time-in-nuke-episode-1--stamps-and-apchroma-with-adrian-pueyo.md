---
title: Tool Time in Nuke: Episode 1- Stamps and Apchroma (With Adrian Pueyo)
source: YouTube
url: https://www.youtube.com/watch?v=K28VNUVseTY
author: VFXforFilmmakers.com
ingested: 2026-12-09
app: "Nuke"
version: "not specified (ACES-config session, 2020)"
tags: [compositing, gizmo, python-scripting, intermediate]
extraction_status: complete
frames_dir: tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/
frame_count: 17
frame_status: complete
uncertainty_frames: []
frame_selection: explicit-timestamps (supplied to select_frames.py; NOT evidence that the frames were read -- see `grounding:`)
---

# Tool Time in Nuke: Episode 1- Stamps and Apchroma (With Adrian Pueyo)

**Source:** [YouTube](https://www.youtube.com/watch?v=K28VNUVseTY)
**Author:** VFXforFilmmakers.com
**Duration:** 42m38s | 7 section(s)

---

## Raw Data (for Claude Code extraction)

Frames captured — see "Captured Frames" section below.


### <Untitled Chapter 1> [0:00]
**Transcript (timestamped):**
[0:00] We have the tools! We have the talent!
[0:30] We are working with a new company, we are doing real time stuff, and a mixture of different techniques and programs.
[0:39] It's a really cool experience. We are working between the Caribbean Islands, Madrid and Barcelona.
[0:46] We'll be somewhere around Spain, I guess.
[0:50] You told me you were going back and forth between Madrid and so forth.
[0:54] I'm also directing the Masters in compositing in Utah, Madrid.
[1:00] That requires me to fly there every few weeks to teach classes, not at the moment with the virus.
[1:08] Right now we are doing everything online, but for the rest of the year it would probably be doing some vfx here and flying back to Madrid and teaching and just going back and forth.
[1:19] How are the plane trips? Are they pretty empty?
[1:22] Since the virus started, we had to do everything online.
[1:26] Oh, you got there afterwards?
[1:29] Yeah, I'm quite a time-taker.
[1:31] You've been kind of locked down. That's pretty cool. Good place to be during a pandemic.
[1:35] You're still inside of a house, but at least the sound that comes from outside is like a warm and nice.
[1:43] I guess we can get into this tool here.
[1:46] First off, if you're interested, check out Adrian's website. I have it linked below.
[1:52] It goes over all the different films he's worked on. Meg, the mommy, he's got an awesome reel.
[1:59] We did have an interview with him also, which I'll link at the bottom.
[2:02] Also his IMDB. We're also going to credit Alexei Kuzhinski. Is that how you say it?
[2:09] Yeah, Alexei Kuzhinski, I think.
[2:11] Who was also the author of the awesome Stamps. Stamps is one of the two actual plugins or gizmos we're going to talk about today.
[2:20] FourNuke, that is taking the world by storm. It was created by both Alexei and Adrian.
[2:28] You can find this at Nucopedia or if you have their plugin, you can just search it for Stamps.
[2:34] It's really easy to install. What's great about it is you don't have to have Stamps installed if you're giving it to somebody else.
[2:42] It's not going to air out, so to speak.
[2:47] That was the plan because most times we're just sending it to either someone inside of the studio or outside of the studio.
[2:55] Even if a whole studio has it installed, it's not enough because sometimes comps go outside.
[3:01] At least the basics like reconnect and not crash are there or people that don't have the scripts.
[3:08] The more advanced stuff, advanced reconnections and all that does require the script.
[3:16] If you don't have it installed, you would not use that anyway.
[3:20] Gotcha. Then there's a really awesome PDF that goes over the benefits.
[3:24] It starts from a layman's term workflow. If you're curious what is Stamps, you can download that before you install it.
[3:31] We're going to jump into Nuc really quick. The reason why I wanted to do this whole series was so that we could start introducing...
[3:39] There's a lot of websites out there that are promoting tutorials, but it would be really good to get into some of the Nucopedia tools.
[3:48] I'm hoping to have Tony back on as soon as he enjoys his break.
[3:55] Decompressing from... Did you play a part in that or did you stay out of that one?
[4:03] You guys finished it in the midst of the pandemic. Congratulations.
[4:07] I was not there, but they were really hardworking.
[4:13] I can't imagine what that was like through this craziness.
[4:18] Anyway, Stamps and AP Chroma. The reason why I bring up AP Chroma is because Tony and I are...
[4:26] He's helping me with this tutorial for ASIS and so forth, and we're doing part two of PG Bokeh.
[4:32] He was showing how you guys create your chromatic aberration and your Bokeh, your specifically designed Bokeh, and you use your plug in AP Chroma.
[4:42] I figured we'd just show off that really quick because it's a really nice plug in.
[4:46] Again, I'll be going over this pretty much in the next training video, which will be PG Bokeh Part 2.
[4:52] Can you tell us a little bit about Stamps?
[4:55] Stamps is a really basic tool. On the outside, it's just a no-up note.
[5:03] It's not meant to do anything on the image.
[5:06] It's just meant to save seconds to compositing many times over the working day, I guess.
[5:13] It's also meant to facilitate sharing scripts with other people.
[5:19] It's like making stuff more readable, and you're always sure where stuff is supposed to live.
[5:27] Sometimes, other times, you are just sure that there are no hidden lines apart from where there are Stamps.
[5:34] That's also a way to prevent people from making hidden lines.
[5:38] If there's not a Stamp, there will not be a hidden line.
[5:42] That's more or less the philosophy of doing scripts with Stamps.
[5:47] It's also helping with basically whenever you need to have an asset many times over the script.
[5:55] Sometimes, it's a bit boring to bring a group and then reconnect it again to something and then again another group and reconnect it.
[6:04] This way, whenever you copy and paste a Stamp, the black one, it will just take care of that for you.
[6:12] It's just taking that stupid part out of the compositor, I guess.
[6:17] In a way, it's like referencing so that if somebody refreshes the newest render, you're not having to go through each single render and repath it and so forth.
[6:29] It avoids a lot of this kind of crap where you're connecting and trying to move it around your comp and get to another area.
[6:39] You're basically using one main source and it's referencing here.
[6:44] The only way you see the referencing of the line is by selecting the physical Stamp itself.
[6:49] It's also like many times, if there's just one camera that you're using many times, you can survive with seeing all the lines.
[6:58] But if there's a camera, a piece of geometry and a plate and you're using them again and again in the comp, you can create a really big mess of lines really quick.
[7:10] The thing about Stamps is you don't have to use them all the time. You can just choose to use them or not.
[7:17] That's just one more tool.
[7:19] Especially for stuff that you're reusing a part of the tree with geometry and a camera and whatever, it saves you from having to expose lines that you don't find relevant.
[7:32] I think that's the basics.
[7:35] Tony was nice enough to send us this picture just recently out of coincidence of a comp he's working on.
[7:44] He wanted to show all of the lines and then show the visibility of all of the connections.
[7:52] It's a world of difference and it's a much needed reality.
[7:56] I think last episode you said you're spreading the Stamps virus by basically working with other studios and they're kind of looking at these and going,
[8:05] oh my gosh this is awesome, we should use Stamps and it's just spreading across the world.
[8:10] It's just simple tools you guys create. You and Tony create.
[8:14] I love Blackpoint, Tony's Blackpoint. I get it all the time.
[8:17] I can't go back to using anything else for Blackpoint.
[8:22] The Stamps is awesome. I don't get into too big comps lately as far as what you guys are dealing with.
[8:31] This is just night and day.
[8:34] I find it pretty useful for myself at least whenever I do a webinar or teaching other people.
[8:42] There's the fact that you can show a plate just with a black rectangle that says plate in big.
[8:50] You don't have to expose many notes when you're just trying to explain something that is more simple.
[8:55] You can explain basic concepts of compositing with fewer notes I guess because you just have like a plate, a camera, and something else.
[9:04] Then you see that part and don't get like messed with so many notes.
[9:10] If you don't mind, I was going to do a quick demo so everyone's not sitting around scratching their heads because it's really better shown instead of...


### Demo [9:11]
**Transcript (timestamped):**
[9:17] We can start out here as the perfect workflow is what we're about to show.


### Workflow [9:20]
**Transcript (timestamped):**
[9:24] The usual workflow is this right here which is our PG Boca Part 2 video here.
[9:30] You start with different inputs and so forth or read notes.
[9:34] In this case we got my nephew here on the plate shot and then over here we have the CG drone and so forth.
[9:44] This is going to be updated and changed many times by different people.
[9:48] Then I got different images here like sample Boca and so forth.
[9:52] Down here I'm sampling the original file here with my nephew for a re-grain tool.
[10:00] Instead of having in this very simplistic example, two of the same notes here that if something gets refreshed or a CG render gets refreshed,
[10:10] we have to come over here and swap them out as you can instead reference it.
[10:15] In that case we have just one big strip up here where it's easy to find every single incoming read note or asset.
[10:23] If there's any issues you can just refresh it or repath it up here as opposed to going through and searching around for it.
[10:31] If we were to replace this, I think you just go over here and take the plate shot and I'll type stamps.
[10:39] You can just press F8 actually.
[10:41] F8 is another one. Yeah, I noticed that.
[10:43] You can just do F8.
[10:46] The thing about F8 is that it's contextual.
[10:49] It does different things based on what is or is not selected.
[10:54] If you select something then it creates a stamp.
[10:57] If you don't select anything, it just looks for stamps.
[11:01] There's a big difference here again.
[11:04] Make sure you got it selected. Hit F8.
[11:07] Obviously, but if not, hit this F8. It's going to be asking for something.
[11:11] We'll get into that in a minute.
[11:13] Just take this, hit F8. It says title. This is 25 million black magic.
[11:19] I guess it just assumed you just took that and didn't use any frame numbers.


### Tags [11:25]
**Transcript (timestamped):**
[11:25] Now, what's with the tags? I wasn't sure what the tags were. Is that a way to search things?
[11:30] Yeah, so then when you press F8 without selecting anything, you can find all the stamps that you have in your comp
[11:40] sorted by their tags and by other stuff.
[11:44] Tags are a useful one, I think.
[11:47] By default, if you just leave 2D, that's useful.
[11:51] If you want to put something else, you can do comma and just write something else.
[11:57] So it's a comma space in 3D or plate. So we can do comma, plate, like that.
[12:03] So hit OK. What you basically get is a connector, right?
[12:08] So you have this and this and if you don't touch nothing, you don't see the connection.
[12:11] So you could just take this, copy and paste it.
[12:15] I'll tell you another way to do it. You can select it and press F8 now.
[12:20] And press F8?
[12:22] Yeah.
[12:24] Okay.
[12:27] It goes like four different things based on the selection.
[12:31] Now these are called anchors and these are called...
[12:35] No, the white ones are anchors because they are the ones that you cannot move or delete while you have others.
[12:41] And the children are called just like stamps or wired stamps.
[12:46] Gotcha. So these are the stamps.
[12:48] Okay, so then what you can do, obviously, is move this over here.
[12:56] You guys are probably, you know, take that, say goodbye to this.
[13:01] Right. And then you got this guy over here. This is going to be what's going to re-grain my footage.
[13:07] So I'll plug that into my grain, say goodbye to that.
[13:11] And now you get, you know, everything, if there's any refreshing, if the colors comes back with a new version,
[13:17] which would be a bad thing, but, you know, you can just refresh it here and it just references in.
[13:24] So these each have different things. Obviously, if you grab the black magic right here,
[13:29] you got the stamps and you can do select, select stamps, and that's going to select the stamps that are connected to it.


### Select Stamps [13:32]
**Transcript (timestamped):**
[13:37] So you kind of know what it's spreading out to.
[13:39] But again, if you select nothing, you're not going to get all these annoying lines.
[13:42] And again, this avoids you drawing lines out if you want to take one source and you got this maze of lines
[13:48] or criss-crossing, you know, throughout your entire scene.
[13:53] And then can you just demonstrate the tags? Like how would you search for the tags?
[13:57] Okay, just, can you go to the second black one you added, like in the grain part?
[14:03] Oh, one of these?
[14:05] Yeah, that one's fine. You can just like delete it now.
[14:08] All right.
[14:09] Just kill that one. Yeah. And just, you can just disconnect that too, actually.
[14:13] Yeah, so now you can like press, just go, no, go to the part where you want to create it. Yeah.
[14:19] And there you can press now F8.
[14:22] All right. The hacky here is F8, folks.
[14:25] Yeah, so that will bring up the selector.
[14:27] So there's like two main ways to select your stamps.
[14:30] One is by tags and one is by backdrops.
[14:33] So right now, if you remember, it has two tags.
[14:36] So you will find that under 2D and under plate.
[14:39] So both tags will be able to find your stamp.
[14:44] Also, below the tags, you can see the backdrops, like the label of backdrops, like the long one.
[14:51] Just above the long string.
[14:55] So that's the label of the backdrop where the anchor lives.
[14:59] So if you take it out of the backdrop, it would disappear from there, like instantly.
[15:04] So that's like another way to make it.
[15:07] That's mainly meant for the cases where you have like a backdoor that is called plates.
[15:11] One that is called like camera assets, whatever.
[15:14] So then just by creating a stamp inside of the plates backdrop, you will find it there in plates.
[15:20] So if I hit OK here, that will just bring that one.
[15:24] Okay.
[15:26] Yeah, and then there's like a few options.
[15:30] And then the other methods to select them, the ones in the bottom, like all just shows all of the stamps.
[15:36] There's just one right now, I guess.
[15:38] Well, and your example one.
[15:40] And the popular is just counting.
[15:43] It's sorting them based on the number of children they have.
[15:46] So if you're using like the camera all over the script, then in popular, the camera will be on top.
[15:52] So that's like just different ways to bring the same stuff.
[15:55] Yeah, true.
[15:56] And then in by title, you can just like write the title of a stamp or just start writing it.
[16:02] And it will like suggest the rest and just click OK whenever you want.
[16:06] And it will bring it to or just enter actually.
[16:10] Yeah.
[16:11] So there's like five different ways to bring them.
[16:13] And it depends on your workflow, I guess.
[16:16] So again, in being a tech genius, you've went ahead and put it some fail saves for reconnecting.
[16:23] So I think those are from that risk.
[16:26] Here's the reconnect this similar or all.
[16:30] So can you kind of explain that in case things get disconnected?
[16:33] Some crazy man gets into your comp and starts disconnecting things.
[16:37] Okay.
[16:38] So the first thing that is like worth noting is that normally for new nodes,
[16:42] the name that the node shows on the node graph is the name of the node, right?
[16:47] In Stamps, this is an exception because I wanted to show the exact same title in different nodes.
[16:52] So if you see like the node you have selected, it's called Stamps 3 actually.
[16:58] But it's showing a different thing, right?
[17:01] So what it's showing is the title.
[17:04] And it's the same thing that the anchor is showing.
[17:07] But the anchor has a real name too.
[17:10] And the real name of the anchor is like a really long hash so that it never gets lost.
[17:17] I know it's technical, but it's like worth understanding that, I think.
[17:20] So if you open the Stamps now, the black one, and you go to advanced, just yeah, you can see that it's starting the name of its anchor.
[17:29] So that's the way that it knows where it should get connected to.
[17:34] And you can also override that.
[17:36] So if you had another one, you can grab it.
[17:38] Just if you're going crazy, you can grab it and say, connect to this one, you know, selected.
[17:44] Actually, that's something cool.
[17:47] I think if you can copy paste the anchor now, the white node.
[17:51] All right.
[17:54] So as you see now, they both have the same title.
[17:57] But the wire stamp, the black one,
[18:02] they have the same title, but not the same name obviously.
[18:04] So the black one knows where it should get connected to still.
[18:07] Just click on reconnect this.
[18:11] So by title this?
[18:13] No, just by the normal one.
[18:16] So what that does is connect to the anchor that is named the same way that it has stored the long hash.
[18:27] So that's the normal reconnection.
[18:29] So you ensure no problems by having a name within a name, like a specific name for the stamp itself,
[18:35] or the anchor itself versus the physical name of what it is?
[18:40] Yeah.
[18:41] I mean, the title can just be like camera, and you can have like the camera from your shot
[18:45] and the camera from another shot and just like bring it to your script.
[18:48] And then Stems would just not know where to connect.
[18:51] So this is that extra layer of security, I guess, which is the long name that is inside.
[18:57] So think of the name as an ID number or something like that.
[19:02] And the title is only the name that you want to show on the Node Graph, just for the user, I guess.
[19:10] So if I keep going down the line here, here's this, and this is not pre-multiplied or whatever.
[19:17] So I just come in here, grab this, do another F8, and it's under drone or something.
[19:23] I also do CG or something, hit OK.
[19:27] Now I have the drone, and now I can take this and replace it over here with this footage.
[19:37] And then I have my pre-multed drone, from which you guys can see the connections
[19:42] if I select the actual stamps themselves.
[19:45] And then, of course, if you want to do something insane, like take this guy right here,
[19:52] and then disconnect him, and then you can also override the connection by what you have selected.
[19:59] So if I have this double-click invisible in my properties bin, but then I have this one selected,
[20:07] I could say Advanced Type Connect by this selected.
[20:13] So now, if we take a look at it, it's connected to this one.
[20:17] It also overrides the anchor name, but it's inside, so now it's just got converted into the other guy.
[20:24] Now, personal question here.
[20:26] Do you find people like copy, pasting, pulling things out of comps, and you're like, oh, I got to connect?
[20:31] Was that the reason for these double fail safes you got built here?
[20:36] Yeah, actually, I can show you, pretty quick, I think, a common use case.
[20:41] Could you create a camera, just a regular camera?
[20:50] Yeah, and now you can just create a stamp for it, just a fade and enter.
[20:57] Cool, so I defaulted to the name cam.
[20:59] Now, if you open a new script, just, yeah.
[21:05] So this new script will be the comp of a friend or whatever.
[21:09] So a friend is just working on a different shot of the sequence.
[21:13] That shot will probably also have a camera, and usually, like, in your studio,
[21:18] the convention could be that the main camera has just come in the stamp set.
[21:22] You can just make a new one, I guess, a new camera.
[21:31] And just like, make a stamp too, for that one.
[21:36] And just name it the same thing?
[21:38] Yeah.
[21:39] All right.
[21:40] So right now, we have, like, whatever, you can put like a scanline render, I guess,
[21:46] and that will make it easier to know what it's doing.
[21:51] And just connect the, yeah, just that.
[21:54] And now if you, like, let's say this is part of the comp of a friend of yours,
[21:58] and you want to grab that, that little part with just the two notes below,
[22:04] just the scanline render, and the, yeah.
[22:06] So if you want to bring that plus any other amount of notes to your comp,
[22:10] now you can just copy it and paste it in your comp.
[22:15] And obviously, now it will not connect.
[22:17] You can just click outside.
[22:19] It failed, and the reason is that the anchor, like, the hash name is different,
[22:23] because it's not the exact same anchor.
[22:25] So we found that this was really important, because you want to make sure
[22:29] when you do this kind of things.
[22:31] So something you could do now.
[22:33] If you open the note you have selected right now.
[22:37] Just get right here.
[22:38] Yeah.
[22:39] And you open Reconnect, it will not Reconnect now,
[22:42] because it's looking for the name it has stored inside, right?
[22:45] So if you click, yeah.
[22:46] But you can open Advanced, and if you Reconnect by title, yeah.
[22:50] So what it does now, instead of looking for the anchor hash, it looks for the title.
[22:56] So if it finds an anchor that has the same title as the, then it will connect.
[23:01] There we go.
[23:02] So we found that was actually quite useful.
[23:07] And I'll show you, like, the third step of this process.
[23:11] I think it's also kind of useful.
[23:14] If you could, like, go back to the other comp again.
[23:17] Or is it open still?
[23:21] Maybe we could close it.
[23:23] Oh, you could close it.
[23:24] And prop.
[23:26] I close it?
[23:27] I don't think I closed it.
[23:29] Maybe it's somewhere there.
[23:31] Oh, wait, let's see.
[23:35] Maybe on the right or something.
[23:38] That's weird.
[23:41] I'm sorry, dude, it went, it went, how did it go away?
[23:45] Yes.
[23:46] Is it the one on the right?
[23:49] Let's see if it's underneath here.
[23:54] No, it's gone.
[23:55] I must have.
[23:56] Yeah, I was just going to mention something.
[24:00] Like, I can show it here, actually.
[24:03] If you go to that stamp, you have just, you're there, yeah.
[24:07] And you change your anchor name manually to something different.
[24:10] Like the one, the hash one in the bottom.
[24:14] This right here?
[24:15] Yeah, yeah.
[24:16] So we are like simulating that we are...
[24:20] So if I just call blah, blah, blah, does it have to say anchor?
[24:24] Not sure.
[24:25] I mean, just to make sure I would say anchor something.
[24:28] I think it's something.
[24:30] Yeah, and just like...
[24:32] Yeah, yeah, that's it.
[24:34] So now we're...
[24:35] It doesn't change, actually.
[24:37] Oh, okay.
[24:38] Can you disconnect it first?
[24:40] It's smart.
[24:42] It thinks it's smarter than...
[24:44] There we go.
[24:45] All right, so now I could just blah, blah, blah, blah.
[24:47] I hope so.
[24:48] There we go.
[24:49] Yes.
[24:50] Okay, there we go.
[24:51] Yeah, so...
[24:57] Okay, yeah, do something.
[24:59] So if you now enable the auto reconnect by title, the checkbox is below that.
[25:06] Just the checkbox in the bottom.
[25:08] Oh, this one right here?
[25:10] Auto reconnect by title?
[25:11] Yeah.
[25:12] So that's also like for the cases where you want to...
[25:16] Like whenever you copy paste that somewhere else, it will look for the title and not for
[25:23] the hash.
[25:24] And that's useful for making templates.
[25:26] So if we were to go into another com copy, it would connect.
[25:28] If you now copy those two nodes and paste them just below, hopefully they will connect.
[25:33] If they don't, it's because it was not connected.
[25:35] Yeah, they did.
[25:36] So what you did was when you enabled that, then whenever you paste it again, it connects
[25:43] by title and not by hash.
[25:44] And that's useful for templates and for tools.
[25:47] Like for example, in Trickster, we had the grain setup.
[25:51] Like we had like that's grain and camera and plate.
[25:55] And they were saved as a template.
[25:58] And camera and plate stamps, they had the auto reconnect by title on.
[26:02] So anywhere you created or you wrote that template, the stamps would look for the title
[26:09] and not by the hash because maybe the hash is different.
[26:12] But the title is always the same, like camera is cam and plate is plate one or whatever.
[26:18] I mean, there's like too many things in a stupid know-up.
[26:21] I find, you know, it's important to know this is not just plate footage.
[26:24] It's also for 3D assets, any assets.
[26:26] It doesn't matter what it is.
[26:27] Some people get kind of like tunnel vision and assume it's only for like plate shots and so forth.
[26:32] No, it's for cameras, it's for anything, you know.
[26:35] So that was just an example of showing you guys this is the best optimized way to do it, obviously.
[26:43] According to Adrian, the pros, which is this.
[26:46] And again, even Tony's talking about how much he loves stamps.
[26:49] Is there anything else you'd like to demo before we move on to the other plugin?
[26:53] Just one quick thing I would like to mention, like just for normal users that never used it before,
[26:59] I guess the only thing you have to remember is like a fate to create it.
[27:03] A fate to bring the panel to bring it to other parts.
[27:07] And apart from that, you can just like copy paste it and forget about like the buttons and all that.
[27:11] Like there's no need for knowing all that.
[27:14] Just a fate and copy paste.
[27:16] And one thing that it's like I'm pretty like people that were not using this panel that you're showing right now.
[27:24] When I told them like try to use it, try to get used to it.
[27:28] Then they were like, hey man, like my workflow is faster now.
[27:32] Like because this saves you like going up and going down and you're already used to that.
[27:37] So sometimes you don't think about like being able to bring them anyway anywhere in the script.
[27:43] And plus because you're not reading off of multiple copies of a node, you're actually speeding up the pipeline in this process, right?
[27:50] Yeah, and more from that I guess the, oh yeah, when you create any stamp, you can like create the cam now or whatever.
[27:57] Just click OK button somewhere.
[28:00] And now you go somewhere else and press F8.
[28:04] Oh, just somewhere else? OK.
[28:06] Yeah, just click there, F8.
[28:08] If now you just press enter, just enter, it will create the last one you made.
[28:13] The last one you did, OK.
[28:16] So that's the main thing.
[28:17] Oh yeah, and something really important when you're working with stamps.
[28:22] One thing is like it's worth trying to get all your assets in a place where the assets live, like on the top or somewhere else.
[28:32] But it's like that's the best way to use it.
[28:35] Just like have all the assets you can in a single place.
[28:38] And then when another comforter opens your shop, they will know like just to change that and the rest should like update.
[28:46] If there's like somewhere else where you're having assets like through the script, it makes it harder when someone just replaces that and renders and there was something else they didn't account for.
[28:59] Yeah, that's the main thing.
[29:02] Again, awesome tool, probably one of the most, you know, one of the most eye-popping tools that I've seen in a while.
[29:10] And I know that Tony's been saying for a long time, you got to have Adriana talking about stamps.
[29:15] He was also a really big part of the feedback into development and ideas and stuff.
[29:21] So that was really cool.
[29:24] Okay.
[29:26] Alright, the last one we're going to go over here is AP Chroma.


### Ap Chroma [29:28]
**Transcript (timestamped):**
[29:30] Now, I did a little AP Chroma demo here.
[29:33] We're actually just out of coincidence.
[29:35] I figured I'd show it off because we're using it and this will be part of the free download for PG Bokeh.
[29:42] But this was built by Tony and he says this is how you guys do your kernels.
[29:49] He was showing me like all this work and then your AP Chroma Chromatic Aberration gets thrown on.
[29:54] And then he was showing me how, actually I'll just kind of demo it really quick.
[29:59] So here's this.
[30:01] He does a crop and this is from plate shot footage and it does a little bit of grade.
[30:07] And then your AP Chroma throws on a little Chromatic Aberration and then there's this reformatting to 128 to avoid 10,000 years of rendering or whatever.
[30:18] And then he has these two options if you want to go into anamorphic.
[30:23] So that's kind of cool.
[30:25] And then I guess there's this Adjustment Box black outline thing that he was talking about which is something you need to take care of or else you're going to get some weird artifact.
[30:33] But as far as just a quick demo, I mean it's not, this one, it's a great thing.
[30:39] I wanted to ask you where in the process of the composite do you physically take, do you add Chromatic Aberration?
[30:49] Is it just, say if you're going to put it on a CG element, like for instance in this case we have a drone, right?
[30:57] That's pre-multed, here it is.
[30:59] And I was doing just some color correction work.
[31:03] I've got black match here.
[31:05] Actually I'm breaking the rules here a little bit here.
[31:07] I did some flickering, blah, blah, blah.
[31:09] And then you come to motion blurs, edge blurs, defocus.
[31:13] And then I got some glows and grains and all that.
[31:16] So question is, in what part of the process would you put, if you were going to put some Chromatic Aberration on this guy, where would you put it?


### Chromatic Aberration [31:20]
**Transcript (timestamped):**
[31:23] I mean physically the Chromatic Aberration is just the lens distortion which is like affecting different channels differently.
[31:31] So light is scattering through the lens distortion.
[31:34] So ideally just right to the lens distortion.
[31:38] So you can even use a lens distortion node and pipe it through the UV channel of an AP Chroma and just use the AP Chroma instead of a lens distortion.
[31:47] And that way you can do lens distortion or you can choose to add some Chromatic Aberration into it.
[31:53] So you have both options.
[31:55] Gotcha.
[31:56] So you would use that as an input to the lens distortion, the AP Chroma?
[32:01] Yeah, I mean if you are adding lens distortion, most times I just like plug the lens distortion into the UV channels of AP Chroma.
[32:09] And otherwise just in the end before grain or whatever.
[32:14] And something really important is to then use a Chroma Merge to merge it.
[32:19] Because the moment the channels get into different positions, its channel needs its own alpha.
[32:25] So that's also taking care of that.
[32:27] I was just demoing, I know this is probably not the right way to deal with that lens distortion or anything, but I was just kind of demoing the node itself and that,
[32:37] I'll go ahead and turn off mask, but this is basically, the Chromatic Aberration is the imperfection, sometimes it's seen mostly on the outside of the lens.
[32:44] Seen very heavily sometimes in anamorphic lenses too, I've noticed.
[32:50] But you have, it's basically Chromatic Aberration if I'm not correct, but you've decided to make your own.
[32:57] What's good about yours versus most Chromatic Aberration plugins and so forth?
[33:02] I mean, I'd say for 95% of cases this is less useful, but because it's like way heavier to compute.
[33:13] But there's some specific cases where there's no other way to do it that I know of.
[33:18] And that's the cases where you really want to feel that gradient of colors, that like rainbow.
[33:24] You can actually see it if you go to the second tab of the gizmo.
[33:30] You can scroll up.
[33:32] Oh, there is a spectrum.
[33:34] Yeah, so you can actually define the spectrum of colors and what this tool makes is it just ramps through those colors through many iterations using subframes and stuff.
[33:47] You can just move the red tile or the green or whatever and you will find it moving in the, and then you can just increase the samples and it will look better.
[33:56] Or add motion blur.
[33:59] Oh, you need to scroll up in properties.
[34:04] How many samples do you usually render with on this on a major show?
[34:08] I mean, whatever works.
[34:11] Something you can do is, like, if you're only using the transform settings, like you are without any UV map extra or anything, you can just turn on the smooth.
[34:21] If you put smooth to one.
[34:24] Oh, no, there it is one.
[34:26] Yeah.
[34:27] So when you do that, the only trick it's making is, so inside the FIKROMA is just a transform, moving it many times.
[34:35] The smooth is activating the motion blur of the transform.
[34:38] So that fills all the holes, let's say.
[34:41] And then you don't need as many samples.
[34:44] Another way is to just put 50 samples and just smooth to zero.
[34:48] That also works.
[34:50] So it's kind of like...
[34:52] But 50 samples plus smooth can be really heavy.
[34:57] So smooth basically smooths out the transition.
[35:00] And it's sort of a cheat if you want to do low samples, is that what I'm thinking?
[35:05] Yeah, so smooth is like motion blur on a transform.
[35:08] So the only way to disable it is to put it to zero.
[35:11] 0.1 is like 100%.
[35:14] Gotcha.
[35:15] Yeah.
[35:16] And then the other, like, I'm not sure if you've seen that, but you can try...
[35:21] Can you click on create UV map, for example?
[35:25] And that will make UV map.
[35:27] Right here?
[35:29] Yeah, so that's the UV map.
[35:31] And then you can look at it.
[35:34] It's just like a ramp with red and green stuff.
[35:37] And that's just the same way you would use a nasty map.
[35:40] So I mean, you can, like, below the expression, if you put transform mask, for example.
[35:48] No, sorry, transform mask is the one that has the mask input.
[35:52] That's the way I use it most times, I think.
[35:56] Altogether.
[35:58] Yeah, together.
[36:01] And just, you can pipe a noise to the mask of the transform.
[36:06] Yeah, we will get to it.
[36:08] You can make a noise.
[36:10] And a noise node right after it?
[36:12] Yeah, just as the mask of the transform.
[36:15] Gotcha.
[36:16] Yeah.
[36:20] Yeah, and just like move it, like up with the transform.
[36:27] You can move it up like a lot, like 50 or 100 or whatever.
[36:31] Yeah, so we're just making like a displacement, I guess.
[36:35] I should say you could connect the expression to the plate so that it has the same size.
[36:43] This right here?
[36:44] Yeah, that just takes a four month, I guess.
[36:46] The blue sound is not important.
[36:48] And now, if you look at the AP Chroma.
[36:50] Actually, let me put it through this pre-mall, because that's the, that's this guy.
[36:54] I mean, it's just overriding whatever there is.
[36:58] Yeah.
[36:59] And then if you look at the AP Chroma.
[37:04] So that will like make chromatic aberration based on that UV map.
[37:10] Can you see it now?
[37:11] Yeah, I mean, you see that noise there?
[37:15] Like now, if you go to the AP Chroma, sorry.
[37:19] To which one?
[37:20] The AP Chroma now.
[37:23] Yeah.
[37:24] So you can like put the Rotator Scale to default values.
[37:30] So then we can isolate the other stuff, like zero and one, I guess.
[37:47] Yeah.
[37:48] Can you just put zero there?
[37:50] Sure.
[37:51] And one in scale?
[37:53] Yeah.
[37:54] So now all we are seeing is the UV map.
[37:56] So now in the settings on the bottom, if you say like, for example, monochrome to one,
[38:04] that will be like a, let's say God raise based on the UV map.
[38:10] And now if you like increase the transform or whatever, like, so that's the way that
[38:16] we usually do like, for example, keep distortion.
[38:20] And this way you can also use some chromatic aberration inside of those torsion.
[38:25] So it's like pretty specific for the cases where you want like distortion and chromatic
[38:30] aberration together.
[38:31] That's like, I know it's like a little bit chromatic aberration.
[38:36] Oh, cool.
[38:37] And then you got overscan in case something gets on the edge.
[38:40] Actually, if you turn the aberration to zero, I think that would, now it should work just
[38:49] as a regular estimap and compensate to zero too, sorry.
[38:56] Compensate zero.
[38:58] Yeah.
[38:59] No, I just zero.
[39:00] I think that's mine to one.
[39:03] I find that so hard to explain like, and it's a simple concept.
[39:06] So this right now is just the same as using a estimap node.
[39:13] But the cool thing now is you can choose to like increase slightly the aberration and
[39:19] then you will introduce some aberration in the distortion.
[39:23] So right now it's monochrome aberration, but you could just also reduce the monochrome
[39:28] acidity, if that's the word, and just reduce the monochrome now and that will introduce
[39:34] some colors.
[39:35] Yeah.
[39:36] I mean, that's like the control you.
[39:39] So right now, if you like animate that noise, you will have like heat distortion with chromatic
[39:44] aberration.
[39:45] Cool.
[39:46] Yeah, this is all like, we're getting voodoo here.
[39:52] But yeah, I get it.
[39:54] I mean, it's something we're going to have to explore and just mess around with and we
[39:58] might even revisit this probably.
[40:00] I actually have a video like tutorial about this one where I like prepared some like actual
[40:08] presentations of what it's like.
[40:09] Oh, you did?
[40:10] Oh, okay.
[40:11] Cool.
[40:12] We'll link that at the bottom if you guys are curious.
[40:15] And then of course you just have the mask input.
[40:17] I always try to go through all inputs.
[40:19] Obviously, mask is mask and then you could just, you know, turn that on and then you just
[40:24] got this area here getting affected, you know.
[40:27] So yeah, that's, I think that's pretty much it, man.
[40:31] Thanks a bunch for coming on.
[40:33] I'd like to have you again for your other tools.
[40:35] I'm trying to get into your other tools, kind of get a head knowledge of it and then kind
[40:39] of have Yannis supposed to be, you know, bumbling around trying to figure out what he's doing.
[40:43] It's best to know what it is before you present it, right?
[40:46] But yeah, we're going to be using it.
[40:48] We'll be using your AP Chroma for kernels, creating custom kernels from plate shots and
[40:54] so forth.
[40:55] You guys can see right here, we did a frame hold and I grabbed this little bouquet from
[41:03] the plate shot and I cropped it and just used the same pipeline that Tony set up here.
[41:09] AP Chroma, probably cropped in a little bit.
[41:12] Probably could use some color work.
[41:14] Probably cropped, yeah.
[41:15] It's work in progress.
[41:18] But yeah, that's basically it.
[41:20] I got to like, something happened with my crop.
[41:22] I don't know what happened there.
[41:23] But then we just plugged that in and then I'm going to be demoing that in the next lesson,
[41:28] which will be for PG Bouquet too, which everybody is screaming for.
[41:31] Thanks again, Adrian for coming on.
[41:33] I appreciate it.
[41:36] Hopefully we'll all get back to normal as soon as this thing subsides and get back to making
[41:42] movies and so forth.
[41:43] Where are you heading now?
[41:44] Are you just kind of hanging out and taking a break in the midst of your teaching?
[41:50] More or less.
[41:51] I'm still like building lots of stuff right now.
[41:54] I will probably publish all the tools that never got into Nucopedia because they are
[42:00] not complex enough, I guess, or useful enough.
[42:04] So I'll just compile all of that into a package in GitHub and just make it public.
[42:09] So I'm working on that right now and I can't wait to do it.
[42:13] Would you like to come back on again for other tools when we get them out?
[42:18] Yeah, it would be really great.
[42:20] I love this stuff, you know.
[42:22] So we'll talk about it.
[42:25] All right, cool.
[42:26] We will check you later and see you next time.
[42:29] Thanks again.
[42:30] Yeah, thanks, Matt.



---

## Captured Frames

- [7:47] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_000.jpg — lines vs stamps picture
- [9:35] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_001.jpg — workflow script before
- [10:48] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_002.jpg — f8 create stamp
- [11:55] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_003.jpg — title tags dialog
- [12:10] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_004.jpg — anchor and stamp created
- [13:35] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_005.jpg — select stamps
- [14:40] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_006.jpg — stamp selector tags backdrops
- [15:45] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_007.jpg — selector all popular
- [17:25] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_008.jpg — advanced anchor hash
- [18:12] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_009.jpg — copied anchor reconnect
- [20:10] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_010.jpg — connect to selected
- [22:50] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_011.jpg — reconnect by title
- [25:10] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_012.jpg — auto reconnect by title
- [28:10] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_013.jpg — enter last stamp
- [30:10] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_014.jpg — apchroma demo tree
- [33:35] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_015.jpg — apchroma spectrum tab
- [37:30] tutorials/frames/tool-time-in-nuke-episode-1--stamps-and-apchroma-with-adrian-pueyo/frame_016.jpg — apchroma uv noise

---

## Structured Notes

### Core Technique
**Stamps** (Nukepedia tool by Adrian Pueyo and Alexey Kuchinski): every asset gets an **Anchor** (white node) where it lives, and is used anywhere else through **Wired Stamps** (black nodes) whose inputs are hidden and reconnect themselves. F8 creates a stamp from the selection or opens a selector with nothing selected.

### Summary
This video demonstrates a technique, as a conversation with the tool's author. Stamps replaces long wires and duplicated Reads: assets (plates, renders, cameras, geometry) are collected at the top of the script, each with an anchor, and stamps of them are placed where needed. Every stamp stores its anchor's hash name, so reconnection is safe; there are reconnect-by-title options for pasted pieces, and an auto-reconnect-by-title switch for templates. Scripts still open and stay connected on machines without Stamps installed; only the advanced reconnection needs the tool. The last 13 minutes cover the author's apChroma gizmo (chromatic aberration with a spectrum, and with a UV input acting as an STMap).

### Key Steps
1. The problem: a production comp with all its wires visible, compared with the same comp where connections are hidden behind stamps [frame_000].
2. Workflow before: the plate Read sits in a backdrop `PLATE SHOT (ACES CONVERTED)` and is wired to several places; a Wired Stamp panel shows the tool's buttons (Anchor: show anchor / zoom anchor; Stamps: zoom next / select similar; Reconnect: this / similar / all; Advanced Reconnection) [frame_001].
3. **F8 with nothing selected** opens the **Anchor Stamp Selector** (all / popular / by title) [frame_002]. F8 is contextual: with a node selected it creates a stamp, with nothing selected it searches stamps [transcript 10:46].
4. **Select the Read, F8**: the **New Anchor Stamp** dialog asks for Title (`25MM_BMPCC4K`, taken from the file) and Tags (comma separated, default `2d`) [frame_003].
5. The anchor is created under the Read in the backdrop `STAMPS DEMO (ASSETS ALL AT TOP)`; a wired stamp's panel shows Title, Tags `2d, plate` and Backdrops `STAMPS DEMO (ASSETS ALL AT TOP)` [frame_004].
6. Anchor panel (`Anchor_2315c3ad95`): Stamps: new / select / reconnect / zoom next; with the anchor selected, its hidden wires to all its stamps are drawn across the comp [frame_005].
7. The selector lists anchors **by tag** (`2d`, `plate`) and **by backdrop label** (`STAMPS DEMO (ASSETS ALL AT TOP)`), plus all / popular (sorted by number of stamps) / by title [frame_006, frame_007].
8. A stamp placed in another backdrop (`PLATE SHOT (ACES CONVERTED)`) replaces the long wire; with nothing selected no lines are drawn [frame_008].
9. Advanced Reconnection: **By Title** (this / similar / selected) and **By Selection** (this / similar / selected) [frame_009].
10. Each stamp stores its anchor's real name (`Anchor_2315c3ad95`, a hash) in the `Anchor` field, below it the **auto-reconnect by title** checkbox [frame_010]. The displayed title is not the node name: the hash is the ID, the title is for people [transcript 16:38].
11. Copy-paste between scripts: a `cam` stamp from a friend's comp (feeding `ScanlineRender2`) does not connect to the local `cam` anchor because the hash differs; **reconnect_by_title** fixes it (tooltip: "use this carefully, and only when the normal reconnection doesn't work") [frame_011].
12. **auto_reconnect_by_title**: when pasted, the stamp reconnects by title instead of hash. Tooltip: "Should be off by default. Only use this for setting up templates" (e.g. a grain template with `camera` and `plate` stamps) [frame_012].
13. The selector with several tags (`2d`, `2D`, `Camera`, `cg`, `plate`); popular shows `cam (x3)`; F8 then Enter repeats the last stamp [frame_013; transcript 28:08].
14. apChroma in a bokeh-kernel tree: crop and grade the plate highlight, add chromatic aberration, alpha from luminance, reformat to 128 (kernel as convolve, 256 max), anamorphic option, one black pixel around the edge to keep the kernel bbox [frame_014].
15. apChroma **Spectrum** tab defines the colour ramp; a `Roto3` → `Blur9` drives its **mask** input, img from `Premult2` [frame_015].
16. apChroma as a lens/heat distortion: `Expression1` (UV map) → `Transform4` with `Noise3` as mask → apChroma **uv** input. Settings shown: samples 5, aberration 0.09, compensate 1, monochrome 0, overscan 0, smooth 1, scale 1.04, calculate per-channel alpha on [frame_016].

### Nodes / Tools / Settings
- Stamps (Nukepedia, by Adrian Pueyo and Alexey Kuchinski) [transcript 2:11]; hotkey **F8** [frame_002, frame_003]
- Anchor (white) panel: Title, Tags, Stamps new/select/reconnect/zoom next [frame_005]
- Wired Stamp (black) panel: Title, Tags, Backdrops, Anchor show/zoom, Stamps zoom next/select similar, Reconnect this/similar/all, Advanced Reconnection By Title / By Selection, Anchor (hash), auto-reconnect by title [frame_004, frame_009, frame_010]
- Selector: by tag, by backdrop, all, popular, by title [frame_006, frame_013]
- apChroma: translate, rotate, scale, center, smooth, Create UV Map, samples, aberration, compensate, monochrome, overscan, invert spectrum, calculate per-channel alpha, output distortion matte; inputs img, uv, mask [frame_016]
- Advice: keep all assets in one place at the top so the next artist changes only that place [transcript 28:22]; scripts still work for people without Stamps installed [transcript 2:34]

### Difficulty
Intermediate

### Foundry App & Version
Nuke (with the Stamps and apChroma gizmos from Nukepedia). Version not stated; ACES OCIO config on screen.

### Tags
compositing, gizmo, python-scripting, intermediate

---

## Related Tutorials
- How to use the Postage Stamp Node in Nuke (`how-to-use-the-postage-stamp-node-in-nuke.md`): the built-in version of the same idea, without anchors or reconnection.
- 10 Ways to Organize Your Nuke Script (`10-ways-to-organize-your-nuke-script.md`): hidden-input Dots, the simplest variant.
