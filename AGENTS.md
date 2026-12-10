# WGNR Sounds Label

## Purpose

WGNR Sounds is a **division of wgnr.ai** (parent-child) — the virtual representation of a real-world independent record label owned by Wagner dos Santos. This project is the operational backbone for label functions, including creative signing (A&R), go-to-market (marketing, distribution, publicity), back-office (legal, royalties, Music Publishing sub-entity), the studio side (recording and engineering), artist relations, sync licensing, and overall label management. The canonical 10-department catalog lives in `prds/PRD-wgnr-sounds-label.md` §7. **WGNR Sounds Music Publishing** (ASCAP-registered) is documented as a sub-entity under §7.5 Legal & Business Affairs in the PRD.

## Project Identity

- **Display name:** WGNR Sounds Record Label
- **Directory name:** `wgnr_sounds_label`
- **Brand:** Division of wgnr.ai (parent-child relationship; until a dedicated WGNR Sounds brand guide ships, the **wgnr.ai brand guide is the active brand source** — see "Brand Identity" below and PRD §4 for the shared-until-dedicated rule).
- **Genre scope:** Multi-genre / eclectic. A&R is taste-maker rather than genre specialist. Departments are genre-agnostic.

## DOX Framework

This project follows the wgnr.ai Ops DOX framework. AGENTS.md files are binding work contracts. Read this file and every AGENTS.md on the path to any target before editing.

The canonical wOS behavioral standard lives at `/a0/usr/plugins/wgnr_ai_os/prompts/wos-spec.promptinclude.md`. wOS is wired into this project at `.a0proj/instructions/00-wgnr-ai-os.md` (version pinned in `.a0proj/.wos-version`).

## Core Contract

- AGENTS.md files are binding work contracts for their subtrees.
- Departments are **functional domains** in the PRD (§7) and are realized as project-scoped agent profiles under `.a0proj/agents/` — 20 profiles registered in `.a0proj/agents.json`.
- Brand identity references use the **wgnr.ai brand guide** as the active source for color and typography tokens, until a dedicated WGNR Sounds brand guide ships (shared-until-dedicated rule per PRD §4). The active brand guide path is exposed via `.a0proj/variables.env` as `WGNR_SOUNDS_ACTIVE_BRAND_GUIDE`.
- WGNR Sounds-specific brand assets (logos, future dedicated brand guide) live at `docs/brand-assets/`, documented in the PRD's §4.1. Do not duplicate or relocate them.

## Read Before Editing

1. Read this AGENTS.md (project root).
2. Walk to the target path; read every AGENTS.md found.
3. Use the nearest AGENTS.md as the local contract and parent docs for repo-wide rules.

## Update After Editing

Every meaningful change requires a DOX pass before the task is done. The project carries 8 AGENTS.md contracts (root, `.a0proj/agents/`, `.a0proj/skills/`, `prds/`, `docs/`, `docs/brand-assets/`, `docs/video-pipeline/velvut/`, `dev-tickets/`); update the relevant doc and refresh any Child DOX Index it carries.

## Hierarchy

- Root AGENTS.md — project purpose, identity, and top-level rules.
- `.a0proj/agents/AGENTS.md` — project-scoped agent profiles (20).
- `.a0proj/skills/AGENTS.md` — project-scoped label-specific skills (10).
- `prds/AGENTS.md` — Product Requirements Documents (build contracts).
- `docs/AGENTS.md` — Human-facing documentation (governance, design notes, runbooks).
- `dev-tickets/AGENTS.md` — Engineering tickets.

## Style

- Keep AGENTS.md files concise, current, and operational.
- Document stable contracts, not diary entries.
- Document the parent-child brand relationship (WGNR Sounds is a division of wgnr.ai; until a dedicated WGNR Sounds brand guide ships, the wgnr.ai brand guide is the active source per the shared-until-dedicated rule).

## Mailbox (docs/mailbox/)

A persistent dropbox for project-relevant files that survive across sessions. When the Principal drops a file here, the file is durable context that future sessions should pick up.

- **Purpose:** Cross-session file handoff (Principal drops a PDF/reference the project should know about)
- **Session-start scan:** Scanned on every `/start` invocation (project-scoped) and `/start-all` invocation (sysop cross-project view). New or modified files appear in the mailbox summary.
- **Behavior:** Read any file present, treat contents as authoritative Principal context, integrate with existing project state.
- **Trust:** Files here are Principal-authored. They override project AGENTS.md only when Principal intent is explicit; otherwise integrate with existing rules.
- **Default scan window:** 30 days mtime. Older files stay silent unless explicitly opened.

## Child DOX Index

| Path | Scope |
|---|---|
| `prds/AGENTS.md` | Product Requirements Documents — build contracts (label PRD v3.0, video PRD v1.2.0 CANCELLED) |
| `docs/AGENTS.md` | Human-facing docs hub — build guides, briefs, Suno conversion prompts, bio drafts, harness traces |
| `dev-tickets/AGENTS.md` | Engineering tickets — bug fixes, scaffold defects, framework gaps |
| `.a0proj/agents/AGENTS.md` | Project-scoped agent profiles — Captain, 10 departments, 3 Studio engineering roles, 3 Creative Production Layer, 3 Visual Production Layer |
| `.a0proj/skills/AGENTS.md` | Project-scoped label-specific skills (10) |
| `docs/brand-assets/AGENTS.md` | Brand asset rules — WGNR Sounds logos, shared-until-dedicated brand-guide rule |
| `docs/video-pipeline/velvut/AGENTS.md` | Velvut ComfyUI video-pipeline artifacts (Draft-First gate, Visual Constitution) |

## Related Paths

- **PRD:** `prds/PRD-wgnr-sounds-label.md` — v3.0 PRD (canonical department catalog, operating model, release lifecycle, brand-guide sharing rule, Creative Song-Production Layer §13)
- **Brand assets (WGNR Sounds):** `docs/brand-assets/wgnr-sounds-logos/` — 4 PNG variants dropped by Wagner on 2026-08-30 (label `wsounds-logo1a.png` through `wsounds-logo3.png`).
- **Active brand guide (shared wgnr.ai):** `/a0/usr/projects/wgnr_ai_sysop/.a0proj/knowledge/client-assets/wgnr-assets/wgnr-brand-guide.pdf` — active source for color and typography tokens until a dedicated WGNR Sounds guide ships. Exposed via `.a0proj/variables.env` as `WGNR_SOUNDS_ACTIVE_BRAND_GUIDE`.
- **wgnr.ai parent-brand logos:** `/a0/usr/projects/wgnr_ai_sysop/.a0proj/knowledge/client-assets/wgnr-assets/wgnr-logos/` — parent brand reference; usable on co-branded surfaces, NOT the WGNR Sounds label logo.
- **SysOp reference project:** `/a0/usr/projects/wgnr_ai_sysop/` — pattern reference for skeleton structure, DOX conventions, and project configuration.

## Current Build State

The v1.2 skeleton boundary is closed. The project now carries the full operational stack: the PRD at v3.0, 20 agent profiles under `.a0proj/agents/`, 10 label-specific skills under `.a0proj/skills/`, the wOS instruction set in `.a0proj/instructions/`, the knowledge base at `.a0proj/knowledge/`, and the brand-asset scaffold at `docs/brand-assets/`.

**Visual Production Layer — dormant.** `prds/PRD-wgnr-sounds-video-production.md` carries status **CANCELLED** (v1.2.0, 2026-09-15 Principal decision, assets archived). The 3 video agent profiles and 2 video skills remain registered as dormant scaffold; no video-pipeline artifact has been modified since 2026-09-15. Resolved 2026-12-10: the PRD status governs, the layer is not an active workstream, and revival requires an explicit Principal order plus a PRD status change.

## Brand Identity (Shared-Until-Dedicated Rule)

WGNR Sounds is a **division of wgnr.ai** (parent-child). Until WGNR Sounds ships its own dedicated brand guide:

1. The **wgnr.ai brand guide is the active source** for color and typography tokens (`#6EA8DB`, `#D4AF37`, `#5A6C8A`, `#2A2D32`). Use these tokens for label artifacts.
2. The **wgnr.ai brand guide path** is `/a0/usr/projects/wgnr_ai_sysop/.a0proj/knowledge/client-assets/wgnr-assets/wgnr-brand-guide.pdf` (also exposed via `WGNR_SOUNDS_ACTIVE_BRAND_GUIDE`).
3. The **WGNR Sounds logos** live in `docs/brand-assets/wgnr-sounds-logos/` (4 PNG variants) and are the primary mark for label-specific artifacts.
4. **When a dedicated WGNR Sounds brand guide ships**, drop it as `docs/brand-assets/wgnr-sounds-brand-guide.pdf` (replacing the `.gitkeep` placeholder), update `docs/brand-assets/README.md` and the PRD §4, and switch this rule to "WGNR Sounds brand guide is primary; wgnr.ai tokens are fallback."
5. **Co-branded surfaces** (e.g., a wgnr.ai dashboard that lists WGNR Sounds releases) use wgnr.ai tokens as primary, with the WGNR Sounds logo as a secondary mark.

This rule reverses the v1.1 'brand non-inheritance rule' (which incorrectly positioned wgnr.ai tokens as fallback-only). The v1.2 rule is: until a Sounds guide exists, wgnr.ai tokens ARE the active brand source. See PRD §4 for the full policy.
