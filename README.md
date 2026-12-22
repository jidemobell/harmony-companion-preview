# Harmony Companion

> **A focused music-theory and harmony companion for guitarists. You type a chord progression; it tells you what is going on and what you could play instead.**

**Live:** [harmonycompanion.atensai.com](https://harmonycompanion.atensai.com) · [**Open the app →**](https://harmonycompanion.atensai.com/app/) — free to try, no account, no install

![Harmony Companion — the bench](assets/bench.png)

## The idea

Learning harmony on guitar usually means abstract theory on one side and a fretboard on the other. Harmony Companion sits in the middle: you build a progression as a line of chord blocks, hear it, and read why it works — with no staff, no bar lines and no notation to learn.

The analysis engine is **deterministic**. Every chord reading, key, scale and line comes from a named music-theory rule, so every answer can be checked by hand. No language model is doing the chord parsing or the theory.

```text
Gm7  –  Emaj  –  Ebm7
```

## Three surfaces

### The bench — `harmonycompanion.atensai.com/app/`

The main workspace: the pattern, its sound, and the chord you are standing on.

- **Progression editor** — chord blocks you edit directly, each showing what it was understood as, its roman numeral and how many beats it lasts
- **Detected key** — a best-fit key with confidence, alternatives you can switch to, and plain warnings when the chords are ambiguous
- **Chord panel** — what the chord is, the notes it contains, the 3rd and 7th to aim for, and the scales that fit with a reason
- **Voice leading** — how the chord moves to the next: which notes move, which stay, and whether the join sounds inevitable
- **Lines over each chord** — how to improvise over the changes: aim at one note per chord, land on guide tones, and see the notes with their string and fret
- **Playback** — Web Audio synthesis with tempo, feel and a transport that keeps the progression steady
- **Progression library** — 32 progressions and 12 song forms to start from, with a roadmap that follows the playing
- **MIDI import** — read a MIDI export from Chordify, a DAW or a phone app
- **Hear a progression** *(experimental)* — play into your microphone and the app writes the chords it heard — needs HTTPS, which the live site has
- **Save** — keep progressions you want to return to

### The engine — `#/translate=…`

"Bring a pattern. Leave with more of it." Paste a progression from a chord site, lead sheet or your own head: every chord is named, then opened up — the notes it can take, the chords it can become, and the reason for each.

![Harmony Companion — the engine](assets/engine.png)

### The checker — `#check`

"What does this tab actually say?" Paste any tab and it is read back to you: the notes it means, how far apart they are, which scales they fit, and whether the words around it match the music. It works while you paste.

![Harmony Companion — the checker](assets/checker.png)

## Design intent

- **The progression is a line of chord blocks you edit directly, not a score**
- **The shell fills the window and never scrolls** — the progression and transport stay put
- **Length lives on the chord, not in a separate timeline**
- **Every answer is explainable** — the explanation text matters as much as the chords

## Tech at a glance

| Layer | What it is |
|---|---|
| UI | React 19 + TypeScript, built with Vite |
| Harmony engine | Pure TypeScript — deterministic analysis, no I/O |
| Sound | Web Audio synthesis for chords, lines and the band |
| Notation | `tonal` for chord parsing, scales and note spelling |
| Tests | Vitest — 750 tests across 55 files |

## Status

- **Live** at [harmonycompanion.atensai.com](https://harmonycompanion.atensai.com) (landing) and [harmonycompanion.atensai.com/app/](https://harmonycompanion.atensai.com/app/) (the app), served over HTTPS (required for the microphone)
- 750 automated tests passing; type-check and production build clean
- Verified end to end in a real browser — the bench, the engine and the checker
- **Experimental:** "Hear a progression" listens through the microphone; chord recognition has been verified against synthesised audio, and a real guitar through a real microphone is the next real-world test
- **Not yet:** MIDI export and MIDI output, accounts, billing, native mobile apps

## Source code

The source code for Harmony Companion is **private**. This repository is a public preview containing documentation and screenshots only.

For questions, feedback or a walkthrough, open an issue here or reach [@jidemobell on GitHub](https://github.com/jidemobell).

---

© 2026 Olajide Olaniyan (Atensai). All rights reserved. See [LICENSE](LICENSE).
