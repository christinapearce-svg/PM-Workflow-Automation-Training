# Phase 0 Record: PM Workspace Onboarding Training

**Project:** Onboarding training for the 24G PM Cowork Framework (2988-2-pm-workspace)
**Requested by:** Lead Product Development PM
**Prepared with:** Chris Pearce
**Date:** 2026-08-14
**Phase 0 state:** B (analysis partial). The problem, audience, cause type, and success measure were established in intake conversation. Remaining unknowns are recorded below as declared assumptions.

## Problem Statement

24G project managers have not yet adopted the PM Cowork Framework. The workspace, its SOP (v2.32), and its 21 PM skills exist and are mature, but PMs outside the framework's author are not running it. This is a proactive capability rollout, not a corrective intervention. There is no performance-failure evidence to cite because the behavior does not exist yet; the gap is the absence of the behavior itself.

**Cause:** Skills gap. The framework is new to the audience, and the workflow assumes tool fluency (git, Cowork, Linear conventions) that most of the audience does not have. No environmental or motivational cause identified; leadership is sponsoring adoption.

**Gap type:** Skills, with a substantial knowledge (terminology and concepts) foundation required first because the audience is treated as complete novices.

**Audience:** 5 to 6 current 24G PMs of varied experience, plus all future PM new hires. Content is pitched to a complete-novice baseline for git, Cowork, and the framework. The training must work both as a facilitated rollout for the current group and as standing self-serve onboarding for new hires working alone.

**Success measure (confirmed):** A trained PM, unassisted, can (1) clone the repo, install skills and connectors, and complete the SOP section 7 onboarding checklist; (2) bootstrap a session on a real product and process a meeting transcript; and (3) take a PRD through authoring, sync check, and GitHub publish while following governance rules.

## Declared Assumptions

`[DECLARED ASSUMPTION]` Time-to-competency target is roughly two weeks from a new PM's start. Basis: none given; inferred from the SOP's "productive in 30 seconds" ambition and typical onboarding windows. `[RISK]` If the lead PM expects day-one competency or a single workshop, course scope and modality change materially.

`[DECLARED ASSUMPTION]` The primary client is the Claude Cowork desktop app, with Claude Code CLI treated as a variant path. Basis: SOP section 1.3 lists Cowork as the prerequisite; ONBOARDING supports both. `[RISK]` If some PMs run CLI-only, the skill-installation module teaches the wrong mechanics for them.

`[DECLARED ASSUMPTION]` Trainees can be given a safe practice product folder (or sandbox branch) so they can run bootstrap, transcript processing, and a PRD revision without touching live client products. Basis: none; nothing in the docs describes a training sandbox. `[RISK]` Without one, hands-on practice happens on production context files and Linear tickets, and the highest-risk behaviors (writes, commits) can't be practiced safely.

`[DECLARED ASSUMPTION]` Delivery modality is open. Objectives are modality-neutral. `[RISK]` None yet; must be decided in Design.

## Flags

`[FLAG]` The four source documents disagree on skill counts: README says 13 skills, ONBOARDING says 20, CLAUDE.md and SOP v2.32 say 21 PM skills across 25 folders. The SOP is canonical. Training content must be built against the SOP and dated, because the framework changes monthly.

`[FLAG]` Source coverage is partial. Only the four root docs (README, CLAUDE.md, ONBOARDING, SOP) were available. The skills/ SKILL.md files, templates, and a reference product folder were not reviewed. Objectives are complete at the workflow level; Development-phase content for individual skills will need the full repo.

`[FLAG]` ONBOARDING documents a known gotcha: installed skill bundles have not always matched the documented skill list. The training must teach verification as a step, not assume a clean install.
