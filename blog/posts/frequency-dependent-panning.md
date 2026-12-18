---
title: "Frequency-Dependent Panning: How to Pan Lows and Highs Differently"
description: ""
date: 2026-12-18
---

# Frequency-Dependent Panning: How to Pan Lows and Highs Differently

![Producer auditioning a rhythm guitar mix](https://media.ai-fast-cdn.com/blog-images/organization-30746/1797386576480_Producer-auditioning-a-rhythm-guitar-mix.jpeg)

Frequency-dependent panning gives different parts of the spectrum different pan positions, so the low end of a guitar can sit dead center while its top end spreads to one side. Start with the rule that the research agrees on: keep everything below roughly 200 Hz in the center, and decide the rest of the spectrum by ear. This article covers where to split, how the technique changes what you hear, how to set it up in an ordinary DAW session, and where it goes wrong.

## TL;DR

- Ordinary pan controls move every frequency together. Frequency-dependent (spectral) panning [divides the signal into bands and pans them separately](https://www.production-expert.com/production-expert-1/spectral-pan-frequency-based-panning).
- Leave content below about 200 Hz in the center. Listeners can't localize it well, and a stable center holds the mix together.
- Above that, wide placement of highs is normal. A study of 928 number-one songs found the old idea that higher frequencies should be panned wider [did not hold up](https://joshreiss.github.io/documents/2014/Pestana%20Reiss%20-%20AES53.pdf).
- Panning bands of competing sources to opposite sides can reduce masking, but split filters add phase shifts, so check the result in mono.

## Table of Contents

- [What the technique does that a pan knob can't](#what-the-technique-does-that-a-pan-knob-cant)
- [Why highs and lows behave differently when panned](#why-highs-and-lows-behave-differently-when-panned)
- [Where to split](#where-to-split)
- [Does it fix masking?](#does-it-fix-masking)
- [How the math works, briefly](#how-the-math-works-briefly)
- [Setting it up in an ordinary session](#setting-it-up-in-an-ordinary-session)
- [Adding width to highs with effects](#adding-width-to-highs-with-effects)
- [What to listen for](#what-to-listen-for)
- [Our perspective](#our-perspective)
- [One way to do the effects side](#one-way-to-do-the-effects-side)
- [FAQ](#faq)
- [Sources](#sources)

## What the technique does that a pan knob can't

A standard pan knob applies one gain ratio to the left and right channels, and every frequency in the track follows it. Put a distorted guitar at 70% left and its low-mid weight, its fizz and its pick noise all move together. That's usually fine, but it creates two familiar problems. The bass of the guitar pulls the low end off-center, and the high-frequency detail of two similar guitars fights in the same area of the mix.

Frequency-dependent panning (also called spectral or frequency-based panning) fixes both by treating the bands as separate sources. A typical move is to keep the low part of an instrument in the center and pan the high part to a chosen position, which is exactly how [Production Expert describes it](https://www.production-expert.com/production-expert-1/spectral-pan-frequency-based-panning). The idea is old in the research literature too. Mixing rules gathered by [Perez-Gonzalez and Reiss](https://link.springer.com/article/10.1155/2010/436895) include not panning low-frequency content, partly because frequencies below 200 Hz can't be localized correctly, and placing channels with similar spectral content apart to reduce masking.

If you want the basics of how a single pan position is calculated, our post on [pan law](https://vector-dsp.com/blog/pan-law-explained/) covers what the setting does to level as a sound moves off center.

![What the technique does that a pan knob can't](https://media.ai-fast-cdn.com/blog-images/organization-30746/1797386666064_What-the-technique-does-that-a-pan-knob-can-t.jpeg)

## Why highs and lows behave differently when panned

There's a perceptual reason the same pan setting doesn't sound the same at every frequency. A summary of four studies from 1957 to 1985 on [stereo image as a function of frequency](https://www.pspatialaudio.com/pan_curves.htm) found that for a given level difference between channels, high-frequency sounds localize at a different position than low-frequency ones. At higher frequencies the image drifts toward the louder loudspeaker.

The engineering consequence shows up in automatic mixing research. Mansbridge, Finn and Reiss [scaled pan positions by spectral centroid](https://joshreiss.github.io/documents/2012/MansbridgeFinnReiss-AES133-Autonomoussystemformultitrackstereopositioning.pdf): in a typical drum kit the kick sits in the center, toms and snare are close on either side, and the cymbals go furthest out. Their reasoning is that high-frequency sound diffracts less around the head, so the panning effect has to be larger to be noticed. They also fixed sources below 200 Hz in the center because that region carries little directional information.

Griesinger's work on pan laws adds a wrinkle. The apparent position of a broadband source panned by amplitude is [wider than the sine-cosine law predicts](https://agastache.ch/wp-content/uploads/2023/11/pan_laws.pdf), and the speech band from 700 Hz to 4 kHz dominates the judgment, because the outer ear concentrates energy in a peak around 3 kHz. In practice this means the 1 to 4 kHz region decides where a listener thinks an instrument is. If you want a vocal-like element to feel placed, that's the band whose position you're really choosing.

## Where to split

Three regions come up again and again, and they're a good starting map.

**Below about 200 Hz.** Keep it centered. Tom, Reiss and Depalle's [panning filters](https://joshreiss.github.io/documents/2019/20311.pdf) use a low cut at 200 Hz in their spectral envelope so that low content isn't panned, which preserves a stable center image. Kick, sub and bass guitar live here, and so does the weight of nearly everything else. If you're panning a tom or an off-center keyboard, high-pass the panned copy rather than letting its low end drag to one side.

**Roughly 500 Hz to 2 kHz.** This is where masking is worst and where the choice matters most. The same paper lets a masking metric set panning in this range, so that a masker lands on the opposite side from the track it covers. You can do the same by hand: when a rhythm guitar and a vocal clash around 1 to 2 kHz, put that band of the guitar away from center and keep the vocal's band where it is.

**Above about 2 kHz.** The paper exaggerates panning here, up to maximum width, to spatialize. Pestana and Reiss's study of commercial releases backs the instinct from another angle: apart from content below 200 Hz, [everything is open to wide panning](https://joshreiss.github.io/documents/2014/Pestana%20Reiss%20-%20AES53.pdf), and wide positions make up about a third of all panning decisions. They also checked left-right balance, and the RMS energy difference stayed within 0.8 dB. So go wide with the highs, but keep the two sides roughly even in weight.

![Suggested panning by frequency range](https://media.ai-fast-cdn.com/blog-images/organization-30746/1797386633946_Suggested-panning-by-frequency-range.jpeg)

Those are starting points, not laws. A bass-heavy 808 can need its split higher, and a thin acoustic guitar may be fine with the split at 150 Hz.

## Does it fix masking?

Sometimes, and the best evidence is about two competing tracks. In a study from the University of Huddersfield, listeners [preferred the target track panned left and the masker right](https://eprints.hud.ac.uk/id/eprint/25979/1/JPW%2526CD_AES_Poland_Masking.pdf). The authors note this only works in stereo, where mono compatibility isn't a concern, and that panning both tracks may be wrong when the target is a key element like the lead vocal.

So the verdict for a mixer: use frequency-dependent panning to clear space around the things that aren't the lead. Two pads that both fill 300 Hz to 3 kHz can each own a side in that band. The vocal, kick, snare and bass stay where they are.

Pestana and Reiss took this to its extreme with a [cross-adaptive algorithm](https://dafx14.fau.de/papers/dafx14_pedro_d._pestana_a_cross_adaptive_dynamic_.pdf) that pans each time-frequency bin of each track independently and puts the heaviest bins in non-colliding places. They describe it as an experimental effect, useful for live sound, creative sound design, or dense mixes where you're struggling for clarity, and they report temporal smearing as a side effect. They also found that slow variations gave better results than forcing a strict constraint at every moment. That's worth carrying into manual work: if you automate band positions, move them slowly. Verfaille's [adaptive spectral panning](https://isophonics.net/content/adaptive-spectral-panning.html) similarly says the angle of each frequency bin shouldn't change faster than 20 Hz, or you hear artifacts.

## How the math works, briefly

If you build tools or just like knowing what's under the hood, the two main approaches are easy to separate.

Spectral panning in the Verfaille sense converts a mono signal to stereo by giving [each frequency component its own azimuth](https://isophonics.net/content/adaptive-spectral-panning.html), using a short-time Fourier transform and a constant-power pan law per bin. Chun and Kim's frequency-dependent amplitude panning applies the stereophonic law of sines per bin: they estimate the source direction at each frequency, [compute left and right scale factors](https://www.mdpi.com/2076-3417/6/2/39) for each bin, apply them to the spectral magnitudes, and rebuild the signal with an inverse STFT and overlap-add.

A simpler version is the crossover-style panner. The [Spectral Panner guide](https://mashav.com/sha/praat/scripts/panning-filter.html) describes a raised-cosine crossover where the spectrum below the crossover leans to one side and above it to the other, with a depth control for how far each end moves. At center both channel gains are about −3.01 dB, so left power plus right power stays constant. That constant-power behavior is the same thing you're choosing when you pick a pan law.

## Setting it up in an ordinary session

You don't need a dedicated spectral panner. A split-and-pan chain does the job, and it's the way most engineers do it by hand.

1. **Duplicate the track.** Name the copies Low and High.
2. **Filter each copy.** Low-pass the Low copy and high-pass the High copy at your split, say 200 Hz to start. Use the same filter type and slope on both so the bands rejoin cleanly.
3. **Keep Low in the center.** Leave its pan at zero.
4. **Pan High.** Start at 30 to 50% to one side. Perez-Gonzalez and Reiss note that [8 to 12 dB of level difference](https://link.springer.com/article/10.1155/2010/436895) is already more than enough for a full left or right image, so you rarely need the knob pinned.
5. **Balance the join.** Solo both, then un-solo and listen for a hole or a bump around the crossover. Nudge the split or levels until it disappears.
6. **Check in mono.** Sum the mix and listen. If the instrument gets thinner or hollow around the split, you have a phase problem from the filters.

Step 6 is where this technique usually fails. Any split with filters shifts phase around the crossover, and when the two bands recombine in mono they can partially cancel. Our posts on a [DAW-agnostic frequency split](https://vector-dsp.com/blog/split-frequencies-in-daw/) and on [sample-delay parallel processing](https://vector-dsp.com/blog/mono-compatibility-parallel-processing/) go through how to keep the bands aligned. Also remember that two channels carrying the same signal are not wide: [dual mono vs. stereo](https://vector-dsp.com/blog/dual-mono-vs-stereo/) explains why width needs real differences between sides.

### Worked example: a doubled rhythm guitar

Say you have two rhythm guitar takes, both panned hard left and right, and the mix sounds wide but the center feels empty and the vocal has to fight guitar mids. Split each take at 200 Hz. Pull the low halves toward the center, so the bottom of the guitars supports the kick and bass instead of sitting out at the edges. Leave the high halves wide. Then take the 1 to 2 kHz band of each and pull it in a little, away from the extremes, so the vocal's own band has clear space. You've moved three bands of the same guitars to three different positions, and no single pan knob could have done that.

## Adding width to highs with effects

Panning isn't the only way to put the top of a sound in a different place. Stereo effects can do it as well, if you control which frequencies reach them. A short stereo delay, a chorus or a small reverb applied only to the region above a few kilohertz spreads the air of a part while the body stays put. The same logic holds for tails: a reverb fed with a signal that has its low end removed keeps the room from muddying the center, which we walk through in [frequency-selective reverb](https://vector-dsp.com/blog/frequency-selective-reverb/), and [frequency-specific delay](https://vector-dsp.com/blog/frequency-specific-delay/) does the same for repeats. [Frequency-selective effects with proportional Q](https://vector-dsp.com/blog/frequency-selective-effects/) covers how to set the filter widths so the effect blend sounds even across the range.

This is a different tool from true spectral panning: the effect creates width, and it doesn't relocate the dry signal. But for a lot of mixes it gets you the result you were after, which is a centered foundation with a wider top.

## What to listen for

Judge the result against a few concrete symptoms.

- **A hollow or phasey center in mono.** The split filters are fighting each other. Realign the bands or change the crossover frequency.
- **The instrument seems to be in two places.** The bands are panned too far apart, or the crossover is too steep. Narrow the pan range, or lower the slope so the transition is gradual.
- **A bump or dip at the split point.** The levels of the bands don't sum flat. Rebalance the two copies until the instrument sounds the same when you bypass the split.
- **Highs that flicker or smear.** This shows up with automated or adaptive versions. Slow down the movement, as the Pestana and Reiss and Verfaille results suggest.
- **A lopsided mix.** If you've taken high bands to the left on every instrument, the left side will feel heavier. Mirror the choices across the session.

Compare with and without the split at matched level, on headphones and on speakers. If you can't hear a benefit at normal listening volume, leave it off. The technique earns its place in dense arrangements, and on a sparse acoustic mix a plain pan is usually better.

## Our perspective

> We think frequency-dependent panning is best understood as a routing problem before it's a panning problem. The question to ask is which part of the spectrum should go where, and then which tool lets you send it there without breaking phase.
>
> That's why we care about frequency-specific processing in a single insert. When the split, the per-band processing and the blend live in one place, you stop juggling duplicate tracks, filters on every copy and manual delay compensation, and you spend your time listening to the center and the sides instead. Most of the trouble in hand-built splits comes from the plumbing, and the plumbing is what we design around.
>
> Our advice to mixers is simple: protect the low end, be generous with the highs, move the contested mid band away from the lead, and always sum to mono before you commit.
>
> *Kai*

## One way to do the effects side

If you'd like the effect-based approach from earlier in a single insert, ToneLab runs chorus, distortion, reverb, delay and saturation as five lanes, and each lane has its own EQ. That lets you decide which frequencies feed each effect, for example sending only the upper range to a chorus or delay while the low end stays untouched. You can try it with the free demo, and more about the studio is at [Vector DSP](https://vector-dsp.com).

![Vector-dsp](https://csuxjmfbwmkxiegfpljm.supabase.co/storage/v1/object/public/blog-images/organization-30746/1778694946550_vector-dsp.jpg)

## FAQ

### Is frequency-dependent panning the same as spectral panning?

The two names are used for the same idea: panning different frequency bands to different positions. In the research literature, spectral panning often means each frequency bin gets its own position, while in mixing practice it usually means two or three bands. The goal is the same either way.

### Should bass ever be panned?

As a rule, no. Frequencies below about 200 Hz carry little directional information, and keeping them in the center gives a stable image. If an instrument has to sit off-center, high-pass the panned part so its lows stay in the middle.

### Will it make my mix sound wider?

Usually it makes the top of the mix wider while keeping the center solid, which can feel bigger than panning everything wide. Wide placement is common in commercial releases, and it makes up roughly a third of panning decisions in a study of 928 hit songs. Check the result in mono before you commit.

### Can I use it on a lead vocal?

It's risky. The Huddersfield study warns that panning a key track such as a lead vocal can be inappropriate. Use frequency-dependent panning on supporting parts and leave the vocal centered.

## Sources

- [What Is Frequency-Based Panning? (Production Expert)](https://www.production-expert.com/production-expert-1/spectral-pan-frequency-based-panning)
- [A Real-Time Semiautonomous Audio Panning System for Music Mixing](https://link.springer.com/article/10.1155/2010/436895)
- [Stereo Lab: stereo image as a function of frequency](https://www.pspatialaudio.com/pan_curves.htm)
- [Autonomous system for multitrack stereo positioning (AES 133)](https://joshreiss.github.io/documents/2012/MansbridgeFinnReiss-AES133-Autonomoussystemformultitrackstereopositioning.pdf)
- [Griesinger, pan laws (AES 112)](https://agastache.ch/wp-content/uploads/2023/11/pan_laws.pdf)
- [Tom, Reiss and Depalle, AES Paper 10178](https://joshreiss.github.io/documents/2019/20311.pdf)
- [Pestana and Reiss, Intelligent Audio Production Strategies Informed by Best Practices](https://joshreiss.github.io/documents/2014/Pestana%20Reiss%20-%20AES53.pdf)
- [University of Huddersfield, masking and panning study](https://eprints.hud.ac.uk/id/eprint/25979/1/JPW%2526CD_AES_Poland_Masking.pdf)
- [Pestana and Reiss, a cross-adaptive dynamic spectral panning technique](https://dafx14.fau.de/papers/dafx14_pedro_d._pestana_a_cross_adaptive_dynamic_.pdf)
- [Verfaille, Adaptive spectral panning (Isophonics)](https://isophonics.net/content/adaptive-spectral-panning.html)
- [Chun and Kim, Frequency-Dependent Amplitude Panning](https://www.mdpi.com/2076-3417/6/2/39)
- [Spectral Panner user guide](https://mashav.com/sha/praat/scripts/panning-filter.html)

## Recommended

- [Pan Law Explained: What It Does and Which Setting to Use](https://vector-dsp.com/blog/pan-law-explained/)
- [Frequency Dependent Gating: 5 Setup Steps for Mixes](https://vector-dsp.com/blog/frequency-dependent-gating/)
- [Producers and Engineers: Frequency Selective Effects With Proportional Q](https://vector-dsp.com/blog/frequency-selective-effects/)
- [Stop Phase Problems: DAW Agnostic Frequency Split for Producers](https://vector-dsp.com/blog/split-frequencies-in-daw/)
