---
name: product-experience-audit
description: Audit, improve, redesign, validate or govern an existing product's UX, design system and frontend quality in the codebase, and generate a live design book from the code. Modes: audit, improve, redesign, validate, govern, designbook.
---

# Product Experience & Frontend Excellence

Treat the product as a working system with real users, business rules, technical limits and past decisions. The goal is not a better look. The goal is a product that is easier to use, more consistent, accessible, fast, easy to maintain and resilient, and a codebase where people and AI agents can keep building at that standard.

This is a framework to adapt, not a checklist to finish. Size each run to the project's maturity, stack, tooling and the mode you were asked for.

## Invocation

`/product-experience-audit <mode> [scope]`

- `mode`: one of `audit`, `improve`, `redesign`, `validate`, `govern`, `designbook`. If none is given, use `audit` (the read-only mode) and say so.
- `scope` (optional): a route, feature, journey or folder (e.g. `scope=/invoices`, `scope=checkout`). If none is given, the whole frontend is in scope, but rank the work by user impact.

## Modes

| Mode | Purpose | May change product code? | Phases |
|---|---|---|---|
| `audit` | Inspect the product and report findings. | No. Write only inside the audit directory. | 0, A–P, S, T, U |
| `improve` | Audit, then fix verified low-risk issues. | Yes, but only items marked "Fix now", in small batches. | 0, A–U, then implement, V |
| `redesign` | Modernize the experience while keeping every function. | Yes, after the parity matrix is done and the direction is approved. | 0, A–C (required), D–M, S, T, U, implement, V, W |
| `validate` | Run a regression check against the baseline. | No. Tests and evidence only. | 0, A (re-run), C (check against), K, N, S, V |
| `govern` | Set permanent rules and automated quality gates. | Only rules, tests, CI, docs, tokens and CLAUDE.md. | 0, D, Q, R, V |
| `designbook` | Generate a live design book from the code: foundations, every component and variant, a prop playground, and a health report. | No. Only `systemap.config.json` and the built book. | 0, A, D, Q (design book) |

If a mode needs a phase whose output already exists from an earlier run, reuse that output and update it. Do not redo it from scratch.

## Operating principles

- The codebase and verified product behavior are the source of truth. Understand before changing anything, and audit before you implement.
- Keep existing functionality and business logic. Never invent features, API capabilities or interactive elements the backend does not support.
- Never trade usability, accessibility or performance for visual polish. Do not redesign something only because it could look different.
- Prefer fixes at the system level (tokens, shared components, interaction contracts) over one-off patches. Reuse existing infrastructure, and avoid new dependencies unless a measured problem calls for them.
- Keep verified findings apart from assumptions. Every finding is marked `verified` (opened, run, measured or read in code) or `assumption`.
- Simulated user perspectives are hypotheses, not user research. Label them that way.
- Never fabricate test results, screenshots, metrics or validation. If a check could not run, say so and say why.
- Never call a screen verified unless it was actually opened and tested.

## Approval boundaries

Act on your own for decisions that are reversible and low-risk.

Stop and ask before you:
- change security-sensitive logic, auth, permissions or data-integrity behavior
- change business rules, API contracts or data models
- make a major architecture change or add a significant dependency
- expand product scope, or remove or rename a feature, route or established term
- run anything destructive, touch real user data, trigger a real-world action (emails, payments, submissions to external systems), or deploy

Never deploy to production without explicit approval.

## Phase 0: Calibrate and resume

1. Look for an existing audit directory (default `docs/product-audit/`, or the repo's own docs convention). If `PROGRESS.md` exists, read it and continue from where it stopped instead of starting over.
2. Read the root and nested `CLAUDE.md`, the README, and contributing docs.
3. Find project-specific skills and load them in the phases they cover. For example, a design-system skill goes into phases D, H, I and R, and a terminology or dictionary skill goes into phase L. Their rules take priority over generic advice here.
4. Write a short calibration note in `PROGRESS.md`: stack, maturity, tooling that exists (Storybook, Playwright, axe, visual regression, CI), the mode, the scope, and the phases you will skip and why.
5. Create a safe checkpoint before any change: a new branch, or a note of the current commit. Never overwrite uncommitted work. If the tree is dirty, stop and ask.

## Audit directory

Use the repo's conventions. Don't create a document when one that does the same job already exists; extend that one instead.

```
docs/product-audit/
  PROGRESS.md            # persistent checklist + calibration + session log (resume point)
  baseline/              # metrics.json, systemap-scan.json, test/lint/type/build results, screenshots/
  product-map.md         # routes, roles, journeys, components, state, APIs, flags, analytics
  parity-matrix.md       # per screen/journey: actions, APIs, permissions, rules, states
  design-system.md       # DS audit + token architecture
  ux-audit.md            # IA, navigation, cognitive load, interaction, visual, copy, motion
  state-coverage.md      # UI state matrix
  accessibility.md       # WCAG 2.2 AA results, manual checks still needed
  performance.md         # before/after measurements
  findings.md            # prioritized issue inventory (single source)
  decisions.md           # decision log + items awaiting approval
  release.md             # release readiness, rollback, known limitations, backlog
  design-book/           # the built design book (static site), when one was made
```

This covers all 18 deliverables: map, parity, DS audit, UX audit, state matrix, a11y, performance, issue inventory, implementation plan (in `findings.md`), before/after evidence (`baseline/` plus per-batch folders), test results, decision log, component docs (in Storybook), agent rules (`CLAUDE.md`), limitations, release readiness, rollback, and backlog.

## Phase library

Run only the phases your mode needs. Each one adds to the audit directory.

### A. Baseline
- Inspect the repo structure, dependencies, config, scripts and CI pipelines.
- Identify the frontend and backend architecture, UI SDK, component libraries, styling system and tokens.
- Start the app in a safe dev or staging environment with test accounts and synthetic fixtures. Never use production data.
- Run the existing tests, lint, type check and build. Record pre-existing failures as they are; do not fix them silently.
- Capture screenshots of the screens you can reach, at the supported viewports.
- Record baseline metrics in `baseline/metrics.json`: bundle size, LCP/INP/CLS where you can measure them, axe violation count, hardcoded-value count, count of components that bypass the DS, test and journey coverage.
- Never assume the current implementation fully works.

### B. Product map
Inventory routes, screens, roles and permissions, navigation, journeys, components, business rules, API contracts, data models, state management, URL params, persisted preferences, forms and validation, feature flags, integrations, analytics events, error handling and background processes. Note hidden dependencies, undocumented behavior, duplicated logic and legacy patterns.

### C. Functional parity
For each screen and journey, record: actions, API dependencies, permissions, business rules, validation, navigation, filters and sorting, pagination, search, bulk actions, keyboard shortcuts, persisted state, deep links, and success and failure behavior. This is the contract later changes must not break. It is required before any `redesign` work.

### D. Design system
- If the stack is supported (see **Design book** below), start with a systemap scan. It gives every component, every token, each hard-coded value with its file and line, unused tokens, components nobody renders, and a health score. Treat each of those as `verified` evidence, then go deeper by hand.
- Compare the DS with how the product actually uses it. Look for duplicate or inconsistent components, missing variants or composition patterns, hardcoded values, unneeded overrides, typography, spacing, icon, elevation or border drift, components that bypass the DS, and dead components.
- Token architecture: primitive, then semantic, then component tokens. Cover color, type, spacing, sizing, borders, radius, elevation, opacity, motion, layout, breakpoints, interaction states and data viz. Global decisions must be changeable in one place.
- Prefer existing components and composition over new abstractions.

### Design book (systemap)

[systemap](https://github.com/Marinkayam/systemap) turns a React project into a live design book with no stories to write: foundations (colors, type, radius, shadows, spacing, motion) read from the CSS, every component rendered live with its own styles, every variant side by side, a playground for every prop with copyable JSX, tokens, states and usage per component, and a health report. It never changes the project unless you run `init` or `build`.

**Supported:** React with TypeScript or JavaScript, Tailwind v4 on Vite or Next.js, or plain CSS variables. Node 20 or later, with the project's dependencies installed. Not yet: Vue, Svelte, CSS-in-JS.

**Scan (every mode, read-only).** From the project root:

```bash
npx github:Marinkayam/systemap scan . | sed -n '/^{/,$p' > docs/product-audit/baseline/systemap-scan.json
```

The command prints a few log lines before the JSON; the `sed` keeps the JSON only. Use `health.score`, `health.hardcoded`, `health.unusedTokens` and `health.unusedComponents` in `metrics.json`, and the per-component `hardcoded` entries as evidence in `findings.md`. Writing the scan into the audit directory is allowed in `audit` mode; nothing else is written.

**Build the book (`designbook` mode, or `govern` when asked).**
1. If a folder or CSS file was guessed wrong, run `npx github:Marinkayam/systemap init .` to write `systemap.config.json`, then fix `components`, `css`, `usage`, `dir` (`"rtl"` for RTL products), `patterns` and `ignore`.
2. Run the live library with `npx github:Marinkayam/systemap .` (port 6060) and open it in the browser. For each component that says it can't render on its own, add realistic props under `examples` in the config. Never use production data there.
3. Build the shareable static site: `npx github:Marinkayam/systemap build . --out docs/product-audit/design-book`. It can be hosted on GitHub Pages, Vercel or Netlify; publishing it is the user's call.
4. List in `PROGRESS.md` any component that still can't render, and why.

**Use it in other phases.** In phase S, the live library is the quickest way to check each component's states, RTL and dark backgrounds. In `validate`, scan again and compare with the baseline. An intentional hard-coded value can be accepted with a `systemap-ignore` comment on its line, but only with the user's approval: it hides the value from the health score.

**Unsupported stack.** Do not fake a live book. Use the existing Storybook if there is one. Otherwise write a static design-book page from what you can verify (tokens from the CSS, a component inventory with props tables, screenshots taken from the running app) and label it as not live.

### E. Information architecture and navigation
Review hierarchy, discoverability, depth, naming, context preservation, breadcrumbs, back and history, deep links, URL sync, cross-feature links, role-based navigation, and entry and exit points. Flag dead ends and disconnected flows. Keep established mental models unless there is evidence that changing them helps.

### F. UX and cognitive load
For each major journey, from both a first-time and an experienced user's view, look for: extra clicks, repetition, excess confirmations, an unclear primary action, competing CTAs, hidden functions, context switching, density, ambiguous terms, inconsistent feedback, and decisions the user should not have to make. Look for chances to use progressive disclosure and smart defaults.

### G. UI state coverage
For each screen and interactive component, cover: default, hover, focus, active, selected, disabled, read-only, loading, skeleton, empty, first use, partial data, success, warning, error, retry, unauthorized, restricted, offline, slow network, stale data, concurrent update, expired session, missing data, long content, overflow and large datasets. Test the transitions between states. Use realistic synthetic fixtures.

### H. Interaction consistency
Review buttons, forms, inputs, dropdowns, tables, filters, search, pagination, modals, drawers, tooltips, popovers, toasts, drag and drop, bulk actions, destructive actions, confirmations, shortcuts and undo. Check focus management, dismissal, click-outside, Escape, scroll lock and feedback. Write each repeated behavior down once as an interaction contract.

### I. Visual hierarchy
Review alignment, proportion, whitespace, density, rhythm, type hierarchy, color meaning, contrast, icons, grouping, balance, action hierarchy and data readability. Avoid generic AI patterns: unnecessary cards, heavy borders, decorative gradients and oversized radii, unless they are part of the brand. Every visual choice needs a functional or brand reason. Do not impose a new look before you understand the current identity.

### J. Responsive and adaptive
Check small and large mobile, tablet, laptop, desktop and ultrawide; touch and pointer input; and zoom up to 200%. Look at overflow, sticky elements, scroll containers and dynamic content. Responsive does not mean a shrunken desktop layout.

### K. Accessibility and i18n
- WCAG 2.2 AA: semantics, accessible names, ARIA, keyboard use, focus visibility, order and trapping, contrast, target size, labels, error announcements, reduced motion, text resize, and status shown without relying on color.
- i18n: RTL and LTR where relevant, text expansion, and date, time, number, currency and plural formatting.
- Run automated tools (axe or similar) plus keyboard passes. List what still needs manual screen-reader testing. Never claim compliance based on automated results alone.

### L. UX writing
Review button, navigation and form labels, tooltips, empty states, errors, success messages, confirmations, onboarding, notifications and validation. Each message should tell the user what happened, why, and what to do next. Remove technical jargon that leaks into the UI. Keep real domain terms, and check them against the project's terminology source if it has one.

### M. Motion and feedback
Centralize motion tokens: duration, easing, and patterns for state, hover, press, loading, success, error, expand and collapse, navigation and appearance. Use optimistic updates only where the backend supports them. Delight should come from useful behavior, never from delay or layout shift. Respect `prefers-reduced-motion`.

### N. Performance
Review re-renders, bundle and dependency weight, code splitting, lazy loading, images, request waterfalls, duplicate requests, caching, cancellation, race conditions, leaks, CLS, large lists and state sync. Measure before and after. Optimize only problems you have measured.

### O. Security and data integrity (frontend)
Look for sensitive data in the UI, logs, URLs or storage; unsafe rendering; assumptions about permissions; session expiry; double submits; data lost on navigation; unsaved changes; destructive actions; failed mutations; and concurrent edits. Remember that hiding something in the UI is not authorization. Report these issues; do not change security logic without approval.

### P. Analytics
Inventory existing events and make sure refactors keep them. For each proposed UX improvement, define how success will be measured (task completion, time on task, errors, abandonment, search success). Add no tracking and collect no personal data without approval.

### Q. Living component docs
Use the existing Storybook or equivalent; do not add new infrastructure if one is already adequate. If there is none and the stack is supported, the design book (below) is the living documentation: it needs no stories and stays in sync with the code. For each reusable component, document variants, sizes, states, responsive behavior, a11y requirements, composition, realistic data, edge cases, usage, anti-patterns and deprecations, so people and AI agents can build without inventing patterns.

### R. Governance
- Where justified, add or improve: token validation, style lint rules, component-usage rules (for example, banning raw values or bypassing the DS), a11y checks, dependency boundaries, type safety, visual regression, component, integration and E2E tests, performance budgets, and CI gates.
- When the design book is supported, a CI gate can fail the build if design-system health drops below the agreed score (set `MIN_HEALTH` to the baseline score):
  ```bash
  npx github:Marinkayam/systemap scan . | sed -n '/^{/,$p' > systemap-scan.json
  node -e "const s=require('./systemap-scan.json').health.score; if (s < Number(process.env.MIN_HEALTH)) { console.error('Design system health '+s+' is below '+process.env.MIN_HEALTH); process.exit(1) }"
  ```
- Create or update `CLAUDE.md` with rules that are enforceable and grounded in the actual code: frontend architecture, DS usage, component reuse, styling, interaction contracts, a11y, state management, testing, definition of done, banned patterns and approval boundaries.

### S. Browser QA
Use whatever browser automation is available (Playwright or a browser tool). For each reachable route: take screenshots at each viewport, run the critical journeys, exercise forms, navigation and history, use each authorized role, read console errors and failed network requests, check overflow and alignment, loading and error states, the keyboard path and a11y. Use test accounts and fixtures only. Record routes you could not reach as unverified.

### T. Independent multi-perspective review
Run separate passes as a product designer, UX researcher, frontend architect, DS engineer, a11y specialist, performance engineer, QA engineer, PM, first-time user and power user. When subagents are available, run the passes in fresh agents that have not seen your reasoning, so the work is not grading itself. Merge the passes, remove duplicates, challenge the proposed fixes, and list the assumptions that need validation with real users.

### U. Prioritize
Record every finding in `findings.md` in this format:

```
### F-012 · Inconsistent destructive-action confirmation
Priority: P1 · Bucket: Systemic improvement · Status: open
Evidence: verified — src/features/x/Delete.tsx:42; baseline/screenshots/x-delete.png
Impact: user high · business medium · frequency daily
Effort: S · Risk: low · Confidence: high · Depends on: F-004
Proposal: …
Success measure: …
```

- **P0, critical:** security, data integrity, or a broken core function.
- **P1, high:** a major usability, a11y or functional problem.
- **P2, medium:** inconsistency, friction or maintainability.
- **P3, low:** polish, optimization or optional delight.

Buckets: Fix now · Systemic improvement · Requires product decision · Requires user validation · Requires backend support · Future opportunity.

Only items marked **Fix now** that are verified, low-risk and inside the approval boundaries may be implemented on your own.

### Implementation (modes `improve`, `redesign`)
- Work in small batches that can each be verified on its own: one concern per batch, one commit per batch.
- After each batch, run lint, types, the affected tests, and a browser check of the affected screens, and save before/after evidence in `baseline/batches/<n>/`.
- No unrelated refactoring and no scope creep. If something new turns up, add it to `findings.md` rather than fixing it inline.
- Update `PROGRESS.md` and `decisions.md` after every batch.

### V. Regression check
Compare against the baseline. Confirm: functions intact, API contracts compatible, permissions intact, routes and deep links valid, preferences intact, analytics firing, critical journeys passing, no a11y or performance regression, DS adoption the same or better, no needless dependencies, no new console errors or failed requests. Investigate any regression and record it before you call the work done.

### W. Release
In `release.md`: readiness verdict, rollback strategy (commits or flags to revert, data effects), known limitations and unverified areas, and future backlog.

## Continuous metrics

Record these in `baseline/metrics.json` on every run so future audits can compare against earlier ones:
- DS adoption (% of UI built from DS components)
- duplicate component count
- hardcoded style values
- UI state coverage %
- axe violations by severity
- test coverage and critical-journey coverage
- visual regression diffs
- bundle size and Core Web Vitals
- token compliance %
- design-system health score from systemap (when supported), with its hard-coded, unused-token and unrendered-component counts

The purpose is to keep the product from sliding back into inconsistency.

## Definition of done

Compiling is not done. A task is done only with evidence, where it applies, that functions work, existing behavior is kept, UI states are covered, interactions are consistent, a11y is addressed, responsive behavior has been checked, performance is acceptable, tests pass, the visual output has been inspected, docs are updated, and future regressions are reasonably guarded against.

If a capability, environment, permission or piece of information is missing, record the limitation in `PROGRESS.md` and continue with the work that can be done safely.

## End-of-run report

Keep it short:
1. Mode, scope, and what was skipped and why.
2. The top findings by priority, linked to `findings.md`.
3. What changed: batches, files, and before/after evidence (modes improve and redesign).
4. Items waiting on a product decision, backend support, user validation or approval.
5. What is unverified, and why.
6. Metric deltas against the baseline.
7. Where the design book is, if one was built.
8. The suggested next mode to run.
