# TPM Agent Team

**A software company in a folder for Claude Code.** 23 specialized subagents plus a multi-phase `build-pipeline` command that orchestrates them — a system analyst, a CTO advisor, designers, builders, reviewers, test/security/legal, and a release manager. Every agent is named for its role, so the team is reusable across any project and stack.

The idea: don't give one agent the whole job. Replicate a real engineering org where each role holds a distinct perspective (maintainability, performance, privacy, brand, accessibility), and let the **specification** — not the coding — be where you invest. A well-decomposed spec is what prevents "spaghetti code" and produces a maintainable product. The coding is the short part once the backbone is right.

## Install

1. In your project (or `~` for user-scope), create `.claude/agents/` and `.claude/commands/`.
2. Copy everything from [`agents/`](./agents) into `.claude/agents/`.
3. Copy the command(s) from [`commands/`](./commands) into `.claude/commands/` — `build-pipeline.md` (generic) and/or `build-pipeline-mobile.md` (Flutter/Firebase/iOS).
4. Restart Claude Code. Invoke an agent via the Task tool (`subagent_type="system-analyst"`), or run the pipeline: `/build-pipeline PROJ-101 through PROJ-110`.

> They live under `agents/` and `commands/` here rather than `.claude/` because hidden config folders are protected in some workspaces — the install step just moves them into place.

## The team at a glance

- **Discovery & strategy** — user-researcher, ideation-strategist, system-analyst, product-spec-architect, cto-advisor, orchestrator.
- **Design** — design-agent, product-designer, brand-identity-architect, motion-designer, accessibility-specialist.
- **Engineering review** — code-maintainability-guardian, performance-engineer, api-architect, ux-flow-architect, platform-architect, security-engineer.
- **Build** — ui-builder, logic-architect, api-architect, ai-engineer, plus the built-in general-purpose agent for backend.
- **Quality, legal & launch** — test-architect, analytics-engineer, product-counsel, release-manager.

A mobile-flavored set (Flutter/Firebase/iOS) ships alongside the generic agents for the same roles.

Full role-by-role breakdown: **[AGENT-TEAM-REFERENCE.md](./AGENT-TEAM-REFERENCE.md)**.

## The workflow

```
(research →) idea → spec (system-analyst) → design (style-guide brief → screens)
   → tickets (system-analyst) → /build-pipeline (validate → review → build → test/quality gates → ship → launch)
```

The system-analyst asks clarifying questions one at a time and won't write docs or tickets until it fully understands the build. The pipeline runs review → build → hard quality gates (maintainability score, test coverage, security review) before anything ships.

## Built with

This team was used to ship real apps — an AI-driven mobile app to TestFlight, and the [World Cup 2026 fan app](https://github.com/gayatriswaminathan). The director's-chair model: a human PM directs; the agents build.

## License

CC BY-NC 4.0.
