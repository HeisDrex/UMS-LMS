# UL-ADR-0013 — Frontend framework: Next.js, React, TypeScript and App Router

**Identifier:** UL-ADR-0013
**Status:** Accepted
**Approval status:** Direction approved by the Project Owner and indexed in the Decision Register ("Next.js, React, TypeScript, App Router, hybrid rendering"). Formally accepted by the Project Owner on 2026-11-30.
**Date:** Drafted 2026-11-30; revised 2026-11-30. Owner acceptance date: 2026-11-30.

## Scope
Covers the choice of web frontend framework, UI library, language and router for the UMS-LMS web application. It does not decide package manager, styling, component library, form/state libraries or test tooling (G0 record), API client conventions (UL-ADR-0014, UL-ADR-0029), authentication (UL-ADR-0015), hosting (UL-ADR-0031), PWA strategy, per-route rendering choices, or dependency versions.

## Context
- The platform serves multiple institutions with branded interfaces: a public institutional experience, which includes the applicant journey, and four authenticated workspaces (student, lecturer, institutional administrator and platform administrator), all sharing one design system and foundation (UI/UX Specification §2.1–2.3, §3.1; Implementation Plan §3.1).
- The applicant journey is a separate public experience, not an authenticated workspace.
- The initial mobile strategy is a responsive web application with PWA capability; native applications are deferred (PRD §9.5; UI/UX Specification §14).
- The team is two developers; the architecture must stay understandable and manageable (SAD §1.2).
- Frontend and backend share one language, TypeScript (SAD §2.2).
- The frontend is a presentation layer and is not authoritative for authorization or tenant isolation (SAD §3.2; Implementation Plan §4.1).
- Next.js, React and TypeScript were proposed in PRD §9.1, SAD §2.2 and SDP §3 subject to validation (SAD ADR-002, "Proposed"). The Project Owner has since approved the direction (Implementation Plan §4.1).

## Decision drivers
1. Distinct role-based workspaces on one shared foundation.
2. A public experience, including the applicant journey, separate from authenticated workspaces.
3. Responsive, accessible interface with a PWA path.
4. A single language across frontend and backend.
5. Maintainability by a small team.
6. Efficient initial page loads (UI/UX Specification §18).

## Alternatives considered
- **Separate frontend applications per portal:** not adopted. UI/UX Specification §2.1 states the portals share one design system and are not completely independent applications.
- **Client-only single-page application:** not selected. The register's "hybrid rendering" direction implies it. No formal comparison is recorded in the project documents.
- **Other frameworks or languages:** no comparison is recorded. SAD §2.2 requires choices to be reviewed against cost, operations and developer capability before production.
- **Next.js Pages Router:** not selected. The register specifies the App Router.

## Decision
1. The web frontend is implemented with Next.js using the App Router, React and TypeScript.
2. Rendering is hybrid: server and client rendering are used as appropriate per route, with client interactivity kept in appropriately scoped Client Components (G0 §4.3).
3. The public experience, including the applicant journey, and the four authenticated workspaces (student, lecturer, institutional administrator, platform administrator) are separate layout areas within one frontend application sharing one design-system foundation (Implementation Plan §4.1, §4.3; UI/UX Specification §2.1).
4. The frontend does not enforce authorization or tenant isolation. The backend owns them in later releases.
5. Specific framework versions are pinned at project initialization (G0 §4.2) and are not decided here.

## Consequences
- **Positive:** one language and one framework across the web experience, route-level separation of the public experience and the authenticated workspaces, and a consistent base for all of them.
- **Negative or risk:**
  - Deployment requirements depend on the rendering strategy selected for individual routes. Whether production hosting needs a server runtime for the frontend will be determined with UL-ADR-0031 and the deployment plan once route rendering is chosen.
  - Framework major versions change quickly and need planned maintenance checkpoints.
- **Neutral:** no PWA, API-client, styling or tooling decision is made here.

## Related
UL-ADR-0004, 0009, 0014, 0024, 0026, 0027, 0029. Sources: PRD §9.1, §9.5; SAD §2.2, §3.2, ADR-002; SDP §3; UI/UX Specification §2, §14, §17; Implementation Plan §3.1, §4; G0 record §4.2–4.3.
