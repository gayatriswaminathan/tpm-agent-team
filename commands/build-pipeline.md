# Build Pipeline (generic)

A multi-phase build pipeline to run with Claude Code subagents — take a batch of work from idea/validation → parallel review → parallel build → quality gates → release. Stack-agnostic: fill the placeholders for your project. For a concrete mobile example, see `build-pipeline-mobile.md`.

> **Placeholders to set per project:**
> `<tracker>` = issue tracker (Jira / Linear / GitHub Issues) · `<PREFIX-XXX>` = ticket ID format · `<docs>` = docs tool (Confluence / Notion) · `<diagram>` = diagram tool (FigJam / Whimsical) · `<design>` = design tool (Figma) · `<lint>` = lint/static-analysis command · `<test>` = test command · `<build>` = build command · `<version-bump>` = versioning step · `<release-build>` = release build command · `<channel>` = distribution channel (app store / web deploy / package registry) · `<PROJECT>` = product name · `<core flow>` = a key user journey.

## Input
One of: a list of ticket IDs, a sprint/milestone name, or a feature-scope description.

## Pipeline — follow the sequence; do not skip phases.

### Phase -1 — Discovery & Ideation (sequential, optional) · agents: user-researcher + ideation-strategist
Only when starting from a raw idea or a pile of feedback. user-researcher synthesizes evidence into personas/JTBD and a ranked problem list; ideation-strategist stress-tests the problem, generates and challenges concept options, scopes a v1. Output a sharpened concept for the system-analyst. Skip when scope is already defined tickets.

### Phase 0 — Spec Validation (sequential) · agent: product-spec-architect
Read all tickets in scope (via `<tracker>`). Verify acceptance criteria are complete, unambiguous, testable. Flag missing edge cases / API specs / vague stories. Write missing specs directly into tickets. Prevents Phase 2 reviewers from guessing intent.

### Phase 1 — Intake (sequential) · agents: orchestrator + cto-advisor
orchestrator maps tickets → files → layer (Work File Map), identifies cross-ticket dependencies, proposes the build split, flags file conflicts. cto-advisor validates architecture (no circular deps, correct layer boundaries, scalability, tech debt) and can veto/reshape. Propose Phase 2 review groupings and Phase 4 build splits. **Present to user for approval before proceeding.**

### Phase 1.5 — Design Gap Fill (conditional) · agent: design-agent
Only if tickets add NEW screens/views with no design. Create them in `<design>` using the existing design system. Skip if all already have designs.

### Phase 2 — Parallel Narrow Reviews · launch the relevant review agents in parallel, each with the ticket list and one lens:
1. code-maintainability-guardian — naming, structure, separation of concerns
2. performance-engineer — render/compute cost, lifecycle, data read costs, lazy vs eager init
3. product-designer — UI vs design spec, tokens, dark mode, spacing, states
4. api-architect — client↔backend contract, error codes, backward compatibility
5. ux-flow-architect — routes, auth guards, navigation, empty/loading/error states
6. test-architect — mockability, edge cases, verifiable acceptance criteria
7. motion-designer — animation/transition specs, reduced-motion
8. product-counsel — privacy/regulatory, platform/store guidelines, data leaving the device
9. brand-identity-architect — voice, palette, typography, tone across all states
10. platform-architect — packaging, permissions, signing, release config, no debug code in release
11. ai-engineer — retrieval/RAG quality, scoring, prompt grounding, fallback chain, token/latency budget, evals (only if there's an AI surface)
12. analytics-engineer — events/funnels defined, instrumentation specced per ticket, no PII in payloads
13. accessibility-specialist — contrast, target size, screen-reader labels, dynamic type, reduced-motion
14. security-engineer — threat model, secrets handling, input validation, rate limits, least-privilege access

Each reviewer returns findings tagged **blocker** or **suggestion**. Run only the lenses relevant to the sprint.

### Phase 3 — Review Integration (sequential) · agents: orchestrator + cto-advisor (tiebreaker)
Collect all review outputs, deduplicate. cto-advisor resolves conflicts (final). For each blocker, write the exact fix into the ticket. Motion specs → Phase 4.5 instructions. Legal blockers are hard gates. **Present consolidated review to user for approval.**

### Phase 4 — Parallel Build · split by layer with disjoint file ownership
- ui-builder — presentation / view layer
- logic-architect — state management + domain models
- api-architect — data layer / API client interfaces
- ai-engineer — AI/retrieval layer (ingestion, embeddings, vector store, retrieval + scoring, prompt assembly) — if applicable
- general-purpose (backend) — server functions, utilities, data rules

**Shared-file protocol:** one owner per shared file; others emit deferred edits, applied after all agents complete. Each build prompt MUST include assigned tickets + build instructions, current contents of every file to modify, the explicit create/modify list, and the explicit do-NOT-touch list.

### Phase 4.5 — Motion & Delight Polish · agent: motion-designer
Runs AFTER build (needs the real UI). Add micro-interactions and transitions per Phase 2 specs; respect reduce-motion. Return modified files for Phase 5.

### Phase 5 — Integration, Verification & Quality Gates (sequential)
**5.A static analysis:** apply deferred edits; `<lint>` = 0 errors / 0 warnings; `<build>` clean; fix cross-agent conflicts; platform-architect production-readiness audit; re-run clean.
**5.B test coverage (HARD GATE):** test-architect writes/verifies unit + integration + E2E regression tests via `<test>`; ≥80% lines / ≥70% branches on net-new code; every new public fn/endpoint has ≥1 test; run all suites to green. A checklist is NOT a substitute for real tests.
**5.C test-plan refresh (HARD GATE):** keep the manual test plan in sync — `docs/test-plan.md` + one `<docs>` page per journey + one `<diagram>` frame per journey. UPDATE existing in place; never duplicate. All committed in the same sprint.
**5.D quality gates (HARD):** run `/review` on the cumulative diff — fix blockers, ticket suggestions. security-engineer runs `/security-review` — HIGH & MEDIUM are hard gates (resolve or explicit user waiver before release).
**5.E ship:** `<version-bump>`; build-guard check (list ongoing builds, confirm before a new one); `<release-build>`; release to `<channel>`; post the release link + verification checklist + test plan + review summaries; update the changelog.
**5.F launch (if a store/listing applies) · agent: release-manager:** listing copy + keywords, asset/screenshot sets, live privacy + support URLs (coordinate with product-counsel), guideline pre-check, submit for review.

## Important rules
- NEVER skip Phase 0 or Phase 2 — they prevent ~80% of rework.
- ALWAYS get user approval after Phase 1 and Phase 3.
- Build agents must have DISJOINT file ownership.
- Motion polish runs AFTER build. CTO is the final tiebreaker. Legal blockers are hard gates.
- Run a build-guard check before any new release build.

## Full agent map (23 specialized + 1 general-purpose = 24)
user-researcher · ideation-strategist · system-analyst · product-spec-architect · orchestrator · cto-advisor · design-agent · code-maintainability-guardian · performance-engineer · product-designer · api-architect · ux-flow-architect · test-architect · motion-designer · product-counsel · brand-identity-architect · platform-architect · ai-engineer · analytics-engineer · accessibility-specialist · security-engineer · ui-builder · logic-architect · release-manager · general-purpose (backend).

## Install
Save as `.claude/commands/build-pipeline.md`; invoke with `/build-pipeline <PREFIX-101> through <PREFIX-110>` (or a milestone name / scope description).
