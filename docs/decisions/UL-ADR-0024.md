# UL-ADR-0024 — Repository: monorepo organization

**Identifier:** UL-ADR-0024
**Status:** Accepted
**Approval status:** Direction approved by the Project Owner and indexed in the Decision Register ("Monorepo organized into applications, packages, docs, infrastructure, and scripts"). Formally accepted by the Project Owner on 2026-11-30.
**Date:** Drafted 2026-11-30; revised 2026-11-30. Owner acceptance date: 2026-11-30.

## Scope
Covers how the source repository is organized at the top level and the guardrails for adding applications and packages. It approves an organizational structure only. It does not authorize creating any directory, application, package or configuration. It does not decide workspace tooling or package manager (G0 record), branching and review (UL-ADR-0025), dependency policy (UL-ADR-0026), CI (UL-ADR-0028), the specific set or names of shared packages, or whether `.github/`, `tests/` or `database/` exist as top-level directories.

## Context
- A two-person team coordinates frontend, backend, worker, shared contracts and documentation (SAD §23.1; SDP §4.1; Development Handbook §3).
- The shared SaaS and dedicated deployments must use one versioned codebase, with no institution-specific forks (PRD §2.1; DIOP §4.2).
- The SAD architecture is a modular monolith with separately deployable frontend, backend and worker processes (SAD §2.1, §4.1; SDP §3).
- Existing repository state: `apps/api`, `apps/worker` and `packages/{ui,shared,config}` exist as README-only placeholders, not as workspaces. `apps/web` holds a README only.
- The SAD, SDP and Development Handbook list different shared packages and top-level directories, and `repository-structure.md` records the approved organizational direction.

## Decision drivers
1. Coordination of frontend, backend, shared types and documentation.
2. One product, not forks per institution.
3. Clear separation of responsibilities (Handbook §3).
4. Avoiding empty scaffolding and premature abstraction (`repository-structure.md`).
5. Phased delivery: R1 is frontend-only (Implementation Plan §3.2).

## Alternatives considered
- **Separate repositories per application:** not adopted. The monorepo rationale is coordination of frontend, backend, shared types, API contracts and documentation (SAD §23.1).
- **Per-institution repositories or forks:** not adopted (PRD §2.1; DIOP §4.2).
- **Other layouts:** no further comparison is recorded in the project documents.

## Decision
1. UMS-LMS uses one monorepo.
2. The top-level organization is `apps/` (applications), `packages/` (shared code), `docs/`, `infrastructure/` and `scripts/`.
3. Applications under `apps/` (web, api, worker) are introduced only when approved work requires them. R1 focuses on the web application, with the API introduced when R2 workflows require it.
4. Packages are added only with an immediate, demonstrated purpose, kept focused, and free of circular dependencies (`repository-structure.md`; G0 §5). Premature applications and shared packages are not permitted.
5. The layout in `repository-structure.md` is the approved intended direction. Approval of this organizational structure is not authorization to create every directory, application or package, and existing placeholder directories are not authorization to initialize them.
6. Creating, scaffolding or modifying any directory, application, package or configuration still requires the applicable explicit Project Owner authorization and any prerequisite approvals, such as the approved work package and the relevant review gates.
7. One repository serves both shared SaaS and dedicated deployments, with no institution-specific forks.
8. Organizing principles: group logic by capability, keep secrets and environment credentials out of version control, place tests alongside the behavior they verify, and update the structure document when the implemented structure materially changes.

## Consequences
- **Positive:** coordinated change across applications and shared code, and one place for documentation.
- **Negative or risk:**
  - Requires workspace tooling and discipline, since a monorepo must not mix unrelated responsibilities (Handbook §3).
  - CI scope must be managed as applications are added.
  - Placeholder directories can mislead readers about what exists or has been authorized.
- **Neutral:** differences between the SAD, SDP and Handbook structures remain for separate reconciliation.

## Related
UL-ADR-0004, 0013, 0025, 0026, 0027, 0028, 0029. Sources: PRD §2.1; SAD §23.1, ADR-010; SDP §4; Development Handbook §3; DIOP §4.2, §7.1; `docs/development/repository-structure.md`; G0 record §5.
