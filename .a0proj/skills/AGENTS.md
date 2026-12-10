# .a0proj/skills

## Purpose

Project-scoped skills for the WGNR Sounds Record Label project — the 10 label-specific skills that translate the PRD's per-artist Suno flow, RouteNote pipeline, BEG catalog archival, ASCAP Music Publishing, roster reconciliation, the Studio engineering doctrine, and the Visual Production Layer (Velvut Visual Constitution + local ComfyUI video pipeline) into executable workflows.

## Ownership

- **WGNR Sounds Record Label project** — managed by wgnr.ai agents
- **Principal:** Wagner dos Santos

## Skills Index (10 label-specific)

| Skill | Description | Applies to |
|---|---|---|
| `suno-integration` | Per-artist Suno role mapping for WGNR Sounds. Identifies Suno role (100% AI vs. Suno-assist), routes master source (Suno vs. Studio), and ensures metadata tagging distinguishes AI-assisted from human-recorded content. | A&R, Distribution & Digital Strategy, Legal & Business Affairs, Studio, Royalties & Finance |
| `distrokid-delivery` | The RouteNote DSP delivery pipeline for WGNR Sounds. Sole distributor since 2026-11 (DistroKid was distributor 2023–2026). Covers master upload, metadata hygiene, release calendar coordination, and editorial pitching windows. | Distribution & Digital Strategy, Operations / Label Management |
| `beg-catalog-metadata` | Historical BEG (Beloved Entertainment Group) catalog archival. Documents 4 sub-imprints (Beloved Recordings, Yum Recordings, Updego Entertainment, Beloved Soundtracks), 30+ album releases from 1995-2002, and strategic partnerships with Dinemec Records and Crane Mountain Records. | Sync Licensing, A&R, Distribution & Digital Strategy (re-release scope, TBD) |
| `ascap-publishing` | WGNR Sounds Music Publishing is the ASCAP-registered publishing sub-entity that administers performance rights for the catalog. Documents writer registration, ASCAP statement processing, and the master-rights-vs-publishing-rights distinction. | Legal & Business Affairs, Royalties & Finance, Sync Licensing |
| `rosters-and-catalog-reconciliation` | Multi-surface roster sync. Reconciles wgnrsounds.com (out of date), suno.com/@wgnrsounds (active roster), RouteNote catalog metadata, and the internal label catalog. A&R canonical; union of all surfaces. | A&R, Distribution & Digital Strategy, Operations / Label Management |
| `velvut-visual-constitution` *(dormant)* | Velvut Visual Constitution — protected per-render checklist (red-backlight-only illumination, heavy volumetric fog, crushed blacks + film grain, zero-facial-detail silhouettes, BPM-matched movement, no headbanging, baritone frontman). A render that fails any item is rejected before it reaches the Principal. Embeds the Draft-First gate verbatim (PRD §5/§6). | video-director, video-engineer (Visual Production Layer v4.0.0) |
| `comfyui-video-pipeline` *(dormant)* | Local ComfyUI video-pipeline runbook — MPS/ComfyUI ops on Mac Studio M2 Ultra (`/Users/wgnr/AI/comfyui/`), Draft-First render ladder (low-res motion-vector preview → Principal confirmation → hi-res), beat-map generation (107 BPM, 4/4 — "Is This How It Ends?", tempo superseded per Principal ruling 2026-09-14; 148 historical), ffmpeg stitch + finishing, render-output hygiene. Open-weights models only; cloud video generation permanently out of scope. | video-engineer, video-coordinator, video-director (Visual Production Layer v4.0.0) |
| `stem-mix-protocol` | Mix engineering protocol for Velvut catalog. Andy Wallace methodology, GarageBand guide specifics, dynamic automation, massive tight low-end. | mix-engineer (Studio) |
| `suno-prompt-compatibility-spec` | Canonical Suno prompt format specification — what makes a prompt verified Suno-compatible. Mandatory before any Suno prompt emission. | suno-prompter (Distribution & Digital Strategy), wgnr-sounds-captain |
| `loudness-conformance` | Mastering methodology embodying Bob Ludwig's approach — dynamics are the punch, transient preservation over level, minimal justified processing, loudness-war resistance. Carries the Velvut delivery target (-14 LUFS / -1.0 dBTP / LRA 6–10 LU), true-peak discipline, and the punch doctrine. | master-engineer (Studio) |

**Dormant skills.** `velvut-visual-constitution` and `comfyui-video-pipeline` belong to the Visual Production Layer, whose governing PRD carries status CANCELLED (2026-09-15). They remain installed and correct but are not an active workstream.

## Conventions

- Each SKILL.md follows the standard at `/a0/usr/projects/wgnr_ai_sysop/.a0proj/skills/dispatch-safety/SKILL.md` (frontmatter + body + references).
- Skills are enabled per-agent via `plugins/_skills/config.json` (`label_skills_enabled` field) and listed in each agent's `agent.yaml` under `skills_enabled`.
- Skills do NOT replace the canonical PRD; they operationalize the PRD sections named in each skill's frontmatter `Reference` field.

## Child DOX Index

| Path | Scope |
|---|---|
| `.a0proj/skills/suno-integration/` | Per-artist Suno role mapping for WGNR Sounds. Identifies Suno role (100% AI vs. Suno-assist), routes master source (Suno vs. Studio), and ensures metadata tagging distinguishes AI-assisted from human-recorded content. |
| `.a0proj/skills/distrokid-delivery/` | The RouteNote DSP delivery pipeline for WGNR Sounds. Sole distributor since 2026-11 (DistroKid was distributor 2023–2026). Covers master upload, metadata hygiene, release calendar coordination, and editorial pitching windows. |
| `.a0proj/skills/beg-catalog-metadata/` | Historical BEG (Beloved Entertainment Group) catalog archival. Documents 4 sub-imprints (Beloved Recordings, Yum Recordings, Updego Entertainment, Beloved Soundtracks), 30+ album releases from 1995-2002, and strategic partnerships with Dinemec Records and Crane Mountain Records. |
| `.a0proj/skills/ascap-publishing/` | WGNR Sounds Music Publishing is the ASCAP-registered publishing sub-entity that administers performance rights for the catalog. Documents writer registration, ASCAP statement processing, and the master-rights-vs-publishing-rights distinction. |
| `.a0proj/skills/rosters-and-catalog-reconciliation/` | Multi-surface roster sync. Reconciles wgnrsounds.com (out of date), suno.com/@wgnrsounds (active roster), RouteNote catalog metadata, and the internal label catalog. A&R canonical; union of all surfaces. |
| `.a0proj/skills/velvut-visual-constitution/` | Velvut Visual Constitution — protected per-render checklist (C1–C10): red-backlight-only illumination, volumetric fog, crushed blacks + film grain, zero-facial-detail silhouettes, posture/hair/instrument readability, BPM-matched movement bounds, no headbanging, baritone frontman. Draft-First gate embedded verbatim (PRD §5/§6). |
| `.a0proj/skills/comfyui-video-pipeline/` | Local ComfyUI video-pipeline runbook — MPS/ComfyUI ops, Draft-First render ladder (GATE-1–GATE-6), beat-map generation (107 BPM, 4/4 — "Is This How It Ends?", tempo superseded per Principal ruling 2026-09-14; 148 historical), ffmpeg stitch + finishing, render-output hygiene. Model lock stays UNVERIFIED-CLAIM until the MPS probe. |
| `.a0proj/skills/stem-mix-protocol/` | Mix engineering protocol for Velvut catalog. Andy Wallace methodology, GarageBand guide specifics, dynamic automation, massive tight low-end. |
| `.a0proj/skills/suno-prompt-compatibility-spec/` | Canonical Suno prompt format specification — what makes a prompt verified Suno-compatible. Mandatory before any Suno prompt emission. |
| `.a0proj/skills/loudness-conformance/` | Mastering methodology embodying Bob Ludwig's approach — dynamics are the punch, transient preservation, minimal justified processing, loudness-war resistance. Carries the Velvut delivery target and punch doctrine. |

## Verification

- `ls .a0proj/skills/` returns 10 skill directories, each containing `SKILL.md` (suno-integration, distrokid-delivery, beg-catalog-metadata, ascap-publishing, rosters-and-catalog-reconciliation, velvut-visual-constitution, comfyui-video-pipeline, stem-mix-protocol, suno-prompt-compatibility-spec, loudness-conformance). Any additional non-skill directory under `.a0proj/skills/` (e.g. `humanizer/`, which holds only a symlinked calibration asset and no `SKILL.md`) is not counted as a skill.
- Each SKILL.md has YAML frontmatter (name, description, trigger_phrases) and a body with Purpose, canonical matrix/pipeline, and References.
