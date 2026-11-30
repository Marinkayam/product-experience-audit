# Product Experience Audit — a Claude Code skill

**Turn Claude Code into a multidisciplinary product team that audits, improves and governs an existing product, directly in the codebase.**

[עברית ←](README.he.md)

![The audit loop](media/loop.gif)

[![Watch the 70-second overview](media/poster.jpg)](media/product-experience-audit.mp4)

▶ [Watch the 70-second overview (MP4)](media/product-experience-audit.mp4) · [Open the animated page](https://marinkayam.github.io/product-experience-audit/)

**[⬇ Download the skill (ZIP)](https://github.com/Marinkayam/product-experience-audit/raw/main/dist/product-experience-audit.zip)**

---

## In plain words

You run one command. Claude goes through your product the way a senior product team would: it opens the screens, reads the code, and tells you what's broken, what's inconsistent and what's missing, most important first. If you let it, it fixes the safe stuff, shows you before and after, and writes rules so the same mess doesn't come back.

**What you actually get:**

- **A ranked list of problems.** For example: "this button looks different on three screens", "this form has no error message", "this color is typed straight into the code instead of coming from the design system".
- **A map of your product.** Every screen, every flow, and what each one depends on.
- **Fixes for the safe issues**, one at a time, with before-and-after screenshots.
- **Rules in `CLAUDE.md`**, so the next AI session builds the same way instead of inventing new patterns.
- **A design book, built from your code.** Every color, font and component on one browsable site, every variant side by side, a playground for every prop, and a health score. No stories to write. (Powered by [systemap](https://github.com/Marinkayam/systemap).)
- **A baseline**, so next time you can see whether things got better or worse.

**What it won't do:** change business logic, touch real data, deploy, or pretend it checked something it didn't.

## Why you need it (especially if you're building solo with AI)

- **You don't have a team.** No designer, no QA, nobody looking at the product as a whole. This skill plays that role.
- **AI builds fast, but a little differently every time.** A month in, you have three kinds of buttons and a product that feels stitched together.
- **An inconsistent product loses trust.** Users and investors feel it, even when they can't say why.
- **The costly bugs hide in the corners:** an empty screen, a missing error message, a form that submits twice. Nobody checks them until a customer gets stuck.
- **Fixing early is cheap.** Every new feature built on a messy base doubles the cleanup later.
- **It doesn't break what works.** It maps what exists first, changes things only after that, and checks that nothing broke.
- **It teaches the next AI session your product's rules,** so the mess doesn't come back with the next feature.
- **It costs one command.** You don't need to know what WCAG or design tokens are to get value from it.

## What it is

`product-experience-audit` makes Claude Code work like a principal product designer, UX researcher, frontend architect, design-system engineer, accessibility specialist, performance engineer, QA engineer and PM at once.

Instead of looking at one screen, it reads the code, runs the app, maps routes, journeys, components and permissions, and returns a prioritized list of findings. In the modes that allow it, it also fixes them in small, verified batches.

## Why it matters

Every product builds up design and technical debt: duplicated components, hardcoded values instead of tokens, interaction patterns that disagree, forgotten edge cases and undocumented decisions. It happens even in teams with a mature design system, and it is hard to see when you work feature by feature.

## Why you need it when you build with AI

AI speeds that drift up. Each prompt solves a local problem, and each answer is reasonable on its own. After dozens of sessions you have three "almost identical" buttons, five shades of the same brand color, and modals that each close differently.

The skill brings back the whole-product view, and it adds two things AI work needs most:

1. **Honesty by design.** Every finding is labelled `verified` or `assumption`. It may not invent test results, screenshots or metrics, or claim it checked a screen it never opened. It stops and asks before touching security, business logic, real data or a deploy.
2. **Rules for the next agent.** In `govern` mode it writes `CLAUDE.md` rules and automated checks, so every future AI agent on the project follows the design system instead of inventing new patterns. That is the difference between fixing a problem once and keeping it from coming back.

## Six modes

| Mode | What it does | Touches product code? |
|---|---|---|
| `audit` | Inspects the product and reports findings | No — read-only |
| `improve` | Audits, then fixes verified low-risk "Fix now" items in small batches | Yes |
| `redesign` | Modernizes the experience while keeping every function (parity matrix first) | Yes, after approval |
| `validate` | Regression check against the saved baseline | No — tests and evidence only |
| `govern` | Lint rules, token checks, CI gates and `CLAUDE.md` | Rules, tests and docs only |
| `designbook` | Builds a live design book from your code | No — only its config and the built site |

## Design book

`/product-experience-audit designbook` builds a live design book of your product with [systemap](https://github.com/Marinkayam/systemap):

- **Foundations:** colors, type, radius, shadows, spacing and motion, straight from your CSS.
- **Every component**, rendered live with your own styles, every variant side by side.
- **A playground for every prop**, with the exact JSX to copy.
- **A health report:** hard-coded values, tokens nobody uses, components nobody renders.

It builds a static site you can share on GitHub Pages, Vercel or Netlify. The same scan feeds the audit in every mode, so each hard-coded value comes with its file and line, and the health score is tracked from run to run. In `govern` mode it can add a CI check that fails when the score drops.

Works with React (TypeScript or JavaScript), Tailwind v4 on Vite or Next.js, and plain CSS variables. For other stacks the skill uses your Storybook, or writes a static page and says plainly that it isn't live.

## Install

**Option 1 — for all your projects**

```bash
mkdir -p ~/.claude/skills/product-experience-audit
curl -fsSL https://raw.githubusercontent.com/Marinkayam/product-experience-audit/main/skills/product-experience-audit/SKILL.md \
  -o ~/.claude/skills/product-experience-audit/SKILL.md
```

**Option 2 — for one project (shared with your team through git)**

```bash
mkdir -p .claude/skills/product-experience-audit
curl -fsSL https://raw.githubusercontent.com/Marinkayam/product-experience-audit/main/skills/product-experience-audit/SKILL.md \
  -o .claude/skills/product-experience-audit/SKILL.md
```

**Option 3 — ZIP:** [download it](https://github.com/Marinkayam/product-experience-audit/raw/main/dist/product-experience-audit.zip) and unzip it into `~/.claude/skills/` or your project's `.claude/skills/`. The same ZIP can be uploaded as a custom skill in the Claude apps.

## How to roll it out

1. **Start read-only, small scope.**
   ```
   /product-experience-audit audit scope=checkout
   ```
   One screen or journey first, not the whole product, so you can check that the findings are relevant.
2. **Read what it created.** It writes `docs/product-audit/`: product map, parity matrix, findings ranked P0–P3, and a metrics baseline. `PROGRESS.md` lets the next session continue where this one stopped.
3. **Move to `improve`** once the findings look right. It fixes only "Fix now" items, one concern per commit, with before/after evidence.
4. **Close with `govern`** so the rules land in `CLAUDE.md` and CI.
5. **Run `designbook`** to give the team one place to see the whole system.
6. **Run it again** when you join a project, before a redesign, before a big release, and periodically. Each run compares itself with the last one.

**Tip:** if you have a design-system skill or a product-terminology skill, keep them in the same skills folder. The audit loads them and their rules win over its generic advice.

## What it does not replace

Real user research, final visual judgment and screen-reader testing still need people. The skill lists those as unverified instead of claiming them.

## Repository

```
skills/product-experience-audit/SKILL.md   the skill
dist/product-experience-audit.zip          the same skill, zipped
media/                                     video, poster and GIF
docs/index.html                            the animated overview page
```

## License

MIT — use it, fork it, adapt it to your product. See [LICENSE](LICENSE).
