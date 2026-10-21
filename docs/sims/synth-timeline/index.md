---
title: Synth Timeline
description: A scrollable timeline of ten landmark synthesizers, from the 1920 Theremin to the 1987 Roland D-50, in three color-coded categories.
image: /sims/synth-timeline/synth-timeline.png
og:image: /sims/synth-timeline/synth-timeline.png
twitter:image: /sims/synth-timeline/synth-timeline.png
social:
   cards: false
quality_score: 100
---

# Synth Timeline

<iframe src="main.html" width="100%" height="1302px"></iframe>

Copy this iframe to your website:

```html
<iframe src="https://dmccreary.github.io/signal-processing/sims/synth-timeline/main.html" width="100%" height="1302px"></iframe>
```

[Run MicroSim in Fullscreen](main.html){ .md-button .md-button--primary }

## Description

This MicroSim is a read-only timeline of ten landmark electronic instruments, ordered by year from the 1920 Theremin to the 1987 Roland D-50. Each card shows a year, the instrument's name and a one-line description. The color of a card gives its category, and a legend above the cards lists the three colors:

- **Early Innovations** (blue): the Theremin, RCA Mark II Sound Synthesizer, Buchla 100 Series Modular and Moog Modular Synthesizer, 1920 to 1964.
- **Analog Revolution** (purple): the Minimoog Model D, ARP 2600 and Prophet-5, 1970 to 1978.
- **Digital Era** (pink): the Yamaha DX7, Kurzweil K250 and Roland D-50, 1983 to 1987.

There are no sliders or buttons; scroll the page to read it. Read down the cards and watch how the way a synthesizer makes sound changes. The early entries run from a hand-played instrument to room-sized programmable systems and the first modular synthesizers, whose oscillators and filters are connected by the user. The Analog Revolution entries put voltage-controlled circuits into portable or semi-modular instruments and add memory for recalling sounds. The Digital Era entries replace analog sound generation with computed waveforms (FM synthesis), stored samples, and a mixture of samples and synthesized waveforms.

The timeline is background for the audio material in [Chapter 15: Signal Processing Applications and AI Integration](../../chapters/15-signal-processing-applications-and-ai-integration/index.md). It is also embedded in the page [Signal Processing in Electronic Music](../../prompts/11-electronic-music.md).

## Lesson Plan

### Learning Objectives

After using this MicroSim, students will be able to:

1. **Sequence** the ten milestones in chronological order, from the 1920 Theremin through the 1987 Roland D-50.
2. **Classify** each instrument as Early Innovations, Analog Revolution or Digital Era and state the technology that defines each category.
3. **Explain** why the Minimoog Model D (1970) is described as portable and integrated, in contrast with the modular systems of 1963 and 1964.
4. **Compare** the Yamaha DX7 (FM synthesis), Kurzweil K250 (stored samples) and Roland D-50 (samples plus synthesized waveforms) as three different digital approaches.
5. **Identify** the Prophet-5 as the first fully programmable polyphonic synthesizer with patch memory.

### Target Audience

College undergraduates in an introductory signal processing course, and readers of the electronic-music page that embeds the timeline. No music-technology background is needed. Plan 15 to 20 minutes.

### Prerequisites

- Know that a synthesizer is an electronic instrument that generates audio signals.
- Be familiar with the terms oscillator, filter and waveform.
- No mathematics or programming is required.

### Activities

1. **Chronology and gaps (5 min).** Read the year on each card and compute the gap to the next card. Expected result: the ten entries span 67 years (1920 to 1987), the largest gap is 37 years (1920 to 1957), and three neighboring pairs are only one year apart (1963 and 1964, 1970 and 1971, 1983 and 1984).
2. **Category audit (5 min).** Count the cards of each color. Expected result: 4 blue, 3 purple and 3 pink. Then explain why the Prophet-5 is in the Analog Revolution group although it contains microprocessors. Expected result: its sound is still produced by analog circuits; the microprocessors store and recall the settings.
3. **From patch cords to presets (10 min).** Compare the Moog Modular (1964), Minimoog Model D (1970), ARP 2600 (1971) and Prophet-5 (1978). For each, record whether its sound is built by patching separate modules together, by a mostly pre-wired layout, or by recalling stored settings. Expected result: the Moog Modular is patched module by module; the ARP 2600 is semi-modular, with internal connections that patch cords can alter; the Minimoog packages the modular design into a smaller portable instrument; the Prophet-5 adds patch memory.
4. **Three ways to be digital (10 min).** Using the card text and the references, write one sentence on how each of the DX7, K250 and D-50 produces its sound. Expected result: the DX7 computes sounds by frequency modulation; the K250 plays back sampled sounds stored in ROM; the D-50 starts a note with a sampled attack and continues it with synthesized waveforms (Linear Arithmetic Synthesis).

### Assessment

1. Which entries have the earliest and latest years, and how long is the span between them?

    *The Theremin (1920) and the Roland D-50 (1987), a span of 67 years.*

2. What is the longest gap between neighboring entries, and which two cards bound it?

    *37 years, between the Theremin (1920) and the RCA Mark II Sound Synthesizer (1957).*

3. The Prophet-5 card calls it the first fully programmable polyphonic synthesizer with patch memory. What does patch memory let a performer do?

    *Store a sound and recall it instantly instead of resetting the controls by hand.*

4. Two Digital Era cards use stored recordings of real sounds. Name them and state how they differ.

    *The Kurzweil K250 (1984) plays back sampled acoustic sounds stored in ROM. The Roland D-50 (1987) combines a sampled attack with synthesized waveforms for the rest of the note.*

5. Why is the Minimoog Model D placed in Analog Revolution rather than Early Innovations, although the Moog Modular (1964) already used voltage control?

    *The Minimoog packaged voltage-controlled synthesis as a smaller, portable instrument that musicians could use on stage, which its card describes as revolutionizing live performance.*

### Common Misconceptions

- **"Each year is the day the instrument was invented."** A year marks a milestone, not a single invention date. The Buchla 100 Series card says 1963, the year Don Buchla began designing his first modules; he assembled them into one system in 1965 and sold it commercially from 1966. The Prophet-5 was designed in 1977 and shipped in 1978. Compare the card year with the dates in the reference article for each instrument.
- **"The K250 was the first sampling synthesizer, and all digital synthesizers work alike."** The Fairlight CMI (1979) was an earlier instrument with an embedded sampler, and the DX7 does not play back recordings at all: it computes sounds by FM synthesis. The Digital Era cards for the DX7, K250 and D-50 describe three different ways of making sound.

## Development Notes

- The timeline is a React 18.2.0 page (no JSX or build step) styled with Tailwind CSS 2.2.19. It now loads the React production builds from cdnjs instead of the development builds; the rendered cards are unchanged.
- The iframe is tall: at about 700 px wide the page is 1348 px high and the last card ends at 1292 px. The iframe does not use `scrolling="no"` so that narrow screens can still scroll to the last cards.
- The Kurzweil K250 card previously called it the first sampling synthesizer. The Fairlight CMI (1979) is an earlier instrument with an embedded sampler, so the card now reads "Sampling synthesizer that realistically reproduced acoustic instruments".

## References

1. [Synthesizer](https://en.wikipedia.org/wiki/Synthesizer) - Wikipedia - overview of synthesis methods such as subtractive, additive and frequency modulation synthesis
2. [Theremin](https://en.wikipedia.org/wiki/Theremin) - Wikipedia - invention of the contactless instrument in 1920 and its 1928 patent
3. [RCA Mark II Sound Synthesizer](https://en.wikipedia.org/wiki/RCA_Mark_II_Sound_Synthesizer) - Wikipedia - the first programmable electronic music synthesizer, installed in 1957 and controlled by punched paper
4. [Don Buchla](https://en.wikipedia.org/wiki/Don_Buchla) - Wikipedia - Buchla's modules, the Series 100 system and its dates
5. [Moog synthesizer](https://en.wikipedia.org/wiki/Moog_synthesizer) - Wikipedia - Robert Moog's 1964 modular synthesizer and voltage control
6. [Minimoog](https://en.wikipedia.org/wiki/Minimoog) - Wikipedia - the 1970 portable version of the modular Moog
7. [ARP 2600](https://en.wikipedia.org/wiki/ARP_2600) - Wikipedia - the 1971 semi-modular synthesizer with pre-wired connections
8. [Prophet-5](https://en.wikipedia.org/wiki/Prophet-5) - Wikipedia - the first polyphonic synthesizer with fully programmable memory
9. [Yamaha DX7](https://en.wikipedia.org/wiki/Yamaha_DX7) - Wikipedia - the 1983 FM synthesizer
10. [Fairlight CMI](https://en.wikipedia.org/wiki/Fairlight_CMI) - Wikipedia - the 1979 digital synthesizer and sampler that predates the K250
11. [Kurzweil K250](https://en.wikipedia.org/wiki/Kurzweil_K250) - Wikipedia - sampled sounds compressed in ROM, unveiled in 1984
12. [Roland D-50](https://en.wikipedia.org/wiki/Roland_D-50) - Wikipedia - Linear Arithmetic Synthesis, released in 1987
