# Harmony Companion

> **A focused music-theory and harmony companion for guitarists. You type a chord progression; it tells you what is going on and what you could play instead.**

**Status:** Working app — web and desktop from one codebase · 479 automated tests passing

## The idea

Learning harmony on guitar usually means abstract theory on one side and a fretboard on the other. Harmony Companion sits in the middle: you build a progression as a line of chord blocks, hear it, and read why it works — with no staff, no bar lines and no notation to learn.

The analysis engine is **deterministic**. Every chord reading, key, scale and suggestion comes from a named music-theory rule, so every answer can be checked by hand. AI is kept for later: proposing and explaining creative alternatives, never doing the chord parsing or scale calculations.

```text
Gm7  –  Emaj  –  Ebm7
```

## What it does

- **Progression editor** — chord blocks with per-chord parse readout, roman numeral and length in beats
- **Key panel** — detected key, confidence, alternative keys you can switch to, and warnings
- **Ideas** — flavour, passing, substitution and turnaround chords, each with its reason and a *Hear it* button
- **Scales** — suggested scales per chord with chord tones, guide tones and avoid notes highlighted
- **Voice leading** — shared notes and shortest-path motion between chords
- **Reading a progression** — "what this is" comes before "what to do about it"
- **Playback** — Web Audio synth with tempo, chord length and looping; six guitar voices
- **Rhythm & strumming** — 32 strumming patterns across eight idioms, with playback that actually strums
- **Licks & library** — generated licks with difficulty tiers, fingering diagrams and fretboard positions; original starter licks written as TAB
- **Improvisation & solo plans** — how to sustain a line over changes as concrete moves, with the notes for the chords on screen
- **Song forms** — nine whole forms, from a 12-bar blues to a 32-bar AABA, with a roadmap that follows the playing
- **Tab checker & shareable links** — paste any tab and have it read back; a tab travels in the address bar
- **Listening** — press *Listen*, play a progression, and the app hears the chords and writes them down as editable chips (single-note tuner included)
- **AI lines** — built and wired behind a future paid tier: the model proposes, the engine validates and explains; a line it cannot justify is refused with its reasons

Every suggestion explains why it works:

```text
Suggestion: D7 -> Gm7
Reason: D7 is the dominant of Gm7. Its major 3rd, F#, is a semitone below G and
  pulls straight into it, so the chord sounds like it is leaning. Written as V7,
  it is not part of G minor — which is exactly why it sounds like a brief trip
  outside the key.
Play: D7 - Gm7
```

## Design intent

- **The progression is a line of chord blocks you edit directly, not a score**
- **The shell fills the window and never scrolls** — the progression and transport stay put
- **Length lives on the chord, not in a separate timeline**
- **Every answer is explainable** — the explanation text matters as much as the chords

## Architecture at a glance

```text
Tauri 2 desktop shell (Rust)
        │
        ▼
React 19 + TypeScript frontend
        ├── engine/      deterministic harmony analysis (pure, no I/O)
        ├── audio/       Web Audio synthesis for auditioning
        └── components/  the panels
```

One toolchain, a small binary, and the same app in the browser or on the desktop.

## Status

- Verified 2026-09-20: 479 tests pass, type-check and production build clean; the app has been driven end to end in a real browser — audio, six distinct guitar voices, chord listening, song forms and the microphone flow
- Listening has been verified against synthesised harmonic series; a real guitar through a real microphone is the next real-world test
- Web deployment (host, domain, HTTPS, accounts, billing) is still open
- MIDI export and MIDI output are not started
- The shape of the paid product — licks, the library, or generation — is still undecided

## Demo

The app is not publicly hosted yet. For an early demo or walkthrough, open an issue here or reach [@jidemobell on GitHub](https://github.com/jidemobell).

## Source code

The source code for Harmony Companion is **private**. This repository is a public preview containing documentation only.

---

© 2026 Olajide Olaniyan (Atensai). All rights reserved. See [LICENSE](LICENSE).
