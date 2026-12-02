# UL-ADR-0026 — Dependencies: reproducible, controlled dependencies and tooling

**Identifier:** UL-ADR-0026
**Status:** Accepted
**Approval status:** Direction approved by the Project Owner and indexed in the Decision Register ("Reproducible, controlled dependencies and tooling"). Supporting rules approved in the G0 record (§4.2, §5; 2026-11-23). A release-age preference approved for R1.1 Task 1 only (2026-11-30). Formally accepted by the Project Owner on 2026-12-02.
**Date:** Drafted 2026-12-02; revised 2026-12-02. Owner acceptance date: 2026-12-02.

## Scope
Covers how dependencies and tooling are selected, versioned and kept reproducible. It is independent of any package manager. The choice of pnpm, workspace layout and lockfile format is in UL-ADR-0034. It does not select any individual dependency, and it does not decide vulnerability-scanning tooling. It does not approve, introduce or implement CI.

## Context
- Every technology and dependency choice goes through the Section 3 process and requires owner approval (v2.1 §6).
- Dependency versions must never be invented. Runtime, package-manager, framework, build and testing versions must be kept consistent, and major upgrades need compatibility assessment and approval (v2.1 §6.1).
- G0 §4.2 specifies that, when CI is in use, dependencies must be installed using the committed lockfile rather than resolving unpinned ranges. CI has not been approved or implemented, and this record does not introduce it. G0 §5 requires dependencies at the narrowest workspace level, no avoidable duplicate versions of shared framework or testing dependencies, and review of purpose, maintenance status and licensing before adding material new packages.
- v2.1 §17 rule 12 prohibits unnecessary dependencies.
- For R1.1 Task 1 only, the Project Owner approved a preference for releases at least 14 days old, with necessary exceptions documented (2026-11-30).

## Decision drivers
1. Reproducible installs across machines and, when it exists, CI.
2. Controlled supply of third-party code.
3. Consistent runtime, tooling and framework versions.
4. A small team's ability to maintain what it adopts.

## Alternatives considered
- **Unpinned or range-resolved installs:** not adopted. G0 §4.2 requires installs from the committed lockfile.
- **Ad hoc dependency additions:** not adopted. v2.1 §6 and G0 §5 require purpose, alternatives, compatibility, maintenance and licensing review, and approval.
- **Other approaches:** no further comparison is recorded in the project documents.

## Decision
1. Dependencies are reproducible. Tool versions are pinned in the repository and a lockfile is committed. When CI is introduced (under its own decision, UL-ADR-0028, which is not formalized here), CI installs from the committed lockfile and does not resolve unpinned ranges (G0 §4.2).
2. Versions are taken from authoritative sources, such as the package registry or approved specifications. They are never invented.
3. Before a dependency is adopted, its purpose, the reason alternatives (including existing dependencies) are insufficient, compatibility, maintenance, security, licensing and effect on complexity are assessed, and owner approval is obtained. Unnecessary dependencies are not added.
4. Dependencies live at the narrowest workspace level that needs them, and duplicate versions of shared framework and testing dependencies are avoided where possible.
5. Runtime, package-manager, framework, build and testing versions are kept consistent. Major upgrades need compatibility assessment and owner approval.
6. **R1.1 Task 1 only:** a preference for releases at least 14 days old applies, and any exception is documented. This is not a project-wide policy. It does not apply beyond R1.1 Task 1 unless the Project Owner separately approves extending it.

## Consequences
- **Positive:** repeatable builds and an auditable record of why each dependency exists.
- **Negative or risk:** effort to assess each addition and to maintain the pins. During Task 1, the release-age preference may mean choosing a slightly older release.
- **Neutral:** no specific package manager, dependency or CI arrangement is chosen here.

## Related
UL-ADR-0009, 0013, 0024, 0034. UL-ADR-0028 (owner-approved direction without a formal record). Sources: Master Development Instructions v2.1 §6, §6.1, §17; G0 record §4.2, §5; Security & Data Protection Plan §8.6 (dependency security; adoption not decided here).
