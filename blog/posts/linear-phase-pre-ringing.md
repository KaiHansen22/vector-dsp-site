---
title: "Linear Phase Pre-Ringing: Why Your EQ Rings Before the Hit"
description: ""
date: 2026-11-24
---

# Linear Phase Pre-Ringing: Why Your EQ Rings Before the Hit

![Engineer listening while auditioning an EQ filter](https://media.babylovegrowth.ai/blog-images/organization-30746/1795311248785_Engineer-listening-while-auditioning-an-EQ-filter.jpeg)

Pre-ringing is what a linear phase filter does when you push it hard: it spreads ringing symmetrically around a transient, so some of it lands before the hit. You hear a faint swell or chirp ahead of the attack. It is not a bug in any one plugin. It is the price of keeping every frequency perfectly time-aligned. This guide explains where it comes from, when it is audible, and when linear phase is still the right call in a mix.

## TL;DR

- A linear phase filter has a symmetric impulse response, so whatever ringing it creates after a transient, it also creates before it.
- Pre-ringing grows with narrow Q, low frequencies and sharp transients. A tight low-end boost on a kick is the worst case.
- Minimum phase moves the ringing after the hit, where hearing masks it better, but it adds phase shift and group delay.
- Linear phase earns its place when a filtered signal is summed with an unfiltered copy: parallel chains, band splits, mid/side.
- Judge by ear: solo the kick, A/B both modes at matched level, and widen the band if the low end swells early.

## Table of Contents

- [What pre-ringing actually is](#what-pre-ringing-actually-is)
- [Why it shows up before the sound](#why-it-shows-up-before-the-sound)
- [When you can hear it](#when-you-can-hear-it)
- [Pre-ringing versus post-ringing versus phase shift](#pre-ringing-versus-post-ringing-versus-phase-shift)
- [When linear phase is still the right tool](#when-linear-phase-is-still-the-right-tool)
- [How to check and reduce pre-ringing](#how-to-check-and-reduce-pre-ringing)
- [Where it matters in an effects chain](#where-it-matters-in-an-effects-chain)
- [Perspective](#perspective)
- [One way to put this into practice](#one-way-to-put-this-into-practice)
- [FAQ](#faq)
- [Sources](#sources)

## What pre-ringing actually is

Every filter, when it hits an abrupt signal, rings a little. Feed an EQ a single click (an impulse) and the output is the filter's impulse response: the shape of its ringing in time.

A conventional analog or minimum-phase filter gives a strong initial spike followed by decaying ripples. A linear phase filter is different. [Sound On Sound's glossary](https://www.soundonsound.com/glossary/pre-ringing) describes its spike as preceded by ripples and followed by a symmetrical string of decaying ripples. Those leading ripples are pre-ringing.

The reason is symmetry. Stanford's CCRMA notes that a [linear phase impulse response is symmetric in time](https://ccrma.stanford.edu/%7Ejos/filters/Linear_Phase_Really_Ideal.html), so the ringing splits equally before and after the main pulse. Their write-up also reports that listening tests confirm the pre-ring is audible before a click, with a chirp-like quality, while minimum-phase ringing happens entirely afterward.

![Impulse response timing for two filter types](https://media.babylovegrowth.ai/blog-images/organization-30746/1795311317331_Impulse-response-timing-for-two-filter-types.jpeg)

In plain terms: linear phase means every frequency is delayed by the same amount, so the waveform's shape is preserved. To do that, the filter has to "look ahead" in time. Mastering engineer Mat Leffler-Schulman explains that [a sharp boost at 100 Hz produces 100 Hz oscillation both before and after the transient](https://matlefflerschulman.com/mastering-articles/minimum-phase-linear-phase-eq-mastering), because the filter is symmetric.

## Why it shows up before the sound

Two things combine. First, the filter is long. Second, your DAW compensates for the delay that length causes.

The latency follows from the filter's length. A symmetric linear phase filter has a latency of half its length, and the length is set by the lowest frequency it must resolve. [One worked example](https://tantrumaudio.co.uk/learn/why-linear-phase-correction-costs-latency): at 48 kHz, resolving 10 Hz takes 4,800 samples, about 50 ms of latency. Low frequencies need long filters because their cycles are long. A 60 Hz cycle lasts about 17 ms.

The ringing is already baked into the filtered signal. When the host delays everything else to line up with the plugin's reported latency, the pre-ringing ends up sitting ahead of the original transient. If you want a quick look at how delay and compensation behave in other playback chains, this explainer on [music latency causes and fixes](https://repbeats.com/blog/apple-watch-music-latency) shows the same principle of delay being offset to stay in sync.

## When you can hear it

Pre-ringing is not always audible. Three factors make it worse, and they stack:

1. **Narrow Q.** A narrow filter rings longer.
2. **Low frequencies.** Decay time scales with Q divided by frequency, so a Q of 8 rings far longer at 55 Hz than at 2 kHz.
3. **Transient material.** Kicks, snares, rim shots and plucks have a clean silence before the hit that has nothing to hide the swell.

Here is what measurements look like. Rise Up Mastering [measured a kick through a steep 40 Hz, 48 dB per octave low cut](https://riseupmastering.com/docs/eq-phase-modes/): the linear phase version began moving about 60 ms before the hit, with a slow swell peaking 22 dB below the kick's peak. The minimum-phase version had no pre-ring, but it shifted the low end in time.

So the early swell is quiet relative to the kick, yet it sits in the open. SoundGym explains that hearing masks quiet sounds after a loud one over roughly 100 to 200 ms, while [masking in the other direction barely works](https://www.soundgym.co/blog/item?id=linear-phase-eq-pre-ringing). Minimum-phase post-ringing gets buried by the drum. Linear-phase pre-ringing does not, so it reads as lost definition in the attack.

### A caution against overstating it

Some engineers push back on the idea that pre-ringing is always a problem. One audio engineer points out you cannot conclude it sounds unnatural without checking the specific filter and signal: a [12 dB, Q 100 peak at 500 Hz on a rim shot rings audibly, while a gentle 3 dB dip at 100 Hz on a bowed cello does not](https://www.tonmeister.ca/wordpress/2022/07/09/filters-and-ringing-part-9/). Gentle, wide moves on sustained material are usually safe. Your ears on your material decide.

## Pre-ringing versus post-ringing versus phase shift

These three get mixed up, so separate them.

- **Post-ringing** happens after the transient, at the filter's center frequency. Leffler-Schulman notes the ear tolerates it better because sound decaying after an event is natural, so it reads as resonance or color rather than something unnatural.
- **Pre-ringing** is energy ahead of the transient. Nothing in the physical world does that, which is why it can sound odd.
- **Phase shift in minimum phase** is causal: energy is delayed, never anticipated. Different frequencies arrive at slightly different times, which changes the shape of the transient. People call that smearing.

Minimum-phase filters are not free of delay. They have group delay, meaning the time shift varies with frequency, strongest near the filter's center. It is small compared with a linear phase filter's latency, but it is not zero, and it is why a minimum-phase boost can change how a kick's low end lines up with its click.

Which is worse? The research is mixed. A 2023 AES Europe study on loudspeaker crossover filters found [no statistically significant difference in impairment between minimum-phase group delay and linear-phase pre-ringing](https://aeseurope2023.sched.com/event/1Ko4d/perception-of-time-distortions-caused-by-loudspeaker-crossover-filters) for mono headphone playback. On percussion specifically, David Mellor's snare demonstration found that [with a steep low cut, linear phase makes the lows swoop up before the attack](https://www.audiomasterclass.com/blog/the-difference-between-minimum-phase-and-linear-phase-eq-on-transient-signals-such-as-snare-drum), and he judged minimum-phase smearing less significant than pre-ringing on percussive sounds.

## When linear phase is still the right tool

The case for linear phase is not that it sounds better in isolation. It is about what happens when signals are summed.

If you split a signal into two paths, process one and recombine, a minimum-phase filter on one path shifts its phase relative to the other. The two copies no longer line up, and parts of the spectrum cancel or comb. Rise Up Mastering identifies [parallel paths as the strongest case for linear phase](https://riseupmastering.com/docs/eq-phase-modes/): an EQ on the wet path of parallel distortion, multiband splits, or EQ on one side of a mid/side pair. SoundGym gives the textbook example: [EQing one mic of a multi-mic drum kit](https://www.soundgym.co/blog/item?id=linear-phase-eq-pre-ringing), where it will be summed with unfiltered mics.

That is the same phase logic we cover in our posts on [parallel EQ and phase](https://vector-dsp.com/blog/parallel-eq/) and on [splitting frequencies in a DAW without phase problems](https://vector-dsp.com/blog/split-frequencies-in-daw/). If you are building band splits with linear phase crossovers, we also walk through the cost in [linear phase crossovers and the 40 ms latency to plan for](https://vector-dsp.com/blog/linear-phase-crossover/).

### A quick decision guide

| Situation | Lean toward | Why |
|---|---|---|
| Narrow boost or steep cut on a kick, snare or rim | Minimum phase | Post-ringing is masked by the hit |
| Wide, gentle shaping on a sustained pad or vocal | Either | Little ringing at low Q |
| EQ on one path of a parallel chain | Linear phase | Keeps the summed copies aligned |
| EQ on one mic of a multi-mic source | Linear phase | Avoids comb filtering against the other mics |
| Tracking or monitoring in real time | Minimum phase or zero latency | Long latency makes overdubbing impractical |

That last row matters. SoundGym notes that [200 ms of latency makes overdubbing impossible](https://www.soundgym.co/blog/item?id=linear-phase-eq-pre-ringing), so linear phase belongs on the mix bus and parallel paths, not in the headphone feed.

## How to check and reduce pre-ringing

You do not need a measurement rig. A few habits are enough.

1. **Solo the kick or bass bus.** Play a hit after a gap of silence. Silence is when nothing masks the swell.
2. **A/B both phase modes at matched level.** A louder version always sounds better, so match gain first, then let the transient decide.
3. **Widen the band.** Lowering Q is the most effective fix. A broader filter rings less and for a shorter time. Leffler-Schulman's mastering example is instructive: switching phase mode only moved the shimmer from after the hits to before them, and the real fix was a less aggressive filter. In his words, filter aggressiveness is the variable and phase mode follows from it.
4. **Lower the filter resolution** if your EQ offers it and you must use linear phase on transients. Shorter filters trade low-end precision for less pre-ring.
5. **Move the problem.** If a narrow low boost needs linear phase just to stay aligned, consider restricting the move to a parallel path where the dry signal carries the transient.

A note on the theory: CCRMA points out that because forward masking is stronger than backward masking, the ideal filter would put only a tiny, inaudible amount of ringing before the pulse and the rest after it. That is the logic behind mixed-phase designs, and it is why neither pure mode is the final word.

## Where it matters in an effects chain

Pre-ringing is easiest to discuss on a mix EQ, but the same logic applies to every frequency-specific move in a mix.

Take delay. If you carve the low end out of the repeats with a steep filter, a minimum-phase filter keeps the echo's first transient clean; a long linear phase filter on a low cut can blur it. Our post on [frequency specific delay](https://vector-dsp.com/blog/frequency-specific-delay/) covers keeping repeats out of the low end.

Take distortion. EQ before a clipper changes what gets clipped, so the filter's behavior on transients feeds directly into the harmonics you create. We cover that in [EQ before distortion](https://vector-dsp.com/blog/eq-before-distortion/).

Take reverb and chorus. Their tails are soft and sustained, so pre-ringing from a gentle EQ on the return is rarely a concern. A steep low cut on a reverb return is usually safe to run in either mode because the source has no sharp attack to expose it. The trouble starts when you split a dry transient from a wet path and the two need to stay phase-aligned. That is a parallel routing question, covered in [parallel effects routing](https://vector-dsp.com/blog/parallel-effects-routing/).

![Where it matters in an effects chain](https://media.babylovegrowth.ai/blog-images/organization-30746/1795311291250_Where-it-matters-in-an-effects-chain.jpeg)

It also helps to know how far the audibility claims go. Cirrus Logic's engineers explain that [pre-ringing sounds unnatural because you hear an effect before its cause](https://www.cirrus.com/technology-insights/2025/euphonics-testing), and that excessive ringing blurs short transients across each other. Converter filters have mostly solved this with very low passband ripple, so the issue you will meet in a mix is nearly always your own EQ settings, not your interface.

## Perspective

> We design effects around one idea: each frequency region of a sound deserves its own treatment, and the treatment should not wreck the part of the signal you want to keep.
>
> Pre-ringing is a good test of that idea. The mistake we see in the way people talk about phase is treating it as a quality ranking, with linear phase on top. It is a trade. Linear phase keeps summed paths aligned and costs you latency and early ringing. Minimum phase keeps transients clean and costs you group delay. Neither wins everywhere.
>
> What we do care about is making the trade rarely matter. Move the filter's job into the lane where it belongs, keep Q proportional to the frequency so low bands are not asked to ring like high bands, and use a gentle slope where a steep one is not needed. When every band of an effect has its own EQ, you can shape the wet signal without a separate, aggressive filter on the whole mix, and the transient on the dry side is left alone.
>
> That is the thinking behind our post on [frequency selective effects with proportional Q](https://vector-dsp.com/blog/frequency-selective-effects/): fewer extreme settings, less ringing to worry about, and a mix that reads cleanly at the attack.
>
> *Kai*

## One way to put this into practice

If you want per-effect EQ without building a routing maze in your DAW, ToneLab runs five lanes (chorus, distortion, reverb, delay and saturation) inside one insert, and each lane has its own EQ. That lets you keep lows out of a delay or shape a distortion lane's input without a hard filter on the whole signal. It is a one-time license at 73.99 USD, listed on our [pricing page](https://vector-dsp.com/pricing/), and you can hear how it behaves on your own drums with the free demo.

![Vector-dsp](https://csuxjmfbwmkxiegfpljm.supabase.co/storage/v1/object/public/blog-images/organization-30746/1778694946550_vector-dsp.jpg)

## FAQ

### What is meant by linear phase?

A linear phase filter delays every frequency by exactly the same amount, so the waveform keeps its shape. It achieves this with a symmetric impulse response, which is also why it rings before and after a transient. The cost is latency, which grows as the filter resolves lower frequencies.

### Does minimum phase EQ avoid pre-ringing completely?

Yes, a minimum-phase filter rings only after the signal. It is not delay-free, though: it has frequency-dependent group delay and phase shift, which can change how a transient is shaped. Post-ringing is also generally easier on the ear because the hit masks it.

### When is pre-ringing most audible?

When you combine a narrow Q, low frequencies and a sharp transient, such as a tight low boost on a kick after a moment of silence. Wide, gentle moves on sustained sounds seldom produce anything you can hear. Solo the source, A/B both modes at matched level and trust what you hear.

### Why use linear phase at all, if it rings early?

Because of summing. When a filtered path is mixed with an unfiltered copy, as in parallel processing, band splits or multi-mic sources, minimum-phase shifts can cause cancellation. Linear phase keeps the copies aligned, so the extra latency and the risk of pre-ring are the cost of that alignment.

## Sources

- [Pre-ringing, Sound On Sound glossary](https://www.soundonsound.com/glossary/pre-ringing)
- [Linear Phase Audio Filters, Stanford CCRMA](https://ccrma.stanford.edu/%7Ejos/filters/Linear_Phase_Really_Ideal.html)
- [What Your EQ Is Doing to Time, Mat Leffler-Schulman](https://matlefflerschulman.com/mastering-articles/minimum-phase-linear-phase-eq-mastering)
- [Why linear phase correction costs latency, Tantrum Audio](https://tantrumaudio.co.uk/learn/why-linear-phase-correction-costs-latency)
- [Music latency causes and fixes, Repbeats](https://repbeats.com/blog/apple-watch-music-latency)
- [Linear phase, natural phase, zero latency, Rise Up Mastering](https://riseupmastering.com/docs/eq-phase-modes/)
- [Your Linear Phase EQ Rings Before the Drum Hits, SoundGym](https://www.soundgym.co/blog/item?id=linear-phase-eq-pre-ringing)
- [Filters and Ringing Part 9, tonmeister.ca](https://www.tonmeister.ca/wordpress/2022/07/09/filters-and-ringing-part-9/)
- [Perception of Time Distortions Caused by Loudspeaker Crossover Filters, AES Europe 2023](https://aeseurope2023.sched.com/event/1Ko4d/perception-of-time-distortions-caused-by-loudspeaker-crossover-filters)
- [Minimum-phase and linear-phase EQ on snare drum, Audio Masterclass](https://www.audiomasterclass.com/blog/the-difference-between-minimum-phase-and-linear-phase-eq-on-transient-signals-such-as-snare-drum)
- [What You Hear Is What You Get, Cirrus Logic](https://www.cirrus.com/technology-insights/2025/euphonics-testing)

## Recommended

- [EQ Before Distortion: How Pre-EQ Shapes What Gets Clipped](https://vector-dsp.com/blog/eq-before-distortion/)
- [Parallel EQ: Three DAW Routes, but Phase Comes First](https://vector-dsp.com/blog/parallel-eq/)
- [Stop Phase Problems: DAW Agnostic Frequency Split for Producers](https://vector-dsp.com/blog/split-frequencies-in-daw/)
- [Linear Phase Crossovers for Engineers: Plan for 40 ms Latency](https://vector-dsp.com/blog/linear-phase-crossover/)
