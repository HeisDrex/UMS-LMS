# UL-ADR-0034 — R1 Frontend Implementation Tooling Baseline

**Identifier:** UL-ADR-0034
**Status:** Accepted
**Approval status:** Choices approved by the Project Owner in the G0 record (§2–§3; 2026-11-23) and by subsequent owner resolutions and the R1.1 Task 1 tooling approval (2026-11-30). The register has no prior entry for these choices. Formally accepted by the Project Owner on 2026-12-02.
**Date:** Drafted 2026-12-02; revised 2026-12-02. Owner acceptance date: 2026-12-02.

## Scope
Covers the frontend implementation tooling selected for the R1 interactive prototype in `apps/web`: package management, styling, UI-component approach, unit/component and end-to-end testing tools, and quality conventions. The runtime is in UL-ADR-0009 and dependency policy in UL-ADR-0026. It does not decide the framework (UL-ADR-0013), repository layout (UL-ADR-0024), the testing policy (UL-ADR-0027, owner-approved direction without a formal record), CI (UL-ADR-0028, likewise), frontend organization (UL-ADR-0029, likewise), or the Windows 11 development operating system, which G0 §2 records as an environment constraint.

## Context
- G0 §2 records pnpm, shadcn/ui, Vitest with React Testing Library and Playwright as owner-approved. G0 §3 records Tailwind CSS v4, ESLint and Prettier as supporting conventions, and the Implementation Plan (§4.2) lists them as the G0 tooling baseline.
- The Project Owner approved the Task 1 tooling decisions on 2026-11-30: pnpm 12.21.0 pinned in the project, Tailwind CSS v4, ESLint and Prettier, Lucide React deferred, no shadcn component in Task 1, and a dependency list for Task 1.
- Later owner resolutions: shared packages are deferred, shadcn/ui source stays inside `apps/web`, Playwright tests live in `apps/web/e2e`, React Hook Form and Zod are deferred to R1.2, and TanStack Query is not included in R1.
- Master Development Instructions v2.1 §6 and §10 require package-manager, library and test-tool choices to go through the Section 3 process.
- The register states that package manager, UI library and CSS approach are not selected by it.

## Decision drivers
1. One reproducible toolchain that works on the development machine (Windows 11) and, when it exists, in Linux CI.
2. A design system driven by the approved R1 tokens.
3. Narrow dependencies and no empty workspaces (G0 §5).
4. Appropriate test types at the right level (G0 §4.4).
5. Maintainability by a small team.

## Alternatives considered
- **shadcn/ui as a rigid pre-designed theme:** not adopted. G0 §4.3 treats it as owned, customizable source.
- **shadcn/ui source in a shared `packages/ui`:** permitted by G0 §4.3 if clean, but not adopted for R1. The owner kept it in `apps/web`.
- **Forcing asynchronous Server Component tests into Vitest:** not adopted (G0 §4.4).
- **Playwright on several browsers from the start:** not adopted. G0 §4.5 starts with Chromium.
- **WSL or another workaround for Playwright on Windows 11:** not needed (G0 §4.1).
- **Other package managers, styling approaches, UI libraries, test frameworks or linters:** no formal comparison is recorded in the project documents.

## Decision
1. **Package management:** pnpm with pnpm workspaces and one root lockfile. The package-manager version is pinned in the root `package.json` `packageManager` field, and dependencies sit at the narrowest workspace level (G0 §4.2, §5). The release approved for R1.1 Task 1 is pnpm 12.21.0, and pins are maintained under UL-ADR-0026.
2. **Styling:** Tailwind CSS v4. The approved R1 semantic design tokens remain the source of truth for colours, typography, spacing, borders and status states (G0 §4.3).
3. **UI components:** shadcn/ui as owned source code, reviewed and customized to the approved tokens, and not a fixed theme. Only components used by an approved R1 screen are installed (G0 §4.3). In R1 the source stays inside `apps/web`. Installation of actual shadcn components and creation of `components.json` are deferred until component adoption, and are not part of Task 1.
4. **Unit and component testing:** Vitest with React Testing Library. Test types are allocated between Vitest and Playwright as in G0 §4.4.
5. **End-to-end testing:** Playwright Test, Chromium first (G0 §4.5), with browser binaries kept out of source control. Tests live in `apps/web/e2e`. When CI is introduced, the same pinned Playwright version should be used locally and in CI (G0 §4.1). The CI platform and workflows are not approved or decided here.
6. **Quality conventions:** ESLint and Prettier as supporting developer-quality conventions. They are implementation-level tooling and are not architectural.

| Status | Tools |
|---|---|
| **Selected** | pnpm (workspaces, one lockfile); Tailwind CSS v4; shadcn/ui (owned source, inside `apps/web`); Vitest; React Testing Library; Playwright Test; ESLint; Prettier |
| **Deferred** (approved direction; recorded when adopted) | Lucide React, until needed (G0 §3); React Hook Form and Zod, to R1.2 (G0 §3); actual shadcn component installation and `components.json`, until component adoption, together with the dependencies those components bring (for example, the Button source imports `class-variance-authority` and `radix-ui`); shared workspace packages, until an immediate purpose exists |
| **Excluded from R1** | TanStack Query (owner resolution); global state-management and animation libraries unless a concrete need is demonstrated (G0 §3) |
| **Not included in the initial Task 1 dependency set** (not a project-wide exclusion; any later inclusion remains subject to the dependency review and approval requirements of UL-ADR-0026). | `eslint-config-prettier`, `prettier-plugin-tailwindcss`, `vite-tsconfig-paths`, `@testing-library/user-event`, `tw-animate-css`, and any other supporting package not on the approved Task 1 dependency list |

## Consequences
- **Positive:** a consistent, documented toolchain; components customized to the design system; minimal initial dependencies.
- **Negative or risk:**
  - Owned shadcn/ui source must be maintained by the team.
  - Each shadcn component brings its own dependencies, to be reviewed and approved when first adopted.
  - Tailwind v4, shadcn/ui and Next.js must stay mutually compatible across upgrades.
  - Packages outside the Task 1 dependency set may prove useful later and would then need owner approval.
- **Neutral:** the runtime, dependency policy, repository layout and testing policy are decided in their own records.

## Related
UL-ADR-0009, 0013, 0024, 0026; UL-ADR-0027, 0028 and 0029 (owner-approved directions without formal records). Sources: G0 record §2, §3, §4.1–§4.5, §5, §6; Implementation Plan §4.2; R1 Visual Direction and Design System; Master Development Instructions v2.1 §3.2, §6, §10; owner resolutions recorded in the R1.1 readiness review.
