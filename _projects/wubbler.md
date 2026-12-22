---
layout: project
title: Wubbler
document_title: "Wubbler — Monophonic bass synth"
permalink: /projects/wubbler/
order: 1
kind: VST3 plug-in
image: /assets/images/wubbler/wubbler-main.png
thumb: /assets/images/wubbler/wubbler-main-card.webp
thumb_alt: Wubbler 1.0 main panel with the Growl FM Beast preset
thumb_width: 640
thumb_height: 418
pitch: A monophonic, tube-flavored bass synth for riddim, dubstep, and DnB.
stack: VST3, macOS 11+ (Universal), Windows 10/11 (x64)
role: Built at Bout Labs
status: 1.0. VST3 only. Audio Units and Logic Pro are not supported yet.
price: $29.99 USD. One-time purchase, no subscription.
suppress_cta: true
description: >-
  Wubbler 1.0 is a monophonic, tube-flavored bass synth VST3 from Bout Labs
  for riddim, dubstep, and DnB. $29.99 USD, one-time, no subscription.
  macOS 11+ Universal and Windows 10/11 x64. Logic Pro is not supported.
links:
  - label: Quickstart
    url: /projects/wubbler/quickstart/
  - label: Support
    url: /support/?product=wubbler
  - label: Terms
    url: /terms/
  - label: Refunds
    url: /refunds/
  - label: Privacy
    url: /privacy/
---

<!-- Hero: replace with demo video when ready -->
<figure class="mb-4">
  <img src="/assets/images/wubbler/wubbler-main.webp" srcset="/assets/images/wubbler/wubbler-main.webp 1024w, /assets/images/wubbler/wubbler-main@2x.webp 2048w" sizes="(max-width: 860px) 92vw, 720px" alt="Wubbler main screen" width="1024" height="669" decoding="async" class="img-fluid rounded shadow-sm">
</figure>

<div class="card shadow-sm my-2" id="buy">
  <div class="card-body p-4">
    <p class="text-uppercase text-muted small mb-2" style="letter-spacing: 0.08em;">Wubbler 1.0</p>
    <p class="display-6 fw-bold mb-1">$29.99 <span class="fs-4 fw-normal">USD</span></p>
    <p class="mb-3">One-time purchase. No subscription.</p>
    {% if site.wubbler_payment_link and site.wubbler_payment_link != "" %}
    <a class="btn btn-primary btn-lg px-4 text-wrap" href="{{ site.wubbler_payment_link }}">Buy Wubbler</a>
    <p class="small text-muted mt-2 mb-0"><a href="{{ '/refunds/' | relative_url }}">14-day full refund</a>. VST3 for macOS 11+ and Windows 10/11. Not for Logic Pro.</p>
    <p id="wubbler-checkout-note" class="small text-muted mt-3 mb-3">Checkout is handled by Stripe. After you pay, we email your license key and download links. The price is $29.99 USD.</p>
    {% else %}
    <button type="button" class="btn btn-primary btn-lg px-4 text-wrap" disabled aria-describedby="wubbler-checkout-note">Available soon</button>
    <p class="small text-muted mt-2 mb-0"><a href="{{ '/refunds/' | relative_url }}">14-day full refund</a>. VST3 for macOS 11+ and Windows 10/11. Not for Logic Pro.</p>
    <p id="wubbler-checkout-note" class="small text-muted mt-3 mb-3">Checkout is not open yet. The price is $29.99 USD.</p>
    {% endif %}
    <p class="mb-2"><strong>A purchase includes</strong></p>
    <ul class="mb-3">
      <li>A license key, emailed after purchase</li>
      <li>A downloadable macOS VST3 installer: a signed and notarized universal <code>.pkg</code> (macOS 11 or newer, Apple Silicon and Intel)</li>
      <li>A downloadable Windows VST3 installer (Windows 10 or 11, 64-bit)</li>
      <li>41 factory presets, installed with the plug-in</li>
      <li>The <a href="{{ '/projects/wubbler/quickstart/' | relative_url }}">Quickstart</a> guide</li>
      <li>Support at <a href="mailto:support@boutlabs.com">support@boutlabs.com</a> or <a href="{{ '/support/?product=wubbler' | relative_url }}">/support/?product=wubbler</a></li>
    </ul>
    <p class="mb-3">After purchase, we email your license key and download links. The presets ship inside the plug-in. The Quickstart stays on this site. Payment is processed by Stripe with Stripe Managed Payments. Stripe is the merchant of record and handles sales tax, VAT, and receipts. Bout Labs does not store your card number.</p>
    <p class="small mb-0">
      <a href="{{ '/terms/' | relative_url }}">Terms</a>
      ·
      <a href="{{ '/refunds/' | relative_url }}">Refunds</a>
      ·
      <a href="{{ '/privacy/' | relative_url }}">Privacy</a>
      ·
      <a href="{{ '/projects/wubbler/quickstart/' | relative_url }}">Quickstart</a>
    </p>
  </div>
</div>

<figure class="mb-4">
  <img src="/assets/images/wubbler/wubbler-main.webp" srcset="/assets/images/wubbler/wubbler-main.webp 1024w, /assets/images/wubbler/wubbler-main@2x.webp 2048w" sizes="(max-width: 860px) 92vw, 720px" alt="Wubbler 1.0 Main tab with the Growl FM Beast preset: oscillators, filter, sub and voice, master, envelopes, two LFOs, cross-mod, growl stage, and four macros" width="1024" height="669" loading="lazy" decoding="async" class="img-fluid rounded shadow-sm">
  <figcaption class="small text-muted mt-2">Main: oscillators, filter, envelopes, LFOs, and the growl stage.</figcaption>
</figure>

<figure class="mb-4">
  <img src="/assets/images/wubbler/wubbler-mod-matrix.webp" srcset="/assets/images/wubbler/wubbler-mod-matrix.webp 1024w, /assets/images/wubbler/wubbler-mod-matrix@2x.webp 2048w" sizes="(max-width: 860px) 92vw, 720px" alt="Wubbler 1.0 Mod Matrix tab: 16 modulation slots, with ten active routes from LFO 1, LFO 2, and the macros to filter, FM, distortion, width, chorus, and squash" width="1024" height="669" loading="lazy" decoding="async" class="img-fluid rounded shadow-sm">
  <figcaption class="small text-muted mt-2">Mod Matrix: 16 slots for routing LFOs, envelopes, MIDI, and macros.</figcaption>
</figure>

<figure class="mb-4">
  <img src="/assets/images/wubbler/wubbler-fx.webp" srcset="/assets/images/wubbler/wubbler-fx.webp 1024w, /assets/images/wubbler/wubbler-fx@2x.webp 2048w" sizes="(max-width: 860px) 92vw, 720px" alt="Wubbler 1.0 FX tab: Chorus, Squash, Width, and Clipper modules in a row" width="1024" height="669" loading="lazy" decoding="async" class="img-fluid rounded shadow-sm">
  <figcaption class="small text-muted mt-2">FX: Chorus, Squash, Width, and Clipper.</figcaption>
</figure>

Wubbler is a monophonic bass synthesizer for riddim, dubstep, and DnB. One voice, two oscillators plus a sub, a resonant filter, a growl stage, and a modulation matrix that makes it wobble. The tube flavor is in the growl stage: tube drive, a wavefolder, and a distortion stage that includes a tube mode.

## Where it runs

Wubbler 1.0 is a **VST3** instrument. It makes sound from MIDI notes and has no audio input.

- **macOS 11** (Big Sur) or newer. Universal: native on Apple Silicon and Intel.
- **Windows 10 or 11**, 64-bit (x64).
- Any DAW that loads VST3 plug-ins, including Ableton Live, Reaper, Bitwig, FL Studio, Cubase, and others.

**Logic Pro is not supported in 1.0.** Logic only loads Audio Units, and the AU version is coming later.

The Windows installer is not code-signed yet, so Windows may show a SmartScreen prompt. Choose **More info**, then **Run anyway**.

How to install and uninstall, where presets live, and a five-step first sound are in the [Quickstart](/projects/wubbler/quickstart/). If it does not show up in the plug-in list, start with [Support](/support/).

## What's on the panel

The window has a preset browser and three tabs: **Main**, **Mod Matrix**, and **FX**.

- **Main** holds the oscillators, the filter (including notch, vowel, and comb), the sub and voice controls, envelopes, two LFOs, cross-mod, the growl stage, four macros, and master gain. A safety limiter at -0.1 dBFS sits at the end of the chain.
- **Mod Matrix** has 16 slots. Sources include both LFOs, the three envelopes, velocity, mod wheel, aftertouch, pitch bend, key track, and the four macros.
- **FX** runs after the synth, always in this order: Chorus / Unison, Multiband Squash, Width, then Clipper / Punch. All four are off by default. Chorus and width make the output stereo; the sub stays mono.

## Factory presets

The plug-in ships with **41** factory presets: Riddim, Dubstep, DnB, Talking, and Growl, eight each, plus Init. They are read-only. Every factory preset except Init labels the four macros the same way &mdash; **M1 Wub**, **M2 Grit**, **M3 Space**, and **M4 Squash** &mdash; and they load at 0%. The wobbles are tempo-synced, so the Quickstart lists a tempo for each category.

Your own presets are `.wubpreset` files, separate from the factory bank. The Quickstart has the folders for macOS and Windows.
