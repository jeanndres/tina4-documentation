---
title: Tina4 UX - Shared Design Contract
summary: The one reference every design skill in the family cites, instead of each skill repeating the rules. Generic by design, it holds for any Code Infinity project.
tags:
  - design
  - ux
  - skills
  - contract
  - design system
---

# Tina4 UX - Shared Design Contract

The one reference every design skill in the family cites, instead of each skill repeating the rules. Generic by design: it holds for any Code Infinity project.

A contract so the skills agree on how they work, not on what any one product looks like. Each skill keeps its own method; this is the ground they stand on together.

> **Status:** draft v0.1, for review. **Scope:** the whole tina4 UX family. **Changes:** see section 12.

## 1. What this is, and is not

**It is** the shared frame and the rules of engagement that every skill in the family inherits. The ownership map, the shared words, the evidence bar, the safety rules, the way a skill asks and waits. A skill cites the contract rather than restating it.

**It is not** a brand or a product's design system. Tokens, fonts, contrast pairs and component rules live in each project's `design/DESIGN.md` and `ui-guide.html`. A project's own filled-in guidelines are the worked instance of that shape; they inform the columns this frame expects, never its values.

### The test for whether something belongs here

Would it hold for every Code Infinity project? If yes, it is contract. If it names a token, a typeface, a colour or a client, it belongs in that project's `DESIGN.md`, not here.

| Contract (generic) | Project record (instance) |
|---|---|
| Any fill under text clears 4.5:1 | The promo colour is a specific hex |
| State the contrast ratio, do not eyeball it | Body text is a named typeface at named sizes |
| Status carries a word, not colour alone | Confirmed is a specific green |
| One filled primary action per view | Primary is blue, promo is pink |

## 2. Ownership map: one check, one owner

Every need has exactly one owner. A skill that notices something outside its remit names it and hands off; it does not quietly do the next skill's job. The right-hand column is the boundary, so the hand-offs are explicit.

| The need | Owner | Not its job - hands off to |
|---|---|---|
| Brand identity, design tokens, computed contrast, the design system itself | **tina4-design** | Checking live screens against the system, to design-qa |
| Who the users are, their jobs, coverage, walking the app as a role, and planning research to turn an assumption into a fact | **tina4-personas** | Journeys and flows, to architect. Brand and market research, to design |
| Journeys, system flows, the completeness net, which features should exist and what is missing | **tina4-architect** | The brief for one specific feature, to feature-notes |
| The forward brief for a single feature: its intended behaviour and the states it must cover, as the target QA later checks against | **feature-notes** | Evaluating the built screen, to design-qa. Per-flow completeness, to architect |
| Evaluating a live screen against this project's design system | **tina4-design-qa** (formerly tina4-ux-review) | Defining the system, to design. Generic AI-tells, to design-lint. WCAG depth, to a11y |
| Generic "this looks AI-generated" tells, with no project system needed | **tina4-design-lint** | Matching a specific DESIGN.md, to design-qa |
| WCAG 2.1 AA conformance audit and fixes | **tina4-a11y** | Visual system match, to design-qa |
| SEO and AI-search optimisation | **tina4-seo** | Semantic HTML that also serves a11y, to a11y |
| Manual QA and UAT plans with results tracking | **tina4-test-plan** | Persona test scripts can seed it, from personas |

*Two entries are target state: `feature-notes` is to be built as its own skill, and the research mode folds into `tina4-personas`. The other seven skills exist today.*

### Ruling: feature-notes is its own skill, not a mode of design-qa

The verb decides it. feature-notes is generative: it writes what a feature should be and the states it must cover, before anyone builds. design-qa is evaluative: it judges a built screen against the system. Those are opposite ends of the lifecycle, so they get separate owners. The feature note is the agreed target that design-qa checks against. If feature-notes ever proves too thin to stand alone, it folds **up** into architect, which already enumerates states per flow, never **down** into QA.

### Ruling: research-brief-builder folds into tina4-personas, not tina4-design

There are two kinds of research and they already have homes. Market and brand research belongs to design (its intake feeds DESIGN.md audience notes). User and product research, planning a study to turn an assumption into a fact, is the personas question exactly; personas already splits every persona into Facts and Assumptions, and the brief is the tool that moves one across. So the research-planning mechanics live in personas as a research mode; when design needs audience research it cites that mode rather than carrying its own copy. One owner for "plan research"; design links to it.

## 3. Source of truth

When two sources disagree, resolve in this order and say which one you followed.

1. **The project's `design/DESIGN.md`** - the living design record and its tokens, contrast pairs and rationale log.
2. **The UI guide** (`ui-guide.html`) - how the tokens become components.
3. **The code** - the CSS variables and markup as they actually ship.
4. **Skill taste** - the skill's own defaults, used only where the three above are silent, and flagged as taste, not law.

The design record is the source of truth for decisions. A tracker or issue board gets copies of work items only, never the personas, the system or the record itself.

## 4. Shared vocabulary

Same words in every skill, so a finding reads the same whoever raised it.

### Severity, for skills that rank findings

Not every skill ranks findings: some size by effort (below), some mark coverage instead. A skill that does rank uses these three words, not its own. A skill that does not rank says so and leaves severity out.

- **Critical** - blocks a user, or breaks the brand or an accessibility floor. Fix before ship.
- **Major** - noticeably wrong against the system. Fix this cycle.
- **Minor** - polish. Worth doing, not worth blocking on.

### Size, never time

Effort is **S, M or L**, or the team's own point scale. Skills never estimate hours or days: they do not bill, and a time guess drifts the moment it is written.

### Coverage marks

Where a skill maps jobs or features: ✅ available, 🟡 partial, ❌ gap, ❓ not confirmed. Available is not the same as **proven**: a job is proven only once it has been done without trouble in a test or in real use.

### The state set

One name per state, used everywhere: **empty, loading, error, success, permission, edge**. See section 11.

## 5. Evidence discipline

- **Measured, not felt.** State the number: the contrast ratio, the pixel value, the count. Do not eyeball what can be measured.
- **Cite the source.** Point at `file:line`, a route, or a screen and the element on it. A claim with no location is not yet a finding.
- **Hypothesis until corroborated.** Something seen once and not reproduced is marked a hypothesis, not stated as fact.
- **Evidence before verdict.** Show what you found, then give the judgement, so the user can check the step.

## 6. Scope and safety

- **Propose, do not change.** A skill drafts and shows; the user approves before anything is written, sent or raised.
- **The record is the source of truth.** Work lands in the project's markdown and files first; trackers get copies of work items only.
- **Live data is look-only.** Tests run on a local copy, or a test environment the user names, with test users. Never production, never real credentials, never a break-glass or admin bypass.
- **Nothing leaves the workspace without a yes.** No tracker push, no bug raised, no message sent until the user says yes to that exact list.
- **Credentials come from the project's own `.env` or seed and fixture files,** never typed into chat, never a real person's password for another service.

## 7. Interaction conventions

### Gates

A gate is a point where the skill stops and waits. It ends the turn. The skill does not answer its own gate or carry on past it, even when the session is called autonomous. Only the user's own message waives a gate.

### Skill-active marker

Each skill opens its replies with its own small marker while it is guiding the session, and drops it once the conversation has clearly moved on. The marker tells the user which skill is driving.

### Degrees of freedom

Every skill sorts its rules into three kinds, so the user knows what is fixed and what is theirs to steer.

| Marker | Meaning |
|---|---|
| 🔒 Non-negotiable | Holds however small the task. Safety, accessibility floors, the record as source of truth. |
| 🎚️ Default with a reason | Follow unless this project genuinely differs. State the reason when you depart. |
| 🧭 Judgement | Read the task and choose. The skill explains the call it made. |

### Questions

Ask in batches, with a cap per turn, then draft from what you have rather than stalling. Where the skill offers options, letter them and mark one as recommended. A stated assumption beats a stalled interview.

## 8. The independent critic

A skill does not mark its own homework. Before a sign-off that carries weight, a second pass with fresh eyes, from a different and stronger model, reviews the work. Each skill names the model it uses. This matters most for the evaluative skills, design-qa and design-lint, and for this contract itself. The critic's job is to break the finding, not to agree with it.

## 9. House style and output

- **South African English.**
- **No em dashes or en dashes.** ASCII punctuation only.
- **Lead with the result,** then the reasoning.
- **Plain language, short sentences.** Many readers do not speak English first.
- **No decorative emoji in deliverables.** The markers above are content, not decoration, and are the one exception.
- **Deliverables persist as files** in the project. Where a generator exists, the output is generated and never hand-edited: a script reads the source and prints every number, and a checker proves the page matches.

## 10. Engineering constraints

- **Zero third-party dependencies** in generated tooling. No installs.
- **A current Node LTS** for scripts, **headless Chrome** for PDFs and screenshots. Each skill pins the exact version it needs.
- **Generated, not hand-edited.** To change a generated report, change the source and rebuild.

## 11. Design principles core

The generic design rules every skill assumes. The values that satisfy them live in each project's `DESIGN.md`. The accessibility rules here are the baseline every skill designs to; auditing conformance against them is `tina4-a11y`'s job, so they are a shared baseline, not a second owner.

- **Every interactive view designs all its states:** empty, loading, error, success, permission, edge (the unusual but valid: long text, zero or huge values, a slow network). A view with only the success state is unfinished.
- **Not by colour alone.** Every state and meaning carries a word or a shape as well as a colour.
- **One primary action per view.** One filled button; everything else is quieter.
- **Contrast is measured against the real background,** including tints, not against white by default.
- **Focus is visible** and **targets are big enough:** a clear focus indicator, 24px minimum target, 44px on touch.
- **Errors are recoverable and in words** beside the thing that failed, saying what to do next.

## 12. How this contract changes

This contract is one source, so a change to it changes every skill that cites it. To keep that safe:

- **One owner** holds it, the design lead, and it changes by pull request, never edited in place without one.
- **Each change bumps the version** in the status line, with a one-line note of what moved.
- **Skills cite the contract by name and version,** so a skill written against v0.1 is not silently moved to v0.2. Re-pointing a skill at a newer version is a deliberate edit in that skill, not a side effect of editing this page.

---

Draft v0.1 for review. Once settled, each design skill cites this file from its "siblings and boundaries" section, replacing the copies the skills carry today. The two rulings in section 2 are locked. Open review point: whether any skill needs a boundary row not yet listed.
