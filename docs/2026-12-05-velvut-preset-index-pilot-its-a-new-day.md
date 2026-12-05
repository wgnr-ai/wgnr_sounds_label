---
last_updated: 2026-12-05T00:51:10-05:00
status: draft
artist: Velvut
song: It's A New Day?
pilot_layer: Layer 2 — saw bass pulse
date: 2026-12-05
author: WGNR Sounds Captain
---

# Velvut Preset Index Pilot — It's A New Day? · Layer 2 (Saw Bass Pulse)

**Purpose:** first pilot of the preset-index workflow (Principal go, 2026-12-05) — replace open-ended ear-hunting with a short named-candidate list per layer.
**Companion:** `2026-10-30-velvut-synth-rebuild-garageband-minilab-guide.md` (§2 five-layer stack, §3 layer recipes).

> **Naming discipline (unchanged from the guide):** preset names are shipped ONLY when confirmed against installed library versions. Every slot below marked `UNCONFIRMED` is a structure, not a claim — never audition from an unconfirmed name; treat it as a search location.

## 1. Song facts (verified 2026-12-05)

| Field | Value | Source |
|---|---|---|
| Key | G#m | lyric frontmatter (`its-a-new-day.md`) |
| Time signature | 4/4 | same |
| Tempo | **150 BPM** (canonical) | Suno Studio, Principal read 2026-12-03 |
| Tempo conflict | 145 BPM appears in Style Notes text — superseded by 150 reading; flagged, do not mix grids | `tempo_prior_documented` in lyric frontmatter |
| Synth-conversion prompt doc | **None exists for this song** | docs/ tree scan 2026-12-05 |
| Audio / MIDI in container | **None** — no `.wav`/`.mp3`/`.mid` for this song anywhere in project or vault | `find` scan 2026-12-05 |

## 2. Sonic targets for Layer 2 (from Style Notes, verbatim characters)

Industrial synth-rock · dark-wave · electro-industrial · **chugging low-tuned guitar** · **processed piano stabs** · bitcrushed transition noise · controlled industrial saturation · melodic minor harmony with sudden chord shifts · driving pulse · acoustic drum kit.

**Excluded (Suno Exclude Styles):** clean synth-pop, electro-pop, ballad, piano, strings, retro 80s, synthwave — the saw bass must read industrial, not retro.

## 3. Dial-in targets (guide §3 Layer 2 — the chug replacement)

- **Waveform:** 2–3 detuned sawtooths, spread ±12–20 cents
- **Filter:** low-pass 400–800 Hz, resonance 25–40% (resonance = the edge)
- **Envelope:** attack ~5 ms · decay ~120 ms · sustain ~40% · short release — **staccato**
- **Gate:** GarageBand Noise Gate before the amp; clips the tail, attack fast, release ~30 ms — without it, synth bassline; with it, palm-mute chug
- **Play:** straight eighths on root; chorus = octave jumps on last two eighths of the bar
- **Range:** C1–C2

## 4. Candidate slots

### GarageBand (stock)

| Instrument (from guide §2) | Character tags | Preset name | Status |
|---|---|---|---|
| Retro Synth (Analog) | detuned saw, resonant LPF, staccato, gated | — | UNCONFIRMED — browse category by tags in §3 |
| Alchemy (bass category) | fallback; darker, more filtered | — | UNCONFIRMED |

### Arturia Analog Lab V

| Instrument (from guide §2) | Character tags | Preset name | Status |
|---|---|---|---|
| Jun-6 V | fat analog saw, chorus-adjacent width | — | UNCONFIRMED |
| Jup-8 V | bigger, brighter saw stack | — | UNCONFIRMED |

**Name-fill path:** Wagner confirms names by auditioning in Analog Lab / GarageBand, OR provides a host path to the Analog Lab preset DB for extraction (host access tooling to be verified at that time — not yet confirmed this session).

## 5. Reference A/B setup (partially blocked)

- **Ideal:** solo T2 bass track from `master.mid` + `master-audio.wav` as the layer reference — **blocked for this song**: those assets exist only for *Is This How It Ends?*; no render/MIDI for *It's A New Day?* in-container.
- **Interim:** A/B directly against the Suno render in Suno's player; drop the WAV/MP3 (+ MIDI if exported) into `docs/` or the vault project folder to unblock per-layer slices.
- **Host-side assets (per session memory, NOT verified this session):** eight MIDI stems for this song (Bass, Brass, Drums, FX, Guitar, Keyboard, Percussion, Synth) are recorded at /Volumes/music/00-music-wgnr-sounds/.../02-velvut/00-new-day/ on the host Mac — reachable only via code_execution_remote, which is not in this session tool surface. Confirm path and pull stems when host access is available; that unblocks per-layer reference slices without waiting for a fresh Suno render.

## 6. Pilot log

| Step | Date | Result |
|---|---|---|
| Index drafted | 2026-12-05 | structure + dial-in targets complete; names pending |
| Name confirmation | — | PENDING — Wagner |
| Layer slice extraction | — | BLOCKED — audio missing |
| DDSP-VST format check (AU vs VST) | — | PENDING — before any install eval |