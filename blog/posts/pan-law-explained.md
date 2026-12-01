---
title: "Pan Law Explained: What It Does and Which Setting to Use"
description: ""
date: 2026-12-01
---

# Pan Law Explained: What It Does and Which Setting to Use

![Engineer adjusting a stereo pan control](https://media.ai-fast-cdn.com/blog-images/organization-30746/1795915966325_Engineer-adjusting-a-stereo-pan-control.jpeg)

Pan law is the rule your DAW or console uses to set the level in each speaker as a mono source moves across the stereo field. The number in its name (0, -3, -4.5 or -6 dB) is how far the signal drops at center compared with a hard pan. Pick it once, before you start balancing, and your pan moves stop changing how loud things feel.

We design plugins for mixing engineers, so this comes up constantly in our own sessions: a vocal that gets louder when you pull it toward the middle, or a session rebuilt in another DAW that feels punchier for no obvious reason. Both usually trace back to the pan law.

## TL;DR

- Pan law is the level drop applied at center so a mono source does not get louder as you pan it toward the middle.
- -3 dB keeps perceived level steady on stereo speakers. -6 dB keeps level steady when the mix is summed to mono. -4.5 dB is the compromise between them.
- The setting only matters when a source moves or when you compare sessions. For a static pan you balance by ear anyway.
- Choose a law before mixing, document it with the session, and never change it halfway through.
- Pan law does not fix mono problems that come from phase. That is a separate issue.

## Table of Contents

- [Why panning changes loudness at all](#why-panning-changes-loudness-at-all)
- [The math behind linear and constant-power panning](#the-math-behind-linear-and-constant-power-panning)
- [The common values side by side](#the-common-values-side-by-side)
- [Which setting should you use?](#which-setting-should-you-use)
- [When pan law matters and when it doesn't](#when-pan-law-matters-and-when-it-doesnt)
- [Pan law across DAWs](#pan-law-across-daws)
- [How to check your own pan law](#how-to-check-your-own-pan-law)
- [Common panning mistakes](#common-panning-mistakes)
- [Pan law and the effects you pan](#pan-law-and-the-effects-you-pan)
- [Our perspective](#our-perspective)
- [One way to do band-specific effects](#one-way-to-do-band-specific-effects)
- [FAQ](#faq)
- [Sources](#sources)

## Why panning changes loudness at all

Take a mono track and send it to only the left speaker. You hear it from one side. Now move it to center: the same signal plays from both speakers. Two identical signals reaching your ears add up, and the result is louder than one speaker alone. According to [Sound On Sound's Hugh Robjohns](https://www.soundonsound.com/sound-advice/q-what-pan-law-setting-should-use), acoustic summation of two identical signals in a room adds about 3 dB, while electrical addition of two identical signals (a mono sum) adds 6 dB.

Without compensation, then, a source would swell as you swept it from the edge to the middle. Pan law pulls the center level down so the swell does not happen. It was never a single standard: [Craig Anderton traces it](https://www.harmonycentral.com/articles/recording/the-truth-about-panning-laws-r501/) to analog mixers whose log-taper pan pots dropped the center by 3 dB, and different manufacturers made different choices afterward.

A quick sense of scale: 3 dB is a doubling of acoustic power, but you need about 10 dB more for something to sound twice as loud, as [Understanding Audio](https://understandingaudio.com/how-to-use-pan-law/) points out. So a 3 dB swell is noticeable as a shift in balance, not as a dramatic jump. Across a whole mix of centered and panned parts, though, those small shifts add up.

## The math behind linear and constant-power panning

The pan law is just a gain curve. Two extremes define the space.

**Linear panning.** The left and right gains add up to 1, so at center each channel sits at 0.5. Power adds as the square of amplitude (0.5² + 0.5² = 0.5), so the center plays 3 dB softer in power terms than a hard pan. [Carnegie Mellon's pan-law reading](https://www.cs.cmu.edu/~music/icm-online/readings/panlaws/) calls this the hole-in-the-middle effect.

**Constant-power panning.** The gains follow cosine and sine curves, so the squares always add to 1 and total power stays the same at every position. At center each channel is 0.71, which is -3 dB. Compared with linear panning, the center is 3 dB higher.

![Pan-law gain curves across stereo position](https://media.ai-fast-cdn.com/blog-images/organization-30746/1795916013946_Pan-law-gain-curves-across-stereo-position.jpeg)

**The -4.5 dB law.** The same reading describes it as the geometric mean of the two: center gain is 0.59 per channel, center power is -1.5 dB, and if amplitudes add in a mono sum, the center is boosted 1.5 dB.

## The common values side by side

This table shows what each setting does to a mono source at center, compared with the same source hard-panned. Values follow from the gain math above.

| Pan law | Gain per channel at center | Center vs. hard pan, stereo speakers | Center vs. hard pan, mono sum |
|---|---|---|---|
| 0 dB | 1.00 | +3.0 dB | +6.0 dB |
| -3 dB (equal power) | 0.71 | 0.0 dB | +3.0 dB |
| -4.5 dB | 0.59 | -1.5 dB | +1.5 dB |
| -6 dB (linear) | 0.50 | -3.0 dB | 0.0 dB |

Read the -3 dB row like this: on speakers in a room, the center and the edges feel equally loud. Fold the mix to mono and the center comes out 3 dB hotter than the hard-panned parts. The -6 dB row is the mirror image: perfect in mono, a bit hollow in the middle on speakers.

A worked example from [Skippy Studio's walkthrough](https://skippystudio.nl/2024/12/the-law-of-panning-it-is-not-as-simple-as-it-looks/): a guitar at -5 dBFS panned hard left measures 100 dB SPL at the listening position. Move it to center with no compensation and the acoustic sum reads 103 dB SPL. Only the -6 dB law is mono compatible, -3 dB gives constant perceived stereo level, and -4.5 dB accepts a barely audible +1.5 dB mono increase in exchange for a -1.5 dB stereo decrease.

Some DAWs also express this as a different convention. Ableton's approach, per the [We Are The Music Makers summary](https://wearethemusicmakers.co/learn/stereo-width-and-panning) of its manual, is constant-power with the center at 0 dB and the hard pans raised 3 dB. The relationship between center and edges is the same as -3 dB; the reference level is shifted instead.

## Which setting should you use?

The honest answer is that it depends on how people will hear your mix.

- **-3 dB** is the most common default and the one [Anderton still uses](https://www.harmonycentral.com/articles/recording/the-truth-about-panning-laws-r501/), partly because nearly every host offers it. It suits mixes heard mainly on stereo speakers and headphones.
- **-4.5 dB** is the reasonable compromise. It was used on SSL consoles, which were expected to sit in well-tuned rooms. [Wikipedia's panning-law entry](https://en.wikipedia.org/wiki/Panning_law) notes Yamaha digital consoles took the 3 dB route instead.
- **-6 dB** is mathematically right if the mix will be summed to mono, but in most real rooms the center sounds a little low.
- **0 dB** leaves the pan law off. Centered sources are loudest, which can be useful for specific workflows but means every pan move changes level.

Why do the experts disagree? Stanford's [Julius O. Smith explains](https://ccrma.stanford.edu/%7Ejos/sasp/Panning_Problem.html) that only low frequencies combine coherently from both speakers at each ear. For those, 1/2 gains are right. For uncorrelated content, the energy-preserving value is 1/√2. The correct center gain depends on listening geometry and frequency content, and in practice 1/√2 is used because the listener may be anywhere. [Jeff Vautin's analysis](https://jeffvautin.com/2015/03/computing-panning-curves/) suggests an ideal law would shift from -6 dB for correlated lows to -3 dB for uncorrelated highs, with -4.5 dB as the in-between guess.

That low-versus-high split is a frequency-specific problem, which is why it interests us. The center of a mix behaves differently by band, and a single broadband gain rule can only be a compromise.

### Your room matters

The more your listening position behaves like an ideal stereo triangle, the more correlated the two channels are at your ears, and the more a deeper law such as -4.5 dB makes sense. In a reflective, untreated room, reflections decorrelate the signals and -3 dB tends to hold up better. If you are tightening up your space, guides on [acoustic treatment for echo control](https://thepanelandpapercompany.com/library-acoustics) explain how reflections build up in a room, which is exactly what pushes you toward one law or the other.

## When pan law matters and when it doesn't

Pan law only does real work in two situations.

1. **A source moves.** If you automate a pan sweep, the law keeps the sweep from swelling or dipping in the middle.
2. **You compare or transfer sessions.** Two DAWs with identical fader and pan values can sound different if their pan laws differ.

For a static pan position, you set the level by ear anyway. Robjohns makes the same point: the law matters when a source is actively panned and you want constant perceived level; for fixed positions you balance in the mix. Vautin goes further and says that for static sources the taper does not matter at all.

So do not agonize over it. Pick, document, and move on.

## Pan law across DAWs

The setting usually lives in project or session settings and applies to every channel. According to [a DAW-by-DAW rundown](https://soundslikeyoumusic.com/learn/panning-laws), Logic Pro offers 0 dB, -3 dB and -3 dB compensated; Cubase and Nuendo offer 0, -3, -4.5 and -6 dB plus Equal Power; Pro Tools offers -2.5, -3, -4.5 and -6 dB.

Some history that explains mismatches: [Pro Tools used -2.5 dB through version 8](https://cycookery.com/article/how-do-i-spro-tools-pan-law-settings), and version 9 introduced variable depths of -2.5, -3.0, -4.5 and -6 dB. [Tonalux notes](https://tonalux.org/blog/equal-power-pan-laws-explained) that Ableton Live uses equal-power panning that you cannot configure, and that Reaper ships a non-standard curve with 0 dB at center.

The practical consequence, per Robjohns, is that most DAWs offer all the options but do not all default to the same one. That is a common reason a mix rebuilt in a different DAW feels subtly different. Anderton adds a warning: moving a project between hosts with different laws can change perceived punch or cause clipping, so write the law down with the file.

## How to check your own pan law

You do not have to trust the manual. A quick test on any DAW:

1. Create a mono track with a sine tone at a moderate level.
2. Pan it hard left and note the reading on the left channel of your output meter.
3. Pan it to center and read the same channel again.
4. The difference is your pan law. A 3 dB drop means -3 dB; a 6 dB drop means -6 dB.

If the center reads the same as the hard pan, the law is set to 0 dB, or your DAW uses a convention that raises the hard pans instead.

## Common panning mistakes

**Changing the law mid-mix.** Switching from -3 to 0 dB lifts every centered track by 3 dB relative to the hard-panned ones. Your whole balance moves under you. [One guide](https://cycookery.com/article/how-do-i-spro-tools-pan-law-settings) advises against changing the law once a mix has begun, and we agree.

**Blaming pan law for phase trouble.** Sound On Sound's Matt Houghton [explains](https://www.soundonsound.com/techniques/lcr-panning-pros-and-cons?amp=) that when a stereo mix is summed to mono, center-panned sounds are doubled (+6 dB) relative to hard-panned ones, and changing the project's pan law has no bearing on that. Pan law compensates perceived level while a source moves. Level and phase cancellation are separate problems; for the second, see our piece on [avoiding mono collapse with sample-delay parallel processing](https://vector-dsp.com/blog/mono-compatibility-parallel-processing/).

**Expecting a stereo track's pan knob to pan.** On most stereo tracks the knob is a balance control: it turns one side down and does not move anything across, so there is no center to compensate. To relocate a stereo source, use a stereo panner or dual-pan mode, such as Logic's Stereo Pan, the two pan controls in Pro Tools, or Split Stereo Pan in Live. Our article on [why two channels do not guarantee width](https://vector-dsp.com/blog/dual-mono-vs-stereo/) goes deeper on this.

**Skipping the mono check.** Phone speakers, Bluetooth speakers and club subs are often mono, as the [Beat Kitchen primer](https://beatkitchen.io/guides/mix-primer/22-introduction-to-stereo/) notes. Even on a -3 dB law, a mono fold-down shifts the balance. Tonalux gives a case: a centered mono kick sums back to 0 dB, but a decorrelated stereo pad loses 3 dB in the fold-down, so the kick-to-pad balance changes.

![Common panning mistakes](https://media.ai-fast-cdn.com/blog-images/organization-30746/1795915998347_Common-panning-mistakes.jpeg)

## Pan law and the effects you pan

Pan law is defined for dry mono sources, but most of a mix is built from processed material. Reverb returns, delays, choruses and saturation blends are usually stereo, and they widen or narrow depending on how you route them. That puts them outside the mono-source scenario the pan law describes: a stereo return does not have a "center" the way a mono vocal does.

A few habits help.

- **Pan before you fine-tune faders**, so you are not chasing a level change the pan knob caused.
- **Set the pan law, then set return levels.** A reverb return balanced under one law will sit differently under another.
- **Treat width and level separately.** Make a stereo effect wider, then re-check the level in mono rather than assuming the pan law covers it.
- **Keep low frequencies centered.** Because low content sums coherently, it behaves like the -6 dB case. Highs behave like the -3 dB case. Letting each band get its own treatment is how you avoid a compromise.

The frequency split is the key point. A delay that is bright and wide on the top but tight and centered in the lows is a different thing from a full-range delay panned to one side. For a clean way to split bands without phase trouble, see our post on [splitting frequencies in any DAW](https://vector-dsp.com/blog/split-frequencies-in-daw/), and for blending grit by band, [parallel saturation](https://vector-dsp.com/blog/parallel-saturation/).

## Our perspective

> Pan law is a rule about one thing: a single mono source and its level at center. It is useful, and it is also a blunt instrument, because it applies one broadband number to material that behaves differently by frequency.
>
> In our work we think of the stereo image in bands. Lows want to be coherent and centered. Highs decorrelate and spread. A pan law is an average between those worlds, and that is why -3, -4.5 and -6 dB all have honest defenders.
>
> Our advice is practical. Choose one law and keep it. Treat the pan-law number as part of the session notes, like the sample rate. And when an effect needs to be wide in the highs but stable in the lows, handle that with frequency-specific processing, not with a different pan law.
>
> That is the philosophy behind how we design: control by band, intentional routing, and no surprises when the mix is folded down.
>
> *Kai*

## One way to do band-specific effects

If you want to put the idea above into practice, ToneLab is one way to do it. It has five parallel lanes: chorus, distortion, reverb, delay and saturation. Each lane has its own EQ, so you can decide which frequencies feed each effect, for instance keeping the lows out of a reverb or a chorus while the highs do the widening. A free demo is available, and the [one-time license](https://vector-dsp.com/pricing/) is 73.99 USD.

![Vector-dsp](https://csuxjmfbwmkxiegfpljm.supabase.co/storage/v1/object/public/blog-images/organization-30746/1778694946550_vector-dsp.jpg)

## FAQ

### What is the best pan law setting?

There is no universal answer. -3 dB is the most common default and works well for stereo speakers and headphones. -4.5 dB is a compromise that suits well-treated rooms. -6 dB is the one to pick if mono compatibility is your top priority. Whatever you choose, keep it for the whole project.

### Does pan law change how my mix sounds?

It changes the level of centered mono sources relative to hard-panned ones, so it can shift your balance by up to 3 dB between 0 dB and -3 dB settings. For static pans you rebalance by ear, so the effect is mostly felt when you automate pans or move a session between DAWs.

### Why does my mix sound different in another DAW?

Different hosts default to different pan laws, and some are not configurable. Check the pan-law setting in both projects, and test with a sine tone as described above. Matching the law usually removes most of the difference.

### Does pan law fix mono compatibility?

No. Pan law only compensates for perceived level while a source moves across the stereo field. Mono fold-down changes the balance because center content sums by amplitude, and phase cancellation is a separate cause. Always check your mix in mono.

## Sources

- [Q. What pan-law setting should I use? (Sound On Sound)](https://www.soundonsound.com/sound-advice/q-what-pan-law-setting-should-use)
- [The Truth About Panning Laws (Harmony Central)](https://www.harmonycentral.com/articles/recording/the-truth-about-panning-laws-r501/)
- [How to use pan law (Understanding Audio)](https://understandingaudio.com/how-to-use-pan-law/)
- [Loudness Concepts & Panning Laws (Carnegie Mellon University)](https://www.cs.cmu.edu/~music/icm-online/readings/panlaws/)
- [The law of panning (Skippy Studio)](https://skippystudio.nl/2024/12/the-law-of-panning-it-is-not-as-simple-as-it-looks/)
- [Stereo width and panning (We Are The Music Makers)](https://wearethemusicmakers.co/learn/stereo-width-and-panning)
- [Panning law (Wikipedia)](https://en.wikipedia.org/wiki/Panning_law)
- [The Panning Problem (Stanford CCRMA)](https://ccrma.stanford.edu/%7Ejos/sasp/Panning_Problem.html)
- [Computing Panning Curves (Jeff Vautin)](https://jeffvautin.com/2015/03/computing-panning-curves/)
- [Pan law explained (Sounds Like You Music)](https://soundslikeyoumusic.com/learn/panning-laws)
- [Understanding Pro Tools Pan Law Settings (CyCookery)](https://cycookery.com/article/how-do-i-spro-tools-pan-law-settings)
- [Equal-Power Pan Laws (Tonalux)](https://tonalux.org/blog/equal-power-pan-laws-explained)
- [LCR Panning Pros And Cons (Sound On Sound)](https://www.soundonsound.com/techniques/lcr-panning-pros-and-cons?amp=)
- [Introduction to Stereo (Beat Kitchen)](https://beatkitchen.io/guides/mix-primer/22-introduction-to-stereo/)
- [Library Acoustics (The Panel and Paper Company)](https://thepanelandpapercompany.com/library-acoustics)

## Recommended

- [Parallel Effects Routing for Producers: 5 Step DAW Setup, Per Lane Tips](https://vector-dsp.com/blog/parallel-effects-routing/)
- [Limiter Plugins Explained: Practical Setup & LUFS Tips](https://vector-dsp.com/blog/what-is-a-limiter-plugin/#what-is-a-limiter-plugin-and-how-does-it-differ-from-a-compressor)
