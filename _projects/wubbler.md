---
layout: project
title: Wubbler
document_title: "Wubbler — Monophonic bass synth"
permalink: /projects/wubbler/
order: 4
kind: VST3 plug-in
pitch: A monophonic, tube-flavored bass synth for riddim, dubstep, and DnB.
stack: VST3, macOS 11+ (Universal), Windows 10/11 (x64)
role: Built at Bout Labs
status: 1.0. VST3 only. Audio Units and Logic Pro are not supported yet.
description: >-
  Wubbler is a monophonic, tube-flavored bass synth VST3 plug-in from Bout
  Labs for riddim, dubstep, and DnB. macOS 11+ and Windows 10/11. Logic Pro
  is not supported in 1.0.
links:
  - label: Quickstart
    url: /projects/wubbler/quickstart/
  - label: Support
    url: /support/
---

Wubbler is a monophonic bass synthesizer for riddim, dubstep, and DnB. One voice, two oscillators plus a sub, a resonant filter, a growl stage, and a modulation matrix that makes it wobble. The tube flavor is in the growl stage: tube drive, a wavefolder, and a distortion stage that includes a tube mode.

## Where it runs

Wubbler 1.0 is a **VST3** instrument. It makes sound from MIDI notes and has no audio input.

- **macOS 11** (Big Sur) or newer. Universal: native on Apple Silicon and Intel.
- **Windows 10 or 11**, 64-bit (x64).
- Any DAW that loads VST3 plug-ins, including Ableton Live, Reaper, Bitwig, FL Studio, Cubase, and others.

**Logic Pro is not supported in 1.0.** Logic only loads Audio Units, and the AU version is coming later.

How to install and uninstall, where presets live, and a five-step first sound are in the [Quickstart](/projects/wubbler/quickstart/). If it does not show up in the plug-in list, start with [Support](/support/).

## What's on the panel

The window has a preset browser and three tabs: **Main**, **Mod Matrix**, and **FX**.

- **Main** holds the oscillators, the filter (including notch, vowel, and comb), the sub and voice controls, envelopes, two LFOs, cross-mod, the growl stage, four macros, and master gain. A safety limiter at -0.1 dBFS sits at the end of the chain.
- **Mod Matrix** has 16 slots. Sources include both LFOs, the three envelopes, velocity, mod wheel, aftertouch, pitch bend, key track, and the four macros.
- **FX** runs after the synth, always in this order: Chorus / Unison, Multiband Squash, Width, then Clipper / Punch. All four are off by default. Chorus and width make the output stereo; the sub stays mono.

## Factory presets

The plug-in ships with **41** factory presets: Riddim, Dubstep, DnB, Talking, and Growl, eight each, plus Init. They are read-only. Every factory preset except Init labels the four macros the same way &mdash; **M1 Wub**, **M2 Grit**, **M3 Space**, and **M4 Squash** &mdash; and they load at 0%. The wobbles are tempo-synced, so the Quickstart lists a tempo for each category.

Your own presets are `.wubpreset` files, separate from the factory bank. The Quickstart has the folders for macOS and Windows.
