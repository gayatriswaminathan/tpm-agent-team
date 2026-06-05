# Build Pipeline — Mobile (Flutter + Firebase)

A concrete, copy-paste version of the build pipeline tuned for a Flutter + Firebase Cloud Functions stack, Jira for tickets, Confluence + FigJam for test plans, and TestFlight for iOS. For the stack-agnostic template, see `build-pipeline.md`.

> **Placeholders:** `PROJ-XXX` = your Jira ticket prefix · `<PROJECT>` = your product · `<core flow>` = a key user journey.

## Input
One of: a list of Jira ticket IDs, a sprint name, or a feature-scope description.

## Pipeline — follow the sequence; do not skip phases.

### Phase -1 — Discovery & Ideation (sequential, optional) · agents: user-researcher + ideation-strategist
Only when starting from a raw idea or a pile of feedback rather than defined tickets. user-researcher synthesizes evidence into personas/JTBD and a ranked problem list; ideation-strategist stress-tests the problem, generates and challenges concept options, scopes a v1. Output a sharpened concept for the system-analyst. Skip when scope is already defined tickets.

### Phase 0 — Spec Validation (sequential) · agent: product-spec-architect
Read all Jira tickets in scope. Verify acceptance criteria are complete, unambiguous, testable. Flag missing edge cases / API specs / vague stories. Write missing specs directly into tickets.

### Phase 1 — Sprint Intake (sequential) · agents: orchestrator + cto-advisor
orchestrator maps tickets → files → layer (Sprint File Map), identifies cross-ticket dependencies, proposes the build split, flags file conflicts. cto-advisor validates architecture and can veto/reshape. Propose Phase 2 review groupings and Phase 4 build splits. **Present to user for approval before proceeding.**

### Phase 1.5 — Design Gap Fill (conditional) · agent: design-agent
Only if tickets add NEW screens with no Figma design. Create them with the existing design system. Skip if all screens already have designs.

### Phase 2 — Parallel Narrow Reviews · launch the relevant agents in parallel, each with the ticket list and one lens:
1. code-maintainability-guardian — naming, structure, interface-first, sealed classes, no concrete deps
2. performance-engineer — provider rebuild scope, autoDispose correctness, Firestore read costs, lazy vs eager init
3. product-designer — UI vs Figma spec, design-token usage, dark mode, spacing
4. api-architect — request/response contract match between client and Cloud Functions, error codes, backward compatibility
5. ux-flow-architect — router paths, auth guards, back-button behavior, empty/loading states
6. test-architect — interfaces mockable, edge cases, acceptance criteria verifiable
7. motion-designer — animation opportunities, haptics, transitions, RepaintBoundary placement, reduced-motion
8. product-counsel — GDPR/COPPA, App Store Review Guidelines, data leaving device, privacy alignment
9. brand-identity-architect — voice, palette, typography, tone across error/empty/onboarding states
10. platform-architect — iOS entitlements & Info.plist, Android manifest & ProGuard, signing, release config (obfuscation, tree shaking), keychain/keystore, no debug code in release
11. ai-engineer — retrieval/RAG quality, scoring, prompt grounding, fallback chain (rule book → situation book → web), token/latency budget, evals
12. analytics-engineer — events/funnels defined, instrumentation specced per ticket, no PII in payloads
13. accessibility-specialist — contrast, 44pt touch targets, VoiceOver labels, Dynamic Type, reduced-motion
14. security-engineer — threat model, secrets in Firebase Secret Manager only, input validation, rate limits/quota on AI calls, least-privilege Firestore rules

Each reviewer returns findings tagged **blocker** or **suggestion**. (Skip ai-engineer on a sprint with no AI surface.)

### Phase 3 — Review Integration (sequential) · agents: orchestrator + cto-advisor (tiebreaker)
Collect all outputs, deduplicate. cto-advisor resolves conflicts (final). For each blocker, write the exact fix into the ticket. Motion specs → Phase 4.5. Legal blockers are hard gates. **Present consolidated review to user for approval.**

### Phase 4 — Parallel Build · split by layer with disjoint file ownership
- ui-builder — `presentation/screens/`, `presentation/widgets/`
- logic-architect — `presentation/providers/`, `domain/`
- api-architect — `data/`, `domain/` interfaces
- ai-engineer — AI/retrieval layer: ingestion + embeddings, vector store, retrieval + scoring, prompt assembly, response post-processing
- general-purpose (backend) — Cloud Functions, utilities, constants, Firestore rules

**Shared-file protocol:** one owner per shared file (e.g. `app_router.dart`, backend `index.ts`); others emit deferred edits, applied after all agents complete. Each build prompt MUST include assigned tickets + build instructions, current contents of every file to modify, the explicit create/modify list, and the explicit do-NOT-touch list.

### Phase 4.5 — Motion & Delight Polish · agent: motion-designer
Runs AFTER Phase 4 build (needs the real widget tree). Add micro-interactions, transitions, haptics per Phase 2 specs; respect `MediaQuery.disableAnimations`/`reduceMotion`; wrap animated subtrees in `RepaintBoundary`. Return modified files for Phase 5.

### Phase 5 — Integration, Verification & Quality Gates (sequential)
**5.A static analysis:** apply deferred edits; `flutter analyze lib/` = 0/0; `npm run build` in `functions/` clean (tsc); fix cross-agent conflicts; platform-architect production-readiness audit; re-run clean.
**5.B test coverage (HARD GATE):** test-architect writes/verifies unit + integration + E2E regression tests; ≥80% lines / ≥70% branches on net-new code; every new public fn/endpoint has ≥1 test. Run `cd functions && npm test`, `flutter test --coverage`, `flutter test integration_test` — all exit 0. A checklist is NOT a substitute for real tests.
**5.C test-plan refresh (HARD GATE):** keep three surfaces in sync — `docs/test-plan.md` + one Confluence page per journey (`Manual Test — <Journey>`) + one FigJam frame per journey (`Test Flow — <Journey>`). Find existing pages/frames first and UPDATE in place; never duplicate. All committed in the same sprint.
**5.D quality gates (HARD):** run `/review` on the cumulative diff (`origin/main..HEAD`) — fix blockers, ticket suggestions. security-engineer runs `/security-review` — HIGH & MEDIUM are hard gates (resolve or explicit user waiver before upload).
**5.E ship:** bump build number in `pubspec.yaml`; build-guard check (list ongoing builds, confirm before a new one); `flutter build ipa --dart-define=FLAVOR=production`; upload to TestFlight via `xcrun iTMSTransporter`; post TestFlight link + verification checklist + test plan + review summaries; update the build changelog.
**5.F launch (App Store) · agent: release-manager:** listing + ASO/keywords, screenshot sets per device size, live privacy + support URLs (coordinate copy with product-counsel; can be hosted on Firebase), App Store Review Guideline pre-check, then submit. Expect a first review to take several days.

## Important rules
- NEVER skip Phase 0 or Phase 2 — they prevent ~80% of rework.
- ALWAYS get user approval after Phase 1 and Phase 3.
- Build agents must have DISJOINT file ownership.
- Motion polish runs AFTER build. CTO is the final tiebreaker. Legal blockers are hard gates.
- Run a build-guard check before any new release build.

## Full agent map (23 specialized + 1 general-purpose = 24)
user-researcher · ideation-strategist · system-analyst · product-spec-architect · orchestrator · cto-advisor · design-agent · code-maintainability-guardian · performance-engineer · product-designer · api-architect · ux-flow-architect · test-architect · motion-designer · product-counsel · brand-identity-architect · platform-architect · ai-engineer · analytics-engineer · accessibility-specialist · security-engineer · ui-builder · logic-architect · release-manager · general-purpose (backend).

## Install
Save as `.claude/commands/build-pipeline-mobile.md`; invoke with `/build-pipeline-mobile PROJ-101 through PROJ-110`.
