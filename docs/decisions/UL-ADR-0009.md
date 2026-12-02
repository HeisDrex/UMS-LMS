# UL-ADR-0009 — Language and runtime: TypeScript and Node.js LTS

**Identifier:** UL-ADR-0009
**Status:** Accepted
**Approval status:** Direction approved by the Project Owner and indexed in the Decision Register ("TypeScript and Node.js LTS"). Node.js 24 LTS baseline approved in the G0 record (§3, §4.2; 2026-11-23); use of Node.js 24.15.0 for R1.1 Task 1 approved on 2026-11-30. Formally accepted by the Project Owner on 2026-12-02.
**Date:** Drafted 2026-12-02; revised 2026-12-02. Owner acceptance date: 2026-12-02.

## Scope
Covers the primary programming language and the runtime family for UMS-LMS application code, the R1 runtime baseline, and its maintenance checkpoint. It does not decide frameworks (UL-ADR-0013, UL-ADR-0012), package manager and workspace tooling (UL-ADR-0034), dependency and version-pinning policy (UL-ADR-0026), compiler or lint configuration, CI runtime images, or production hosting runtime.

## Context
- The PRD (§9.1), SAD (§2.2) and SDP (§3) propose TypeScript as the programming language, and the Development Handbook (§5.1) states that TypeScript is used for frontend and backend application code. These are proposals until formalized (Master Development Instructions v2.1 §2.1, §6).
- The web application (UL-ADR-0013) and the planned backend (UL-ADR-0012) are developed on Node.js. Node.js is the approved application development and runtime baseline; the eventual production hosting runtime remains undecided.
- G0 §3 adopts Node.js 24 LTS as the R1 runtime baseline. G0 §4.2 states that it is supported by current pnpm releases and by Playwright's documented Node.js lines, that it is kept as the initial baseline to minimize unnecessary environment changes, and that it is in the Maintenance LTS phase as of 2026-11-23.
- The Project Owner approved using the installed Node.js 24.15.0 for R1.1 Task 1 on 2026-11-30.

## Decision drivers
1. One language across applications, for a small team (SAD §1.2, §2.2).
2. A long-term-support runtime.
3. Minimal unnecessary environment change during R1 (G0 §4.2).
4. Compatibility with the selected framework and tooling (G0 §4.2).

## Alternatives considered
- **Other languages or runtimes:** no formal comparison is recorded in the project documents. SAD §2.2 requires technology choices to be reviewed against cost, operations and developer capability before production.
- **Non-LTS Node.js lines:** not selected. The register direction specifies LTS.
- **Moving to a newer LTS major now:** not adopted for R1. G0 §4.2 keeps Node.js 24 as the initial baseline and defers reassessment to a maintenance checkpoint.

## Decision
1. TypeScript is the primary language for UMS-LMS application code.
2. Node.js LTS is the approved runtime family for UMS-LMS application code within the development baseline. This decision does not select the production hosting runtime or deployment model.
3. The R1 baseline is Node.js 24 LTS. Node.js 24.15.0 is the release approved for R1.1 Task 1. That approval is specific to Task 1 and is not an irrevocable project-wide version. Exact version pins are held in repository manifests under UL-ADR-0026.
4. **Maintenance checkpoint:** the runtime is reassessed at a planned dependency-maintenance checkpoint. The major version is not switched mid-work-package without checking framework, test-runner and dependency compatibility (G0 §4.2). This record sets no date for the checkpoint and no automatic upgrade deadline. Any change of major version remains a decision for the Project Owner.
5. A runtime major-version change is a major upgrade requiring compatibility assessment and owner approval (v2.1 §6.1; UL-ADR-0026).

## Consequences
- **Positive:** one language and runtime family across applications, and a verified compatibility baseline for the R1 toolchain.
- **Negative or risk:** Node.js 24 is in Maintenance LTS, so its remaining support window is shorter than an Active LTS. The Project Owner decides when the checkpoint takes place. A later major change needs compatibility checks across framework, test runner and dependencies.
- **Neutral:** no framework, package-manager or hosting decision is made here.

## Related
UL-ADR-0012, 0013, 0024, 0026, 0034. Sources: PRD §9.1; SAD §1.2, §2.2; SDP §3; Development Handbook §5.1; G0 record §3, §4.2; Master Development Instructions v2.1 §2.1, §6, §6.1.
