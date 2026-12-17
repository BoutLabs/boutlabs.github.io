---
layout: prose
title: Wubbler Quickstart
permalink: /projects/wubbler/quickstart/
description: >-
  Install Wubbler, a monophonic VST3 bass synth for macOS 11+ and Windows
  10/11, and make a first wobble. Logic Pro is not supported in 1.0.
suppress_cta: true
---

[Wubbler](/projects/wubbler/)

# Wubbler Quickstart

Wubbler is a monophonic bass synthesizer for riddim, dubstep, and DnB. One voice, two
oscillators plus a sub, a resonant filter, a growl stage, and a modulation matrix that makes
it wobble.

## System requirements

| | |
|---|---|
| **macOS** | macOS 11 (Big Sur) or newer. Universal: runs natively on Apple Silicon and Intel. |
| **Windows** | Windows 10 or 11, 64-bit (x64). |
| **Host** | A DAW that loads **VST3** plug-ins (Ableton Live, Reaper, Bitwig, FL Studio, Cubase, and others). |

**Logic Pro is not supported in 1.0.** Logic only loads Audio Units, and the AU version is
coming later. Wubbler is an instrument: it makes sound from MIDI notes and has no audio input.

## Install and uninstall

### macOS

1. Close your DAW. Open `Wubbler-<version>-macOS.pkg` and follow the installer (you will be
   asked to accept the license).
2. The plug-in installs to `/Library/Audio/Plug-Ins/VST3/Wubbler.vst3`.
3. Open your DAW and rescan plug-ins if it does not appear.

To uninstall, drag `/Library/Audio/Plug-Ins/VST3/Wubbler.vst3` to the Trash (and any copy in
`~/Library/Audio/Plug-Ins/VST3/`). To also clear the installer's receipt, so macOS no longer
thinks Wubbler is installed, run this in Terminal:

```sh
sudo pkgutil --forget com.BoutLabs.vst3.Wubbler
```

Your own presets are left alone.

### Windows

1. Close your DAW. Run `Wubbler-<version>-Windows-VST3.exe` and accept the license.
2. The plug-in installs to `C:\Program Files\Common Files\VST3\Wubbler.vst3`.
3. Open your DAW and rescan plug-ins.

To uninstall, use "Add or remove programs" and remove the entry named `Wubbler 1.0.0 VST3` (or `Wubbler <version> VST3`), then delete any leftover `Wubbler.vst3` in `%LOCALAPPDATA%\Programs\Common\VST3\`. Your own presets are left alone.

Windows may show a SmartScreen "unknown publisher" warning for 1.0 if the installer is not
code-signed; choose "More info", then "Run anyway".

## Where presets live

- **Factory presets (41):** inside the plug-in bundle (`Wubbler.vst3/Contents/Resources/presets`).
  Read-only. See *Factory presets* below.
- **Your presets:** `~/Music/Wubbler/Presets` on macOS, `%USERPROFILE%\Music\Wubbler\Presets`
  on Windows. Use **Save As** in the preset browser; files are `.wubpreset`. Save As never
  overwrites: if the name is taken it saves as "Name 2", and the preset bar tells you the name
  it used (or why it couldn't save). You can copy them between machines.
- Your DAW project also stores the full sound, so projects reopen exactly as you left them.

## Factory presets

The browser lists presets by name, so the factory bank groups by category. Set your DAW
tempo to the category's tempo — every wobble is tempo-synced:

| Category | Tempo | What's in it |
|---|---|---|
| **Riddim** (8) | 145 | sparse square / pulse wubs, comb and notch filters, triplet wobbles, hard clip, heavy squash |
| **Dubstep** (8) | 140 | classic wobbles and modern growls, LFO Curve "yoy" / "wow" shapes, vowel sweeps, wide mids |
| **DnB** (8) | 174 | reeses (detuned saws, chorus, width, slow filter movement), neuro, a rolling sub, a tech stab |
| **Talking** (8) | 140 | the Vowel filter driven by LFOs, envelopes, and macros: "yoi", "wow", "ai", "yeah" |
| **Growl** (8) | 150 | wavefolder + Filter FM + squash: aggressive and gritty, with a mono sub |
| **Init** | — | the plug-in's default patch, a blank canvas |

**Macros.** Every factory preset except Init uses the four macros the same way, so you can
grab any preset and know what the knobs do (they're labelled **M1 Wub**, **M2 Grit**, **M3 Space**,
and **M4 Squash** on the panel and in the Mod Matrix):

| Macro | Name | What it does |
|---|---|---|
| 1 | **Wub** | the movement — usually doubles the wobble speed (1/8 → 1/16), or adds LFO depth / filter movement |
| 2 | **Grit** | drive, fold, distortion, filter drive |
| 3 | **Space** | Width (the sub stays mono) plus chorus |
| 4 | **Squash** | multiband squash amount up to 100 % |

All four load at 0 %, which is the preset as designed; turn them up for more. Levels are
matched across the bank (about −11 LUFS on a held note plus a short riff), so you can
compare presets by ear without one just sounding louder.

## Your first sound in 5 steps

1. Create a MIDI track, load **Wubbler**, and pick a preset in the preset browser at the top
   (try one of the `Dubstep` or `Riddim` presets, then turn the four macros up).
2. Hold a low note (around C1 to C2). Wubbler is monophonic: new notes take over the voice,
   and playing legato glides if Glide is on (Sub / Voice panel).
3. Open the **Filter** panel and sweep **Cutoff**. Raise **Resonance** for a sharper peak.
   For a talking wub, set **Mode** to **Vowel** and sweep the cutoff from about 150 Hz to
   2.5 kHz with an LFO: it says "yoi" / "wow". Try resonance around 30% and then 80%.
4. Turn up **Drive** (Filter) and the **Growl** panel (Tube Drive, Fold, Distortion) for
   grit. Watch the output meter; a limiter protects your speakers, but loud is loud.
5. Make it wobble: go to the **LFOs** panel, set an LFO's **Depth**, then open the **Mod
   Matrix** tab and route that LFO to **Filter Cutoff**. Turn on **Tempo Sync** and pick a
   division (1/8 is the classic dubstep half-time wobble).

## The panels at a glance

The window has a top strip (preset browser plus **Main | Mod Matrix | FX** tabs). From the
keyboard, press Tab to move focus between controls (a ring shows which one has it), then Space or
Enter to step through the tabs, Left / Right to move one tab. Keys only go to the focused control,
so with nothing focused Space still starts and stops your DAW; Escape or a mouse click drops focus.

**Main tab**

- **Oscillators:** two oscillators (saw, pulse with PWM, triangle), each with octave,
  semitone, fine, and level; plus oscillator detune.
- **Filter:** cutoff, resonance, mode, 12 / 24 dB slope, drive, envelope amount, key
  tracking, and **Filter FM**. Modes: low-pass, band-pass, high-pass, **notch**, **vowel**
  (formant filter, the "yoi" wub: sweep cutoff with an LFO), and **comb** (metallic;
  sits in key at 100% Key Track). **Filter FM** makes oscillator 2 frequency-modulate the
  cutoff at audio rate for growl and screech (try 10-40% on low-pass with osc 2 an octave
  up). Key Track is 0% by default and follows the pitch while gliding. Note that the sub
  goes through the filter, so Vowel and Comb thin the low end.
- **Sub / Voice:** the sub oscillator (octave and level) and the voice controls: glide
  on/off and time, **Legato Retrig**, and pitch-bend range. Legato Retrig off (default)
  means overlapping notes glide without re-plucking the envelopes or restarting the
  LFOs; turn it on if you want every note to re-attack.
- **Envelopes:** amp, filter, and assignable ADSRs, each with a **Snap** control for a
  punchier or rounder curve.
- **LFOs:** two LFOs with shape, rate, depth, phase, retrigger, tempo sync with 16 note
  divisions (1/64 through 4/1, with triplets and dots), and a **Curve** control. Curve bends
  the shape: positive values sit low and snap up ("yoy"), negative values sit high and dip
  briefly ("wow"). With Retrigger on and the host playing, each note starts its wobble from
  the start of the cycle and stays in tempo from the note-on.
- **Cross-Mod:** hard sync and FM between the oscillators (linear or exponential).
- **Growl:** tube drive, analog drift, wavefolder (fold and symmetry), and a distortion stage
  (tube, soft clip, hard clip, foldback, bit crush) with its own drive, tone, and level.
- **Macros:** four performance knobs you can aim at anything in the Mod Matrix. A one-knob
  wub: route Macro 1 to LFO 1 Rate, LFO 1 Depth, and Filter Cutoff and play it.
- **Master:** master gain and the output meter. A safety limiter at -0.1 dBFS sits at the
  very end of the chain.

**Mod Matrix tab:** 16 slots, each with a source, a destination, an amount, and an on/off
switch. Sources include both LFOs, the three envelopes, velocity, mod wheel, aftertouch,
pitch bend, key track, and the four macros. Destinations (24) cover filter cutoff /
resonance / drive / FM, oscillator pitch and Osc 2 detune, pulse width, FM amount, sub
level, wavefolder fold and symmetry, distortion drive, LFO rates and depths, amp level,
glide time, and the FX tab's squash amount, clip drive, width, and chorus mix. A route to
a tempo-synced LFO's rate steps through the divisions on the grid instead of drifting off
it.

**FX tab:** four effects after the synth, always in this order — **Chorus / Unison** →
**Multiband Squash** → **Width** → **Clipper / Punch** — then the safety limiter. They are
all off by default (Mix, Amount, and Width at 0 %, Clip at 0 dB drive / 0 dB ceiling,
Soft), and off means off: your existing sounds don't change. The chorus and width make
the output stereo; the sub always stays mono, so it's club-safe.

- **Chorus / Unison:** Mix adds detuned copies above ~120 Hz, spread left and right;
  Depth is how far they detune. The sub is left alone.
- **Multiband Squash:** OTT-style 3-band compression that pulls quiet detail up and
  loud peaks down. Amount is dry/wet, Depth is how hard, Time is how fast it reacts.
- **Width:** spreads everything above **Mono Below** (60–400 Hz, default 150 Hz) and
  keeps everything below it dead center. Mono playback loses nothing.
- **Clipper / Punch:** Drive pushes into a clipper set at Ceiling; Soft rounds the
  peaks, Hard squares them off. With Drive at 0 dB, Ceiling is a plain clip level
  (at 0 dB the clipper is off, in either mode). It clips the center and doesn't drive
  the stereo spread, so the sub stays mono even with Width and Chorus up. The center
  gets the headroom first: while it's pinned at the Ceiling, the stereo spread is turned
  down to fit beside it (its peaks to as low as -20 dB under the Ceiling), so pushing
  the clipper narrows the image while the center keeps its level (within about 1 dB). Master Gain
  comes after the FX, so the final output peak is Ceiling plus Master (the safety
  limiter still has the last word).

Three tips for riddim and dubstep:

1. **Squash for grit.** Squash Amount 40–70 %, Depth 60 %+ on a growl brings out the
   fizz between the notes and the tail of every wub. Master sits after the FX, so if the
   meter's clip light comes on, pull Master down — the squash keeps working the same.
2. **Width above the sub.** Width 40–60 % with Mono Below at 150–200 Hz gives a big
   stereo top while the sub stays in one place. Add a touch of Chorus Mix (20–30 %) for
   a wider, unison-like wall.
3. **Clip for punch.** Clip Drive 6–12 dB, Soft, Ceiling -1 dB makes the bass louder and
   more upfront without the safety limiter doing the work. Hard is more aggressive for
   riddim. Route a macro to Clip Drive to slam it on the drop.

## MIDI

- **Notes, velocity, pitch bend, mod wheel (CC1), channel and poly aftertouch** are handled
  and available as mod sources.
- **CC123 (All Notes Off)** is handled.
- **CC64 (sustain pedal) is not handled** in 1.0, and neither is **CC120 (All Sound Off)**.
  If a note hangs, send All Notes Off or release the key; the amp envelope's release will
  finish the sound.

### MIDI learn

Right-click any knob or menu and choose **MIDI Learn**, then move a knob or fader on your
controller. That control now follows the CC. Mappings are saved with the plug-in state
(including inside your DAW project) and stay put when you browse presets in the preset bar,
so your controller keeps working from sound to sound. To change a mapping, learn it again, or
right-click the control and choose **Clear MIDI** to remove it. **Reset to default** on the same
menu puts the control back to its default value.

## Troubleshooting

- **Not in the plug-in list:** rescan plug-ins in your DAW and check it scans the VST3 folder
  above. Logic Pro will not show it (no AU yet).
- **No sound:** Wubbler needs MIDI notes. Check the track is armed or has MIDI clips, and
  that Master gain is not at minimum.
- **An old version loads, or Wubbler shows up twice:** a stale copy elsewhere on disk can
  shadow the new install. Check these folders and remove any extra `Wubbler.vst3`, then
  rescan in your DAW:
  - macOS: `~/Library/Audio/Plug-Ins/VST3/` (per-user copies from older or manual installs;
    the installer uses `/Library/Audio/Plug-Ins/VST3/`).
  - Windows: `%LOCALAPPDATA%\Programs\Common\VST3\` (per-user copies; the installer uses
    `C:\Program Files\Common Files\VST3\`).
- **Silent or distorted on load:** try the `Init` preset, then add things back one at a time.

Support: [https://boutlabs.com/support](/support/)
