# Learning Objectives: PM Cowork Framework Onboarding

**Source of truth:** SOP.md v2.32 (August 2026), CLAUDE.md, ONBOARDING.md, README.md from twentyfourg/2988-2-pm-workspace
**Audience:** 24G project managers, complete-novice baseline (no assumed git, Cowork, or framework knowledge), plus future new hires as self-serve onboarding
**Verb framework:** Bloom's Taxonomy (1956), cognitive level noted per objective
**Date:** 2026-08-14

Terminal objectives (TO) define what a PM can do at course completion. Enabling objectives (EO) are the building blocks beneath each, sequenced from terminology up. Together the six terminal objectives cover the confirmed success bar: environment setup through the onboarding checklist, an unassisted session loop with transcript processing, and a PRD carried through authoring, sync check, and GitHub publish under governance rules.

---

## TO1: Framework Foundations

**Given the framework documentation, the PM will explain the purpose, architecture, and information flow of the PM Cowork Framework, including a correct ranking of the source of truth hierarchy and an accurate trace of one decision from its source to the PRD and Linear.** *(Comprehension)*

- **EO 1.1** Define, in their own words, each term on the framework glossary: workspace, repository, context files, PROJECT_CONTEXT.md, DECISION_LOG.md, ACTION_TRACKER.md, PRD, flow file, EARS notation, feature corpus, skill, trigger phrase, MCP connector, champion, publish layer, drift, transcript manifest, and `_artifacts`. *(Knowledge)*
- - **EO 1.2** State the three PM pain points the framework was built to solve: context loss between sessions, decision tracking drift, and document version sprawl. *(Knowledge)*
  - - **EO 1.3** Rank the five information sources in the source of truth hierarchy (repo, Linear, publish layer, Google Drive, local files) and state which source wins when two conflict. *(Comprehension)*
    - - **EO 1.4** Match each of the three context files to its purpose and to the skills that primarily update it. *(Knowledge)*
      - - **EO 1.5** Locate, in a cloned copy of the repo, the SOP, a product's context files, a numbered PRD folder, the skills folder, REGISTRY.md, and the templates folder. *(Knowledge)*
        - - **EO 1.6** Trace the path of a decision from a meeting transcript or Slack thread, through PM confirmation, into DECISION_LOG.md with a DEC-ID, and onward to the PRD and Linear. *(Comprehension)*
          - - **EO 1.7** Distinguish durable, tracked files (context files, PRDs, transcripts) from ephemeral `_artifacts/` outputs, given a mixed list of session outputs. *(Comprehension)*
            - - **EO 1.8** Explain why the repo, not Linear or Google Drive, is the canonical home for PM context and requirements. *(Comprehension)*
             
              - ## TO2: Environment Setup
             
              - **Given a GitHub org invitation and the Claude desktop app, the PM will set up a complete working environment, verified by Claude listing all five connectors and the full PM skill set in a live session.** *(Application)*
             
              - - **EO 2.1** Define the git terms the framework depends on: repository, clone, branch, main, commit, push, pull, pull request, merge, and merge conflict. *(Knowledge)*
                - - **EO 2.2** Describe what each of the five required MCP connectors (Linear, Slack, Google Drive, Gmail, GitHub) contributes to a session. *(Comprehension)*
                  - - **EO 2.3** Clone the 2988-2-pm-workspace repo to their machine after accepting the twentyfourg org invite. *(Application)*
                    - - **EO 2.4** Enable all five MCP connectors in their client's settings. *(Application)*
                      - - **EO 2.5** Install the PM skills for their client: the `24g-pm-flow` plugin plus repo-only skills on Cowork, or repo auto-discovery on Claude Code CLI. *(Application)*
                        - - **EO 2.6** Verify the environment by asking Claude to list its connectors and skills, comparing the results against the CLAUDE.md skill table, and reporting any gap to the champion rather than working around it. *(Application)*
                          - - **EO 2.7** Set up the two git safety hooks (auto-pull health check, branch guard) and state what each one prevents. *(Application)*
                           
                            - ## TO3: The Core Session Loop
                           
                            - **Working in a live or sandbox product folder, the PM will run a complete unassisted session: bootstrap, transcript processing with confirmed decision and action capture, and a GitHub publish at session end.** *(Application)*
                           
                            - - **EO 3.1** State the two non-negotiable session bookends: "Load project context" at start, "Publish to GitHub" at end. *(Knowledge)*
                              - - **EO 3.2** Select the correct product folder as the Cowork workspace and explain why skills mis-orient when the wrong folder is open. *(Application)*
                                - - **EO 3.3** Run session-bootstrap and interpret each section of the briefing: sprint snapshot, blockers, recent decisions, live updates, code activity, and the inbound inbox. *(Application)*
                                  - - **EO 3.4** Process a Tier 1 meeting transcript: review every extracted decision, action, and status update; confirm, edit, or reject each; and check that assigned DEC and A/C IDs continue the product's existing sequence. *(Application)*
                                    - - **EO 3.5** Distinguish Tier 1 transcripts (stakeholder, client, weekly meetings, full extraction) from Tier 2 (dev standups, summary scan). *(Comprehension)*
                                      - - **EO 3.6** Run context-refresh and slack-decision-capture at their recommended points in the weekly cadence. *(Application)*
                                        - - **EO 3.7** Apply the confirmation gate on every write: review Claude's drafted changes to context files before approving, and never accept a reported write that was not shown first. *(Application)*
                                          - - **EO 3.8** Publish session changes to GitHub with a commit summary that references what changed and from what source. *(Application)*
                                           
                                            - ## TO4: The PRD Lifecycle
                                           
                                            - **Given a product with logged decisions, the PM will carry a PRD change from drift detection through branch-based revision, PR merge, publish layer sync, and team notification, preserving all unchanged content verbatim.** *(Application)*
                                           
                                            - - **EO 4.1** State the EARS requirement format: WHEN [trigger condition] THE SYSTEM SHALL [observable behavior]. *(Knowledge)*
                                              - - **EO 4.2** Write a requirement in EARS notation that passes all four SOP quality checks: testable, specific trigger, observable behavior, no implementation detail. *(Synthesis)*
                                                - - **EO 4.3** Describe the anatomy of a PRD folder: PRD_META.md, individual flow files with their Summary and Design References sections, and PRD_APPENDIX.md. *(Comprehension)*
                                                  - - **EO 4.4** Run prd-sync-check and classify each drift finding by severity (High, Medium, Low) and by type (decision drift versus publish gap). *(Analysis)*
                                                    - - **EO 4.5** Differentiate changes that commit directly to main (context files, SOP) from changes that require a feature branch and PR (any PRD file), and state why the PR diff is the audit trail. *(Analysis)*
                                                      - - **EO 4.6** Execute a PRD revision with prd-authoring end to end: branch creation, review of proposed flow edits, PRD_META version bump, PR merge, publish layer sync, Slack notification with TLDR, and Linear issue updates. *(Application)*
                                                        - - **EO 4.7** Explain what ship-prd does when a PRD moves from Active to Shipped, and when corpus-sync backfill is used instead. *(Comprehension)*
                                                         
                                                          - ## TO5: Governance and Guardrails
                                                         
                                                          - **Given realistic scenario descriptions, the PM will judge whether an action complies with framework governance and state the correct behavior for each violation, covering Linear write rules, file ownership, and the confirmation gate.** *(Evaluation)*
                                                         
                                                          - - **EO 5.1** State the hard-stop rule for Linear writes: every create and update is drafted as a markdown preview with live links and approved by the PM before posting, unprompted. *(Knowledge)*
                                                            - - **EO 5.2** Identify content that must never appear in Linear: internal PM tags (DEC-XXX, A-XXX, C-XXX) and literal backslash-n escape sequences. *(Knowledge)*
                                                              - - **EO 5.3** Sequence the weekly cadence: Monday sprint orientation, agenda generation the day before the weekly meeting, transcript processing within an hour of any meeting, Friday Slack decision sweep. *(Knowledge)*
                                                                - - **EO 5.4** Identify who edits what: PMs own context files and PRDs, engineers read them and work in Linear, and input from engineers routes through the PM. *(Knowledge)*
                                                                  - - **EO 5.5** Explain why decisions are never deleted and how a superseding decision (via the Supersedes field) is the correct way to reverse one. *(Comprehension)*
                                                                    - - **EO 5.6** Judge, for a set of scenario descriptions, whether the PM's action followed governance rules, and state the correction where it did not. *(Evaluation)*
                                                                      - - **EO 5.7** Locate the SOP section or troubleshooting entry that resolves a given problem, such as unrecognized skills, a stale context warning, or a denied GitHub push. *(Application)*
                                                                       
                                                                        - ## TO6: Product Initialization
                                                                       
                                                                        - **Using the repo templates and REGISTRY conventions, the PM will initialize a new product folder through conversation with Claude, confirm every drafted file before commit, and verify that a fresh session orients correctly on the new product.** *(Application)*
                                                                       
                                                                        - - **EO 6.1** Name the four starter templates copied into every new product folder: PROJECT_CONTEXT, DECISION_LOG, ACTION_TRACKER, and TRANSCRIPT_MANIFEST. *(Knowledge)*
                                                                          - - **EO 6.2** State the naming conventions for product folders, PRD folders, branch names, and decision and action IDs. *(Knowledge)*
                                                                            - - **EO 6.3** Set up a new product folder by directing Claude conversationally, reviewing the drafted PROJECT_CONTEXT.md and REGISTRY.md row (exactly one champion, Watch off to start) before anything is written or committed. *(Application)*
                                                                              - - **EO 6.4** Verify the initialization by opening a fresh session on the new folder, loading project context, and confirming Claude orients correctly. *(Application)*
                                                                               
                                                                                - ---

                                                                                ## Coverage map against the confirmed success bar

                                                                                Clone, install, onboarding checklist maps to TO2 (all EOs). Bootstrap and process a transcript unassisted maps to TO3. PRD through authoring, sync check, and publish maps to TO4, with the session-end publish habit in EO 3.8. Governance compliance throughout maps to TO5. TO1 supplies the novice terminology floor everything else stands on; TO6 completes the SOP section 7 and 8 onboarding scope.

                                                                                ## Notes for Design phase

                                                                                `[FLAG]` EO 3.4, 3.7, 4.6, 5.6, and 6.3 involve writes to shared systems. Design needs a sandbox product folder or equivalent so these can be practiced, not just described.

                                                                                `[FLAG]` Assessment levels must match objective levels: EO 5.6 needs scenario judgment items, EO 4.4 needs classification exercises, and TO2 through TO4 need performance checklists, not recall quizzes.

                                                                                `[DECLARED ASSUMPTION]` Objectives assume Cowork as the primary client; CLI-specific setup differences surface only inside EO 2.5. If any PM is CLI-primary, Design should branch that module.
