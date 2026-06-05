# AI Agent Team — Reference

A Claude Code "software company in a folder." This folder contains 23 specialized subagents, the built-in `general-purpose` agent for backend work, and the `build-pipeline` slash command that orchestrates them (in two flavors: a generic template and a concrete mobile version). Every agent is named for its role, so the team is reusable across any project and stack.

## How to install
1. In your project (or `~` for user-scope), create the folders `.claude/agents/` and `.claude/commands/`.
2. Copy every file from `agent-team/agents/` into `.claude/agents/`.
3. Copy the command(s) from `agent-team/commands/` into `.claude/commands/` — `build-pipeline.md` (generic) and/or `build-pipeline-mobile.md` (Flutter/Firebase/iOS).
4. Restart Claude Code. Invoke an agent via the Task tool (`subagent_type="system-analyst"`), or run the pipeline with `/build-pipeline PROJ-101 through PROJ-110` (or `/build-pipeline-mobile`).

(They're stored here under `agents/` and `commands/` rather than `.claude/` because hidden config folders are protected in this workspace — the install step just moves them into place.)

## The team

### Discovery & strategy (before the build)
| Agent | Role |
|---|---|
| **user-researcher** | Synthesizes interviews/feedback into personas, JTBD, and a ranked problem list. Grounds the build in evidence. |
| **ideation-strategist** | Divergent ideation. Stress-tests the problem/audience, generates and challenges concept options, scopes a v1. Hands a sharpened concept to the system-analyst. |
| **system-analyst** | The key player. Translates PM + CTO input into epics and stories with explicit dependencies. Asks clarifying questions one at a time; won't write docs/tickets until it fully understands the build. |
| **product-spec-architect** | Phase 0 gatekeeper. Verifies every ticket's acceptance criteria are complete, unambiguous, and testable; writes missing specs into tickets. |
| **cto-advisor** | Strategic technical decisions + architecture validation. The final tiebreaker when reviewers disagree. |
| **orchestrator** | Decomposes a sprint into a ticket→file→layer map and proposes the disjoint build-agent split. |

### Design
| Agent | Role |
|---|---|
| **design-agent** | Fills design gaps — creates missing screens using the existing design system. Conditional (Phase 1.5). |
| **product-designer** | Reviews built UI against the design spec: token usage, dark mode, spacing, states. |
| **brand-identity-architect** | Guards voice, color palette, typography, and tone across every user-facing surface. |
| **motion-designer** | Specs motion/haptics in review; adds the polish after build, always respecting reduced-motion. |
| **accessibility-specialist** | WCAG/a11y: contrast, touch targets, screen-reader labels, dynamic type, focus order. |

### Engineering review
| Agent | Role |
|---|---|
| **code-maintainability-guardian** | The "spaghetti" guard. Zero tolerance for unclear naming, missing docs, oversized files/functions, high complexity. Returns an A–F score. |
| **performance-engineer** | Rebuild scope, dispose correctness, read costs, lazy vs eager init. |
| **api-architect** | Owns the client↔backend contract (review) and builds the data layer (build). |
| **ux-flow-architect** | Routes, auth guards, back behavior, empty/loading states; wires prototype flows. |
| **platform-architect** | Platform & release config: entitlements, manifests, signing, build config, secret handling. |
| **security-engineer** | Threat modeling + owns the `/security-review` hard gate. Distinct from platform-architect. |

### Build
| Agent | Role |
|---|---|
| **ui-builder** | Screens and widgets (`presentation/screens`, `presentation/widgets`). |
| **logic-architect** | State management and domain models (`presentation/providers`, `domain`). |
| **api-architect** | Data layer (`data`, `domain` interfaces). |
| **ai-engineer** | The AI feature: prompts, RAG/retrieval + scoring, embeddings, evals, token budget. Reviews and builds the inference/retrieval layer. |
| **general-purpose** (built-in) | Backend — Cloud Functions, utilities, Firestore rules. |

### Quality, legal & launch
| Agent | Role |
|---|---|
| **test-architect** | Testability review + the test-coverage and test-plan hard gates (writes real unit/integration/E2E tests). |
| **analytics-engineer** | Defines what to measure (events, funnels, activation, retention) and specs the instrumentation. |
| **product-counsel** | First-pass legal/compliance review (GDPR, CCPA, DMA, DSA, AI rules). Triage only — not a substitute for a lawyer. |
| **release-manager** | The last mile: store listing, ASO, screenshots, privacy/support URLs, guideline pre-check, submission. |

## The workflow at a glance
(research →) idea → spec (system-analyst) → design (style-guide brief → screens) → tickets (system-analyst) → `/build-pipeline` (validate → review → build → test/quality gates → ship → launch).

The core principle: **invest in the specification.** A good, well-decomposed spec is what prevents "spaghetti code" and produces a maintainable product. The coding is the short part once the backbone is right.
