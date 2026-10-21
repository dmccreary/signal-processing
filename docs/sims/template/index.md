---
title: TITLE
description: Plot a sinusoid x(t) = A sin(2πt/T + φ), adjust its amplitude, period and phase, and hear it as a tone at f = 1/T.
image: /sims/SIM_NAME/SIM_NAME.png
og:image: /sims/SIM_NAME/SIM_NAME.png
twitter:image: /sims/SIM_NAME/SIM_NAME.png
social:
   cards: false
quality_score: 100
---

<!-- TEMPLATE: copy this directory to docs/sims/SIM_NAME/, then replace TITLE and SIM_NAME
everywhere on this page (frontmatter, H1, copy-paste iframe URL, image paths) and in
metadata.json. Set both iframe heights to CANVAS_HEIGHT + 2 (line 2 of the .js file).
Set quality_score to the value sim_check.py prints. Rewrite every section below for your
MicroSim and keep the headings exactly as they are. The content below describes the
template's own demo sketch and shows the expected depth. Delete these TEMPLATE comments. -->

# TITLE

<iframe src="main.html" width="100%" height="522px" scrolling="no"></iframe>

Copy this iframe to your website:

```html
<iframe src="https://dmccreary.github.io/signal-processing/sims/SIM_NAME/main.html" width="100%" height="522px" scrolling="no"></iframe>
```

[Run MicroSim in Fullscreen](main.html){ .md-button .md-button--primary }

<!-- TODO(user): add the p5.js editor link once the sketch is saved in editor.p5js.org:
[Edit in the p5.js Editor](https://editor.p5js.org/<username>/sketches/SIM_NAME) -->

## Description

<!-- TEMPLATE: 150-300 words. Say what is shown, what each control does and which concepts
it illustrates, and link the chapter section that uses the MicroSim. Use $...$ for math. -->

This MicroSim plots one sinusoid,

$$x(t) = A\sin\left(\frac{2\pi t}{T} + \phi\right),$$

over a fixed 20 ms window. The solid blue curve is $x(t)$ and the dashed gray curve is the
zero-phase reference $A\sin(2\pi t/T)$, so a phase shift appears as the horizontal offset
between the two curves. A gold dot marks the starting value $x(0) = A\sin\phi$.

The **Amplitude** slider sets the peak value $A$ from 0 to 2. The **Period** slider sets $T$
from 1.0 to 10.0 ms, and the readout above the plot shows the frequency $f = 1/T$, from 100 to
1000 Hz. The **Phase** slider sets $\phi$ from −180° to 180°; the readout shows it in radians
together with $x(0)$. **Play Tone** plays the same sinusoid through the speakers at $f = 1/T$,
with a loudness proportional to $A$, until you press **Stop Tone**. The phase is not sent to the
tone: for a single steady tone a constant phase is only a time shift of $\phi T/2\pi$.

The MicroSim illustrates the three parameters of a sinusoid, the reciprocal relation between
period and frequency, and the reading of a phase $\phi$ as a time shift of $\phi T/2\pi$.
Chapter 2 writes the same signal as a cosine; the two forms differ only by a phase of 90°,
because $\sin\theta = \cos(\theta - \pi/2)$.

This simulation is used in
[Chapter 2: Introduction to Signals and Systems](../../chapters/02-introduction-to-signals-and-systems/index.md#sinusoidal-signals).

## Lesson Plan

<!-- TEMPLATE: 3-5 measurable objectives with Bloom verbs (copy the same wording into
metadata.json), 3-4 activities with concrete control settings and the expected observation,
3-5 assessment questions each followed by an answer in italics, and 1-2 misconceptions.
Every number must be computed or read from the running sim. -->

### Learning Objectives

After using this MicroSim, students will be able to:

1. **Calculate** the frequency $f = 1/T$ of a sinusoid from its period, and the number of cycles in a given time window
2. **Calculate** the starting value $x(0) = A\sin\phi$ for a given amplitude and phase
3. **Explain** a phase $\phi$ as a time shift of $\phi T/2\pi$ and identify a positive phase as a lead
4. **Distinguish** the audible effects of amplitude (loudness) and frequency (pitch) from the inaudible constant phase of a steady tone

### Target Audience

Undergraduate students in a first signals and systems course (sophomore or junior engineering,
physics or computer science). Plan 15 minutes for the activities below.

### Prerequisites

- Sine and cosine of an angle in radians and in degrees
- Time in milliseconds and frequency in hertz
- Reading a function plotted against time

### Activities

**Activity 1: Period and frequency (4 min).** Start from the defaults: $A$ = 1.00, $T$ = 5.0 ms,
$\phi$ = 0°. The readout shows $f$ = 200.0 Hz and the 20 ms window holds 4 cycles. Set
$T$ = 2.5 ms: $f$ = 400.0 Hz and 8 cycles. Set $T$ = 10.0 ms: $f$ = 100.0 Hz and 2 cycles.
Halving the period doubles the frequency.

**Activity 2: Phase as a time shift (4 min).** Keep $T$ = 5.0 ms and set $\phi$ = 90°. The
readout shows $\phi$ = 1.57 rad and $x(0)$ = 1.00, and the blue curve is now a cosine: it peaks
at $t$ = 0 while the gray reference peaks at 1.25 ms, a lead of $T/4$. Set $\phi$ = −90°:
$x(0)$ = −1.00 and the curve is $-\cos(2\pi t/T)$. Set $\phi$ = 180° and then −180°: both give
$x(0)$ = 0.00 and the same curve, the reference turned upside down.

**Activity 3: Predict, then check (3 min).** Before moving the sliders, predict $x(0)$ for
$A$ = 1.50 and $\phi$ = 30°. Then set them: the readout shows $x(0)$ = 0.75, because
$\sin 30° = 0.5$.

**Activity 4: What you can hear (4 min).** Set $A$ = 1.00, $T$ = 5.0 ms, $\phi$ = 0° and click
**Play Tone**: the status line reads "playing a 200.0 Hz tone". Drag $T$ to 2.5 ms and the pitch
rises one octave to 400.0 Hz. Drag $A$ from 1.00 to 2.00: the tone amplitude doubles, a level
increase of about 6 dB, and the tone sounds louder. Drag $\phi$: the curve moves but the tone is
unchanged, because a constant phase only delays the whole tone. Click **Stop Tone** when you are
done.

### Assessment

1. A sinusoid has period $T$ = 4 ms. What is its frequency, and how many full cycles fit in the 20 ms window?
    *Answer: $f = 1/(4\text{ ms}) = 250$ Hz, and $20/4 = 5$ cycles. Set $T$ = 4.0 ms to check.*
2. For $A$ = 1.5 and $\phi$ = 30°, what is $x(0)$?
    *Answer: $x(0) = 1.5\sin 30° = 0.75$.*
3. A sinusoid with $T$ = 8 ms has phase $\phi$ = 90°. How far, and in which direction, is it shifted relative to the zero-phase reference?
    *Answer: $\phi T/2\pi = (\pi/2)(8\text{ ms})/(2\pi) = 2$ ms to the left (earlier); a positive phase is a lead.*
4. Why can a listener not tell apart two steady tones that differ only in phase?
    *Answer: a constant phase $\phi$ only shifts the whole tone in time by $\phi T/2\pi$; the frequency (pitch) and the amplitude (loudness) are unchanged.*

### Common Misconceptions

**"A positive phase delays the signal."** With $T$ = 5.0 ms and $\phi$ = 90°, the blue curve
peaks 1.25 ms *before* the gray reference, because
$A\sin(2\pi t/T + \phi) = A\sin\big(2\pi(t + \phi T/2\pi)/T\big)$. A positive phase is a lead,
a shift to the left.

**"A longer period means a higher pitch."** Period and frequency are reciprocals. Increasing $T$
from 2.5 ms to 10.0 ms lowers the readout from 400.0 Hz to 100.0 Hz, and the tone drops two
octaves.

## References

<!-- TEMPLATE: at least 4 entries in the form 1. [Title](URL) - source - relevance.
Cite only URLs you have verified; sim_check.py tests every link. -->

1. [Sine wave](https://en.wikipedia.org/wiki/Sine_wave) - Wikipedia - amplitude, frequency, angular frequency and phase of a sinusoid
2. [Phase (waves)](https://en.wikipedia.org/wiki/Phase_%28waves%29) - Wikipedia - phase as a time shift, phase difference, lead and lag
3. [Frequency](https://en.wikipedia.org/wiki/Frequency) - Wikipedia - the reciprocal relation between period and frequency
4. [The Scientist and Engineer's Guide to Digital Signal Processing](https://www.dspguide.com/) - Steven W. Smith - free online textbook on signals and sinusoids
5. [p5.js Reference](https://p5js.org/reference/) - p5.js - the drawing and control functions (createSlider, createButton) used by the sketch
6. [p5.sound.js](https://github.com/processing/p5.sound.js) - Processing Foundation - source of p5.sound 0.4.1, the Tone.js-based sound library used by the optional audio block
