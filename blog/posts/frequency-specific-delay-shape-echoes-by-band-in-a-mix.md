---
title: "Frequency-Specific Delay: Shape Echoes by Band in a Mix"
description: ""
date: 2026-12-15
---

# Frequency-Specific Delay: Shape Echoes by Band in a Mix

![Engineer shaping vocal delay repeats in a studio](https://media.ai-fast-cdn.com/blog-images/organization-30746/1797127412758_Engineer-shaping-vocal-delay-repeats-in-a-studio.jpeg)

Frequency-specific delay means one of two things, and mixers use both. In a mix, it usually means controlling which frequencies get echoed, so the repeats of a vocal or guitar carry the highs and mids while the low end stays dry and tight. In DSP, it means a delay whose length changes with frequency, which is what every filter does to some degree and what an allpass filter does on purpose. We cover the mixing version first, because that's where you'll get results this afternoon, then the phase version, because it explains why some processing smears your transients.

## TL;DR

- Echoes pile up fastest in the low end and the harsh upper mids, so EQ the delay's repeats instead of EQ'ing the source.
- A high-cut around the mid-to-upper range on the repeats makes a digital delay behave like tape or bucket-brigade hardware and lets the dry signal stay in front.
- A low-cut on the repeats keeps feedback from building mud under the kick and bass.
- True frequency-dependent delay (group delay) comes from filters and allpass networks. It's small in most plugins, but it can soften attacks when a lot of it stacks up.
- Splitting a signal into bands for separate delay is a separate, heavier job; filtering the repeats gets you most of the benefit with fewer phase side effects.

## Table of Contents

- [Two meanings, one idea](#two-meanings-one-idea)
- [Why you'd filter the repeats](#why-youd-filter-the-repeats)
- [Starting settings by source](#starting-settings-by-source)
- [Setting it up step by step](#setting-it-up-step-by-step)
- [When you split bands first](#when-you-split-bands-first)
- [What group delay does to a signal](#what-group-delay-does-to-a-signal)
- [Allpass filters: delay that's meant to differ by frequency](#allpass-filters-delay-thats-meant-to-differ-by-frequency)
- [Delay time versus phase: a common mix-up](#delay-time-versus-phase-a-common-mix-up)
- [Using it in a mix: a worked case](#using-it-in-a-mix-a-worked-case)
- [Putting it into practice](#putting-it-into-practice)
- [Our perspective](#our-perspective)
- [FAQ](#faq)
- [Sources](#sources)

## Two meanings, one idea

A plain delay is the same for every frequency. Every component of the signal comes out the same number of milliseconds later. In the language of filters, that's a straight-line phase response, and the delay is [constant at all frequencies](https://ccrma.stanford.edu/%7ejos/filters/Group_Delay.html) so a wideband signal arrives in one piece.

Frequency-specific delay breaks that rule in one of two ways.

**In the mix:** you change the level of each frequency region inside the repeats. The delay time stays fixed, say 1/8 note, but the second echo has less low end and less top end than the first. You hear the echoes as a band-limited copy sitting behind the source. This is the version most producers type into a search bar.

**In the signal path:** the delay itself varies with frequency. Lows arrive at one time, highs at another. Julius O. Smith at Stanford calls this [group delay](https://ccrma.stanford.edu/%7ejos/filters/Group_Delay.html), the delay experienced by a narrow group of frequencies around a point on the spectrum. When the phase response isn't a straight line, group delay varies, and the result can smear percussive attacks.

The two meanings meet in feedback delays. Each pass through an EQ in the feedback loop changes both the level and the phase of the repeat, so the tone you choose also nudges timing in a tiny way. That's usually inaudible and often musically good.

## Why you'd filter the repeats

A delay that repeats the full-range source is easy to set up and hard to live with. Three things go wrong.

First, bass. Low frequencies carry the most energy in most mixes, so repeating them stacks energy under the kick and bass guitar. Two or three feedback passes of a vocal with chesty low mids will cloud the verse even if the vocal itself sounds fine.

Second, sibilance and pick noise. Bright consonants and string transients repeat as clicks and hisses, and they're the part of the echo that pulls attention away from the dry signal. A "t" or "s" repeating every 375 ms is distracting.

Third, masking. Echoes landing on top of the next phrase fight with it in the same frequency range. If you narrow the echo to the band the dry part doesn't occupy, the two sit together instead of competing.

An old trick in analog gear explains why it sounds natural: [rolling off the highs on the repeats](https://www.google.com/search?q=understanding+delay+echo+slapback) is what tape echoes and bucket-brigade delays do as a side effect of the medium, and that's the sound producers associate with warm delay. Most delay plugins give you a feedback filter for the same reason. When yours doesn't, put an EQ in the delay's return path.

## Starting settings by source

These are starting points to move by ear, not rules. The numbers come from how the spectrum of each instrument tends to sit.

**Lead vocal.** High-pass the repeats somewhere around 200 to 400 Hz so proximity boost and chest don't build up. Low-pass around 4 to 6 kHz so the "s" sounds fade into the background. Set the delay to a note value that leaves gaps between phrases, then check the repeats in context, not solo.

**Electric guitar.** The body of a distorted guitar lives in the low mids, and it's easy to turn an echo into a wash. Cut under about 150 to 250 Hz on the repeats and take the top off at 3 to 5 kHz. A dotted-eighth delay with a darker echo will fill the space between chords without competing with the pick attack.

**Snare or percussion.** Short delays on drums are where you notice the problem first. A slapback on the full-range snare doubles the crack. Band-limit the repeat to the body of the drum and let the dry hit supply the attack.

**Synth leads and pads.** Use a band-pass on the repeats, narrow enough to make the echo sound like a different texture from the source. This is also where a more aggressive high-cut gets you the washed-out, distant echo.

![Starting delay filter settings across four sources](https://media.ai-fast-cdn.com/blog-images/organization-30746/1797127472041_Starting-delay-filter-settings-across-four-sources.jpeg)

The short-delay regimes behave differently. Dan Ellis's Columbia lecture notes describe how mixing a signal with its delayed copy produces [comb filtering](https://www.ee.columbia.edu/~dpwe/e4896/lectures/E4896-L07.pdf), with the perceptual result depending on time: under about 10 ms you hear phasing, 20 to 100 ms reads as chorus or doubling, and past about 100 ms you hear discrete echoes. Filtering the repeats in the phasing and doubling range changes which frequencies get the comb notches, which is a strong tone-shaping tool in itself.

## Setting it up step by step

1. **Put the delay on a parallel path.** Send the source to the delay with a send or a lane, and keep the dry signal on the original channel. Filtering the echo doesn't touch the dry tone that way.
2. **Pick the time first.** Match the tempo, then adjust by ear until the echo lands in a gap. Do this before any EQ, because a different time makes a different problem.
3. **High-pass the repeats.** Sweep the cut upward until the delay stops adding weight but still sounds like the source. Most vocals and guitars land between 150 and 400 Hz.
4. **Low-pass the repeats.** Sweep down until the echo stops competing with the dry consonants. If the echoes vanish, you went too far; come back up a bit.
5. **Add a gentle midrange dip if the echo masks the dry signal.** A broad cut of a few dB where the dry signal carries its presence lets the source cut through while the echoes remain audible.
6. **Listen in the full mix at low level.** Echoes that disappear when you mute the vocal were only masking it.
7. **Revisit after changing feedback.** Higher feedback means more passes through your filters, so the tone darkens faster than it did at the first setting. Cutting the top by a smaller amount may sound the same with more regeneration.

If your delay lacks filters in the feedback path, you can build the same chain by placing a delay on an aux and EQ on the aux return after it. That works, but the filters then act on the echoes and not inside the loop, so repeats don't get darker with each pass. Having the EQ inside the delay path gives you the progressive darkening; ours is written to work that way. For the broader multiband picture, our write-up on [multiband delay](https://vector-dsp.com/blog/multiband-delay/) goes deeper, and the one on [keeping repeats out of the low end](https://vector-dsp.com/blog/frequency-specific-delay/) shows the filter placements in more detail.

## When you split bands first

Sometimes filtering the echoes isn't enough. You may want a long, wide delay on the highs, a short one on the mids and no delay on the lows. That means splitting the signal into bands and processing each one separately before summing.

Split-band processing comes with phase work. A crossover that divides the signal introduces its own frequency-dependent delay around the split points, and if the bands recombine with a mismatch, you get a notch or a bump at the crossover frequency. Linear-phase crossovers avoid that, but they add a fixed latency that your DAW must compensate for. Minimum-phase crossovers have a smaller latency, but they still have group delay, which peaks near the crossover frequency. Neither is free. Our article on [splitting frequencies in your DAW](https://vector-dsp.com/blog/split-frequencies-in-daw/) walks through how to keep the bands aligned when you do this by hand.

For most delay work you don't need it. Because the repeats are already separate from the dry signal on a parallel path, you can filter them without splitting the source at all, and the dry tone keeps its original phase.

## What group delay does to a signal

Now the other meaning. Every filter you put in a chain, an EQ band for instance, shifts phase, and the shift isn't the same everywhere. The phase delay is the time shift for each sinusoid, and group delay is the slope of the phase curve. For stable IIR filters, like a Butterworth, [group and phase delay vary with frequency and peak near the cutoff](https://www.mathworks.com/help/signal/ug/delay.html). A symmetric linear-phase FIR filter, by contrast, has a constant delay across the spectrum.

Why care? Because Smith notes that a nonlinear phase response alters the relative phase of the components and [normally smears attack transients](https://ccrma.stanford.edu/%7ejos/filters/Group_Delay.html). A single EQ band at moderate settings barely moves the needle. Stack a steep high-pass, a few notches and an allpass-heavy effect on the same track and the transient on a snare or an acoustic guitar pluck can lose some of its snap.

Attacks are where it's most obvious, which ties back to the physics of how a pluck or strike excites a range of frequencies at once. If you're interested in why the first milliseconds of a note carry so much of its identity, [how timbre forms in guitars](https://vintage-guitar-world.com/en/wie-entsteht-klangfarbe-bei-gitarren) shows what's in those milliseconds and why timing between frequency regions matters.

A rough sense of scale helps. In listening tests summarized in the audio literature, group delay differences of a millisecond or two across the midrange sit near the threshold of audibility on sensitive material, such as headphone listening of clicks. Most mixing EQs stay under that. That's why you can pile on EQ in a mix and still get a punchy result, and why a 10 or 20 ms group delay swing, which an aggressive allpass can easily produce, is audible and is used as an effect.

![What group delay does to a signal](https://media.ai-fast-cdn.com/blog-images/organization-30746/1797127485358_What-group-delay-does-to-a-signal.jpeg)

## Allpass filters: delay that's meant to differ by frequency

An allpass filter leaves the level of every frequency alone and changes only the phase. The delay each frequency experiences is the negative slope of that phase curve, so by shaping the curve you can make lows arrive later than highs, or the reverse. A pure delay gives a straight-line phase and comb notches when mixed with the original, while an allpass makes each frequency arrive after a different time. In a tutorial by Luca Spanedda, a first-order allpass with a coefficient of -0.9 [delays lows by about 19 samples while highs pass almost at once](https://lucaspanedda.github.io/jekyll/update/2026/10/04/Thinking-in-phase/).

That's the mechanism behind phasers, the dispersive snap of a "zap" sound and the smeared ring on a kick drum. Canfield-Dafilou and Abel at Stanford's CCRMA treat the group delay curve as a [design surface for effects](https://ccrma.stanford.edu/~kermit/website/papers/groupDelayAPF_DAFx2018.pdf): any mapping from frequency to a time delay defines an allpass filter. Linear trajectories give linear chirps, logarithmic ones give exponential chirps, and stair-stepped or randomized curves give stranger textures. Their examples include adding chords to piano and complex echoes to drums.

The practical takeaway for a mixer: allpass-based effects are frequency-specific delay in the strict sense, and you can use them on purpose to widen a snare or give a vocal a slightly dispersed, vintage edge. Used by accident, as a pile of phase-shifting plugins, the same mechanism takes the life out of your drums.

## Delay time versus phase: a common mix-up

People sometimes read a phase number as a delay. A 90 degree shift at 1 kHz could be 0.25 ms, but it could also be 0.75 ms or 10.25 ms, since a periodic signal repeats and can't tell you how many whole cycles passed. A polarity flip shifts every frequency by 180 degrees and implies a 0.5 ms phase delay at 1 kHz, yet it adds no actual delay, as Etienne Dechamps points out in [his write-up on reasoning about phase](https://factualaudio.com/post/phase/).

So when two tracks sound thin together, don't trust one phase reading at one frequency. Zoom in on the waveforms, line up the transients, and then decide whether flipping polarity or nudging by samples fixes it. That's also the quickest check when you've split a track into bands and recombined it.

## Using it in a mix: a worked case

Take a vocal at 90 BPM with a 1/4-note delay of 667 ms. Dry, the chorus sounds good. With the delay at full range and 35 percent feedback, the second repeat lands on the next phrase and buries the first word.

High-pass the repeats at 300 Hz and the chesty low mids go away, so the echoes sound lighter. Low-pass at 5 kHz and the "s" sounds stop ticking back at you. Now the echoes hold the middle of the voice and nothing else, and they sit behind the dry vocal without a fader move. If the echo still crowds the next line, drop the feedback from 35 to 25 percent and pull the mid dip a little deeper rather than shortening the delay.

Nothing about the dry vocal changed, which is the point. You made the echo smaller in frequency, not smaller in level, and the mix stayed open.

## Putting it into practice

In ToneLab, the ToneLab delay is one of five parallel lanes, alongside chorus, distortion, reverb and saturation, and each lane has its own EQ. That means you can shape what the delay hears, in the same insert as the other effects, without building an aux chain. If you want to hear how that feels on your own material, there's a free demo, and the [licensing page](https://vector-dsp.com/pricing/) has the purchase details.

![Vector-dsp](https://csuxjmfbwmkxiegfpljm.supabase.co/storage/v1/object/public/blog-images/organization-30746/1778694946550_vector-dsp.jpg)

For a closer look at how we think about this kind of processing in general, you can browse the rest of [Vector DSP](https://vector-dsp.com).

## Our perspective

> We built our tools around a simple observation: most mix problems with effects are frequency problems that show up as level problems. The delay is too loud, so you turn it down, and now it's too quiet where you wanted it. The real fix is to decide which frequencies belong in the echo.
>
> That's why we like effects with their own EQ per lane instead of a global filter at the end. The reverb wants a different shape from the delay, and the delay wants a different shape from the saturation. Putting the filter where it applies is faster and sounds more natural than correcting everything on the bus.
>
> We also think producers should know what filters do to timing. Phase isn't a mystery; it's a curve, and its slope is a delay. Once you see it that way, you stop stacking steep filters out of habit and start picking the one that does the job.
>
> *Kai*

## FAQ

### What is the difference between frequency-specific delay and a normal delay?

A normal delay shifts every frequency by the same amount of time. Frequency-specific delay either filters the echoes so only certain bands repeat, or changes the delay time by frequency, as an allpass filter does. In mixing, the first meaning is far more common.

### Does EQ on the delay return add latency?

A standard EQ doesn't add reported latency, but it does shift phase, and its group delay is greatest near the filter's cutoff or center frequency. Minimum-phase filters are no exception: they still have group delay. Linear-phase filters give constant delay but add a fixed latency that the DAW compensates for.

### What frequencies should I cut from delay repeats on vocals?

Start by high-passing the repeats around 200 to 400 Hz and low-passing around 4 to 6 kHz. That removes low-mid buildup and the sibilance that makes echoes tick. Adjust by ear in the full mix.

### Can frequency-dependent delay hurt my drums?

It can if you stack many phase-shifting processes on the same track, since nonlinear phase can smear attack transients. One or two EQ bands won't do it. Check by zooming in on the waveform before and after the chain.

## Sources

- [Group Delay, Julius O. Smith III, CCRMA Stanford](https://ccrma.stanford.edu/%7ejos/filters/Group_Delay.html)
- [Filters & Reverb, E4896 lecture notes, Columbia University](https://www.ee.columbia.edu/~dpwe/e4896/lectures/E4896-L07.pdf)
- [Group Delay and Phase Delay, MathWorks documentation](https://www.mathworks.com/help/signal/ug/delay.html)
- [Thinking in phase, Luca Spanedda](https://lucaspanedda.github.io/jekyll/update/2026/10/04/Thinking-in-phase/)
- [Group delay allpass filter design, DAFx-18, CCRMA Stanford](https://ccrma.stanford.edu/~kermit/website/papers/groupDelayAPF_DAFx2018.pdf)
- [Reasoning about phase, Factual Audio](https://factualaudio.com/post/phase/)

## Recommended

- [Frequency Specific Delay: Keep Repeats Out of the Low End](https://vector-dsp.com/blog/frequency-specific-delay/)
- [Multiband Delay: How It Works and How to Use It in a Mix](https://vector-dsp.com/blog/multiband-delay/)
- [Ducking Delay: What It Is and How to Set It Up in Any DAW](https://vector-dsp.com/blog/ducking-delay/)
- [Delay vs Reverb Order: Which Goes First in a Mix](https://vector-dsp.com/blog/delay-vs-reverb-order/)
