# Changelog

All notable changes to the WGNR Sounds Record Label project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased] — 2026-12-10

### Changed
- **DOX sweep (2026-12-10):** 26 defects corrected across the 5 top-level contracts. Root `AGENTS.md`: retired the stale `v1.2 Scope Boundary` (which forbade scaffolding `agents/`/`skills/` that have existed since v2) in favour of `Current Build State`; corrected the wOS-wiring claim (wired at `.a0proj/instructions/00-wgnr-ai-os.md`, not a v2 deliverable); corrected "departments are NOT agent profiles" (20 profiles are registered); Hierarchy listed 3 contracts when 8 exist; Child DOX Index was missing 4 entries; PRD cited as v1.2 (is v3.0). `.a0proj/agents/AGENTS.md`: Child DOX Index 18 → 20 rows (`master-engineer` and `producer` were unindexed); the 3 Studio engineering roles were buried in the department table — split into their own section; Captain row claimed 5 label-specific skills (there are 10). `.a0proj/skills/AGENTS.md`: verification claimed 10 directories when 12 existed. `prds/AGENTS.md`: label PRD cited v1.1 (is v3.0), video PRD cited "v1.1.1 draft" (is v1.2.0 CANCELLED), "agent profiles deferred to v2". `docs/AGENTS.md`: "currently empty at v1" when 27 markdown files exist; index missing `brand-assets/` and `mailbox/`.
- **Visual Production Layer resolved as dormant (2026-12-10):** the governing PRD carries status CANCELLED (v1.2.0, 2026-09-15). No artifact under `docs/video-pipeline/velvut/` has been modified since 2026-09-15 18:05, confirming the layer is not an active workstream. The 3 video profiles and 2 video skills stay registered as dormant scaffold; revival requires an explicit Principal order plus a PRD status change. Documented in root `AGENTS.md` and both layer tables.
- **wOS spec version pin** `.a0proj/.wos-version` 0.11 → 0.12, matching the ratified spec now injected via `00-wgnr-ai-os.md`.

### Removed
- **21 ad-hoc backup files** deleted (15 git-tracked, 6 untracked): `.pre-unified-presets.bak`, `.bak-remap-20261109`, `agents.json.corrupt.bak`, `AGENTS.md.bak-pre-preset-refresh-20261116`. All were superseded copies; the tracked ones remain recoverable from git history. `.gitignore` now covers `*.bak`, `*.bak-*`, `*.pre-*.bak` so they do not re-accumulate.
- **`.a0proj/skills/humanizer/`** removed — it held one symlink and no `SKILL.md`, so it was never a skill. The calibration asset it pointed to (`/a0/usr/plugins/wgnr_ai_os/assets/voice_calibration_wagner.md`) is untouched and remains available to the plugin-level humanizer skill.

### Added
- **`.a0proj/instructions/12-wgnr-execution-silence.md`** brought under version control — it was already active in the prompt but untracked.

## [Unreleased] — 2026-12-05

### Added
- **Velvut preset-index pilot (2026-12-05):** `docs/2026-12-05-velvut-preset-index-pilot-its-a-new-day.md` — flat build-card table (plugin / start-from / adjustments / how-to-play) for "It's A New Day?" Layer 2 saw bass (G#m, 4/4, 150 BPM canonical; 145 Style-Notes conflict flagged). Preset names deliberately UNCONFIRMED pending Principal audition — no invented names per the GarageBand guide's naming discipline. Rebuilt once after Principal feedback: the initial structured index was "very hard to follow"; flat table format now the standard for these cards.
- **Sound-matching research (2026-12-04/05):** verified no tool matches a preset to reference audio (real gap); DDSP-VST (Magenta) is the only verified reference-audio-to-timbre compass (AU-vs-VST format UNVERIFIED — GarageBand needs AU); ACE-Step 1.5 verified features (Reference Audio Input, Repaint & Edit, Track Separation, Multi-Track, Vocal2BGM) — no full song-to-song mode; Jammable is the only purpose-built song-to-song cover found (commercial terms undocumented). Session memory `sZdzWSNWTA` carries the full findings.

## [Unreleased] — 2026-12-04

### Added
- **Velvut catalog fully documented (Principal session, 2026-12-03/04):** all 18 vault lyric files now carry `tempo`, `key`, `time_signature` and `facts_source` frontmatter — 17 complete, `bad` carries 4/4 only (Principal left BPM and key blank). New song **My Badge** added (148 BPM, A#m, 4/4; controls Weirdness 50% / Style Influence 43% / Audio Influence 51% / Variety Off / Max Mode On). Songbook expanded 9 → 16 catalog rows + 2 piano ballads = 18, matching the file count exactly.
- **`velvut-songbook.md` Key and Time sig. columns** — both tables now carry them as explicit fields per the standing rule, populated from live frontmatter rather than transcribed.

### Changed
- **Principal-wins ruling on song facts (2026-12-03):** when Suno Studio readings conflict with older documented values, the Principal's reading governs because he recreated several songs in Suno. Applied to six tempo conflicts and one key change. **Is This How It Ends? key changed Am → A#m**, superseding the 2026-09-14 "do not reopen" ear ruling; the prior value is retained in `key_prior_superseded` on the file so the history is not erased.
- **Songbook factual corrections:** Is This How It Ends? was recorded as `Fm (unresolved)` contradicting the Principal's 2026-09-14 Am ruling — corrected; "All songs `status: draft`, `album: TBD`" was false (two are `final`, one has a named album) — corrected; stale lyric-file count corrected twice as files were added.

### Fixed
- **MIDI cleaning pipeline defect (2026-12-03):** `velvut_midi_clean.py` used file-level drum detection, which ghost-purged 1,373 percussion hits from a mixed-channel `Risers.mid` (42% note loss). Fixed to per-note channel-9 exemption. 24/24 stems of "Lying Too" re-cleaned and verified: 30,022 → 27,737 notes, originals byte-identical, tempo maps preserved.

## [Unreleased] — 2026-11-08

### Added
- **Bob Ludwig mastering persona (Principal direction):** master-engineer profile v1.1.0 — Ludwig doctrine in `_context.md` + specifics prompt (dynamics are the punch, loudness-war resistance, less-is-more, whole-song assessment); new skill `.a0proj/skills/loudness-conformance/` (v1.0.0) carries the method layer + punch doctrine, and resolves the dangling `skills_enabled` reference in the profile yaml. Skills index corrected to 10 entries (was drift at 7: stem-mix-protocol, suno-prompt-compatibility-spec, loudness-conformance were unindexed). Persona lineage stated correctly: Ludwig is Sterling Sound (VP, early career) → Gateway Mastering founder.

### Changed
- **Distributor correction (Principal directive, 2026-11-08):** DistroKid account canceled; **RouteNote is the sole distributor since 2026-11** (DistroKid was distributor 2023–2026). All current-fact surfaces updated across 4 scripted passes (~240 replacements in 50+ files): both PRDs, root/docs/prds AGENTS.md chains, all 20 agent `_context.md` / `agent.yaml` / role prompts, project.json, and the 7 label skills (distrokid-delivery skill body now documents the RouteNote pipeline under its grandfathered name). Historical records (dated session docs, PRD changelog rows) intentionally untouched. Recorded to memory `PpaNsuvhiC`. Open item: renaming the `distrokid-delivery` skill directory is a structural change pending Principal decision.

## [Unreleased] — 2026-09-15

### Added
- Visual Production Layer scaffold complete (SysOp, 2026-09-09): 3 agent profiles (`video-director`, `video-engineer`, `video-coordinator`) under `.a0proj/agents/` + 2 skills (`velvut-visual-constitution`, `comfyui-video-pipeline`) under `.a0proj/skills/`; `agents.json` v4.0.0 (17 agents); `.a0proj/agents/AGENTS.md` Visual Production Layer section + Child DOX rows; skills index extended to 7. Draft-First gate (GATE-1–GATE-6) and Velvut Visual Constitution (C1–C10) embedded verbatim in skill logic. MPS compatibility probe DEFERRED — requires host-bridge session (see sysop dev-ticket note).
- `.a0proj/scripts/validate_agent_yamls.py` — standalone agent.yaml health check (stdlib+PyYAML; per-agent OK/FAIL, exit 1 on failure). Closes the guard deliverable of `dev-tickets/dev-ticket-2026-08-31-agent-yaml-parse-failures.md` alongside the framework-level warning + agents.json cross-check guards shipped in Agent Zero `helpers/subagents.py` (sysop dev-ticket-2026-09-06-agent-yaml-silent-drop-guard, break-tested 2026-09-06).
- `prds/PRD-wgnr-sounds-video-production.md` (v1.0.0 draft) — Visual Production Layer: 3 video agents (`video-director`, `video-engineer`, `video-coordinator`) + 2 skills; local ComfyUI / open-weights (LTX-Video, HunyuanVideo) pipeline on Mac Studio M2 Ultra MPS; Velvut Visual Constitution; Draft-First render gating; first deliverable Velvut "Take Me Back" music video. `prds/AGENTS.md` Child DOX Index extended.
- SysOp scaffold ticket: `wgnr_ai_sysop/dev-tickets/dev-ticket-2026-09-06-wgnr-sounds-video-team-scaffold.md` (P1). Cloud video generation (Runway) permanently out of scope per Principal (budget loss, no deliverable).
- SysOp framework ticket: `wgnr_ai_sysop/dev-tickets/dev-ticket-2026-09-06-agent-yaml-silent-drop-guard.md` (P2) — silent agent.yaml parse-drop guard; local originating ticket annotated with the cross-file.
- SysOp build PRD filed: `wgnr_ai_sysop/prds/PRD-wgnr-sounds-video-team-scaffold.md` (their template; SysOp index row added). Label PRD stays authoritative for domain spec. Both SysOp tickets restructured to full TEMPLATE.md shape (info table, assignee/related, Malfunction/Root cause for the guard).
- BPM resolved (Principal-declared): "Take Me Back" = 151 BPM, 4/4 (~397 ms/beat, ~1.588 s/bar) — applied across PRD (Goals, Sonic Identity, Open Question 1) and counter-prompt.

### Changed
- Bumped wOS conformance reference from v0.7 to v0.8 across 14 agent prompt files in `.a0proj/agents/`. Cross-project wOS propagation per sysop Task #2 — canonical wOS is v0.8 per `/a0/usr/plugins/wgnr_ai_os/prompts/wos-spec.promptinclude.md`.
- README consistency fix per Principal rulings (2026-09-15): roster AI-involvement taxonomy corrected (Wágner: no AI; Velvut: Suno ideation collaborator only, never generator), legal entity string corrected to WGNR, LLC — aligned with sysop global knowledge identity docs. Sweep extended: correction applied to all agent `_context.md` roster tables, `beg-catalog-metadata` SKILL.md, and the PRD §6.2 current-status line; suno-prompter workflow vocabulary (PRD §5.4 "Suno-assist" term, which now mismatches Wágner's no-AI status) intentionally left for a PRD §5.4 revision.
