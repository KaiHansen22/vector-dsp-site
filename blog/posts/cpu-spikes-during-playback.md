---
title: "CPU Spikes During Playback: Find the Plugin That Causes Them"
description: ""
date: 2026-12-08
---

# CPU Spikes During Playback: Find the Plugin That Causes Them

![Producer troubleshooting a playback glitch in a studio](https://media.ai-fast-cdn.com/blog-images/organization-30746/1796520668197_Producer-troubleshooting-a-playback-glitch-in-a-studio.jpeg)

A project plays fine for two minutes, then the meter jumps at the chorus and you get a click or a dropout. That pattern almost always points at something in the mix: a reverb tail, a feedback delay, an oversampled distortion or a stack of duplicated effect chains that all get busy at the same moment. The fix is to find which instance is spiking, give the audio engine more headroom, and rebuild the heavy parts of the chain so you aren't running the same work five times.

## TL;DR

- Note where in the song the spike happens. A spike tied to one section means a plugin or a note-count problem, not a sick computer.
- Start with a 256-sample buffer and go up if clicks continue, but stay at or below 1024 samples.
- Bypass effects one at a time, starting with reverbs, delays and anything that oversamples, to find the rogue one.
- Freeze or bounce heavy effect tracks you're done editing, and replace duplicated parallel chains with one insert.
- Remote or screen-shared sessions can produce audio problems that look like CPU trouble.

## Table of Contents

- [Read the spike before you chase it](#read-the-spike-before-you-chase-it)
- [Buffer size: the cheapest thing to try](#buffer-size-the-cheapest-thing-to-try)
- [Which effects cost the most](#which-effects-cost-the-most)
- [Find the rogue instance by elimination](#find-the-rogue-instance-by-elimination)
- [Stop running the same chain five times](#stop-running-the-same-chain-five-times)
- [Sessions over remote desktop](#sessions-over-remote-desktop)
- [Our view: fewer instances, more intent](#our-view-fewer-instances-more-intent)
- [One way to build it in one insert](#one-way-to-build-it-in-one-insert)
- [Keeping spikes out of future sessions](#keeping-spikes-out-of-future-sessions)
- [FAQ](#faq)
- [Sources](#sources)

## Read the spike before you chase it

The first useful question is where it happens. If the meter sits low for a verse and jumps every time the full band comes in, you're looking at load that depends on what the song is doing. If it spikes at random, even on an empty project, the cause is probably outside your session and this article won't help much.

Sound on Sound's Martin Walker points out that [clicks at a particular point in a song](https://www.soundonsound.com/techniques/eradicating-pc-audio-clicks-pops) are often caused by synths playing more simultaneous notes than you expected, for example 30 to 40 notes with a sustain pedal held down. He also notes that a rogue plug-in can produce processing spikes too quick to show on a CPU meter. That second point matters: you can hear a dropout, look at the meter, see 40%, and conclude nothing is wrong. The meter averages. The audio engine doesn't. One block of audio that takes too long to compute is enough to produce a click.

So treat the audible glitch as the real measurement. Loop the exact bars where it happens, and make the loop short, four to eight bars, so you can repeat the test quickly.

## Buffer size: the cheapest thing to try

Playback clicks happen when the audio buffer runs empty before the next block of processed audio arrives. A bigger buffer gives your plugins more time per block, which absorbs short spikes. Walker recommends [starting at 256 samples](https://www.soundonsound.com/techniques/eradicating-pc-audio-clicks-pops), about 6 ms at 44.1 kHz, and raising it if clicks continue. He advises against going past 1024 samples, because the overhead stops improving and some interfaces get erratic timing at very long latencies.

While mixing, latency matters far less than it does when you're tracking. You're not playing through the DAW, so a large buffer costs you nothing audible. If you're tracking and mixing in the same session, our notes on [how buffer size affects latency and CPU load](https://vector-dsp.com/blog/buffer-size-for-recording/#how-does-buffer-size-affect-latency-and-cpu-load) and on [when to change buffer settings during a session](https://vector-dsp.com/blog/buffer-size-for-recording/#when-should-you-change-buffer-settings-during-a-session) cover the switch from tracking to mixing. If you want the arithmetic, there's a short walk-through of [calculating latency from buffer size](https://vector-dsp.com/blog/buffer-size-for-recording/#how-do-you-calculate-recording-latency-from-buffer-size), and a summary of [settings for tracking, mixing and MIDI](https://vector-dsp.com/blog/buffer-size-for-recording/#best-buffer-size-settings-for-tracking-mixing-and-midi).

A bigger buffer treats the symptom. If you need 1024 samples just to survive a chorus, something in the chain is expensive, and the next sections are about finding it.

![Buffer size: the cheapest thing to try](https://media.ai-fast-cdn.com/blog-images/organization-30746/1796520733576_Buffer-size-the-cheapest-thing-to-try.jpeg)

## Which effects cost the most

Not all effects load the processor equally, and the expensive ones tend to be the ones you use on busses and sends, where they process a lot of material at once.

**Reverb.** Algorithmic and convolution reverbs both do heavy work, and the cost doesn't stop when the source goes quiet, because the tail keeps being computed. Long decay times and high-quality modes raise the load. If every vocal, guitar and snare track has its own reverb instance, you're paying that price a dozen times over. One shared reverb on a send is the older and still better habit.

**Delay.** A plain delay is cheap. A delay with heavy feedback, filtering inside the loop, modulation and a diffuse tail is not. When the feedback path decays into very quiet values, some processors slow down handling tiny numbers (this is called denormal handling, and it's a known cause of CPU spikes after a sound stops). If the spike appears just after a phrase ends, look at delays and reverbs first.

**Chorus.** Chorus is modest on its own, but multi-voice choruses on many tracks add up, and each voice has its own modulated delay line.

**Distortion and saturation.** Nonlinear processing creates harmonics that can fold back as aliasing, so well-built plugins run oversampling or use anti-aliasing techniques. Oversampling at 4x or 8x multiplies the work per block. A "high quality" or "render quality" switch is often the difference between a plugin that behaves and one that spikes. If you want to know whether the extra cost is buying you anything, our [993 Hz aliasing test](https://vector-dsp.com/blog/avoid-aliasing-in-plugins/) shows how to check it by ear and by analyzer. Many plugins let you run low oversampling while mixing and switch it up for the final bounce.

![CPU cost drivers across four audio effects](https://media.ai-fast-cdn.com/blog-images/organization-30746/1796520693987_CPU-cost-drivers-across-four-audio-effects.jpeg)

A useful rule while diagnosing: don't change everything at once. Reduce one thing, play the loop, and see whether the glitch moves.

## Find the rogue instance by elimination

The method Walker describes is simple and it works: [disable plugins and soft synths one at a time](https://www.soundonsound.com/techniques/eradicating-pc-audio-clicks-pops) until the problem stops. Do it in an order that saves time.

1. Loop the bars where the glitch happens.
2. Bypass all effects on the master and group busses. If the glitch disappears, the cost is in the bus chain.
3. Bring them back one at a time, reverbs and delays first, then anything oversampled.
4. If busses are clean, solo groups of tracks. A group that glitches on its own has a heavy instrument or a stack of inserts.
5. For software instruments, check polyphony and release tails. A pad with a long release and a held pedal can stack more voices than you realize.
6. Once you find the heavy instance, lower its quality mode, shorten its tail or replace it with a send-based version.

Write down what you found. Most producers end up with the same two or three offenders across projects, and knowing them in advance saves an hour.

## Stop running the same chain five times

The most common source of avoidable load in a mix is duplication. You want a bright, wide reverb on the high end of a guitar bus but a dark short one on its low mids. So you make two sends, put an EQ before each reverb, and add a third parallel path for distortion on just the upper mids. Now one bus runs three effects, three EQs, and probably a few extra routing hops. Multiply that by drums, vocals and synths.

There are three ways to cut the load without losing the sound:

- Share effects. One reverb on a send serves every track that needs it. Pre-filter the send with an EQ instead of making a new reverb for each tone.
- Commit what's finished. Freeze or bounce tracks you won't edit again. A printed reverb tail costs almost nothing to play back.
- Consolidate parallel processing. Instead of splitting a bus into duplicated chains, use a single insert that applies different effects to different frequency regions.

The third point is where design matters. Frequency-specific parallel processing means each effect works only on the band it's meant for: chorus on the highs, saturation on the low mids, reverb on a filtered slice. Done with separate tracks, it's a routing project. Done inside one insert, it's a single plugin on the channel, and you can audition and bypass the whole thing at once.

When you use filters to split bands, keep in mind that even minimum-phase filters aren't free of delay: they have group delay, which varies with frequency. For parallel paths that get summed back with a dry signal, that delay can change the way the blend sounds, so listen in mono and flip each path's polarity to check the sum before you commit.

## Sessions over remote desktop

If you mix on one machine and control it from another, glitches can come from the remote connection rather than the audio engine. Screen capture and video encoding take processor time, and the sound you hear may drift or stutter even when the DAW is fine. Our readers sometimes mix this up with plugin trouble, so it's worth ruling out. There's a good explanation of [audio desync over remote desktop](https://blog.kinodesk.net/blog/audio-desync-remote-desktop) and its causes. A quick test: play the same loop at the machine itself. If it's clean there, the session is fine.

On a Mac, dropouts have their own checklist; ours for [Apple Core Audio dropouts](https://vector-dsp.com/blog/apple-core-audio-dropouts/) is a good place to continue.

## Our view: fewer instances, more intent

> Most CPU trouble in a mix comes from habit. We reach for a new instance every time we want a new tone, and the project fills up with copies of the same reverb, EQ and distortion, each waiting for the chorus to arrive so it can all spike together.
>
> We build Vector DSP plugins around the opposite idea. One insert, several lanes, each lane with its own EQ, so a bus can get a darker reverb, a brighter chorus and a harder saturation without a maze of sends and duplicates. We design for real-time performance and low latency using industry-standard frameworks, because a plugin that glitches under load isn't something you can trust in a session.
>
> Frequency-specific, parallel processing is a mixing technique first and a tool second. You can do it with sends, filters and patience. What we've tried to do is make it a single move, so the time you'd spend on routing goes into listening.
>
> *Kai*

## One way to build it in one insert

If you want the multi-lane approach without wiring it up yourself, ToneLab puts five lanes (chorus, distortion, reverb, delay and saturation) in one insert, each lane with its own EQ. It's a [one-time $73.99 license](https://vector-dsp.com/pricing/), and there's a free demo to try on your own bus.

![Vector-dsp](https://csuxjmfbwmkxiegfpljm.supabase.co/storage/v1/object/public/blog-images/organization-30746/1778694946550_vector-dsp.jpg)

## Keeping spikes out of future sessions

A few habits prevent most repeat trouble. Set a larger buffer the moment you start mixing, and drop it only when you track. Keep reverb and delay on shared sends. Choose a lower oversampling or quality mode while you work and raise it for the final render. Freeze instruments with long tails once the part is final. And when you add a new plugin, play the loudest, busiest section of the song before you decide it's fine, since that's where it will fail first. For the click-and-pop side of the story, see our explanation of [why clicks happen at low buffer sizes](https://vector-dsp.com/blog/buffer-size-for-recording/#why-do-clicks-and-pops-happen-at-low-buffer-sizes).

## FAQ

### Why does my CPU spike only at one part of the song?

That part is doing more work than the rest. More notes are sounding at once, a reverb tail is overlapping with a delay, or a bus is processing many tracks at the same time. Loop it, bypass effects one at a time and the heavy one will show itself.

### Is a CPU spike normal if the meter never reaches 100%?

Yes, it can still cause a click. A very short spike can be too fast to register on the meter, as [Sound on Sound notes](https://www.soundonsound.com/techniques/eradicating-pc-audio-clicks-pops), while still being long enough to miss a buffer deadline. Trust your ears and the looped test.

### What buffer size should I use while mixing?

Start at 256 samples and raise it when clicks continue, but don't go beyond 1024 samples, per the same article. Since you aren't monitoring live input while mixing, a longer buffer won't hurt you.

### Does oversampling cause CPU spikes?

Higher oversampling multiplies the work for each block, so a distortion or saturation set to its top quality mode on several tracks can overload the engine. Lower the setting while you mix and raise it for the final bounce.

## Sources

- [Eradicating PC Audio Clicks & Pops, Sound on Sound](https://www.soundonsound.com/techniques/eradicating-pc-audio-clicks-pops)
- [Audio Desync in Remote Desktop: Causes and Fixes](https://blog.kinodesk.net/blog/audio-desync-remote-desktop)

## Recommended

- [Stop Cubase Plugin Latency Fast With a 5 Step CDC Checklist](https://vector-dsp.com/blog/cubase-plugin-latency-fix/)
- [3 Engineer Tested Steps to Fix Apple Core Audio Dropouts for DAW Users](https://vector-dsp.com/blog/apple-core-audio-dropouts/)
