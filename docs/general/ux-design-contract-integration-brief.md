---
title: UX Design Contract - Integration Brief
summary: A handover for the tina4 maintainer. How to wire each design skill to the shared contract, with the exact edit per skill, the two re-home items, packaging steps and a done checklist.
tags:
  - design
  - ux
  - skills
  - contract
  - integration
---

# Integration Brief: wiring the design skills to the Shared Contract

A handover for the tina4 maintainer. It turns the [Shared Design Contract](ux-design-contract.md) from a standalone page into the thing every design skill cites, with the exact edit per skill.

**For:** the tina4 maintainer. **Blocked on:** Andre's approval of the contract.

The contract already exists. This brief is the apply step: strip the duplicated rules out of each skill and point it at the one source instead, keeping only what is that skill's own.

## 1. Before you start

Two things must be true first, in order.

1. **Andre approves the contract** as the family standard. Nothing below should land before that.
2. **The contract page is live upstream.** It is merged today on the fork (`jeanndres/tina4-documentation`, at `docs/general/ux-design-contract.md`). For skills to cite a stable address, it needs to land on `tina4stack/tina4-documentation` too, so it publishes to the real site. Do the contract page and the skill edits in the same release, so no citation points at a page that is not there yet.

> **Confirm the final URL before you paste it anywhere.** The expected address is `https://tina4.com/general/ux-design-contract` (from `docs/general/ux-design-contract.md`). Confirm the deployed slug, then use that one address in every skill. The repo's link-check gate will fail the build if it 404s, which is the safety net.

## 2. The one citation to paste

Every skill gets the same short block, near the top of its body, usually just before or in place of its "Siblings and boundaries" or "Degrees of freedom" heading.

> **Shared contract.** This skill follows the Tina4 UX Shared Design Contract, **v0.1**: `https://tina4.com/general/ux-design-contract`. It is the source of truth for the ownership map, the shared vocabulary (severity, sizing, the state set), evidence discipline, scope and safety, and the interaction conventions (gates, markers, degrees of freedom). Only this skill's own additions are listed below.

The contract requires skills to cite it **by name and version** (its section 12), so editing the contract page does not silently move every skill. Set the version to the contract's current version when you integrate (v0.1 today); re-pointing a skill at a newer version is then a deliberate edit in that skill, not automatic. After the citation, the skill keeps its own rules and nothing generic. The next section is the rule for deciding which is which.

## 3. The pattern: what moves out, what stays

Each skill repeats blocks that now live in the contract. Cut the generic, keep the specific. By section:

| Section in the skill | Keep (skill's own) | Cut, now in the contract |
|---|---|---|
| **Degrees of freedom** | The skill's actual 🔒 / 🎚️ / 🧭 rules. | The legend that explains what the three markers mean. Contract section 7. |
| **Gates** | The skill's own numbered gates and what each waits for. | The generic "a gate ends the turn, only the user waives it" paragraph. Contract section 7. |
| **Siblings and boundaries** | The skill's own row, and any hand-off unique to it. | The rest of the sibling list. Link to the contract's ownership map (section 2) instead. |
| **Severity, sizing, the state set** | Nothing skill-specific here usually. | All of it. Contract sections 4 and 11. |
| **Evidence, scope and safety, house style** | Any threshold unique to the skill. | The shared wording. Contract sections 5, 6, 9. |

Rule of thumb: if the paragraph would read the same in another design skill, it belongs to the contract now. If it names this skill's own gates, marker, checks or thresholds, it stays.

## 4. Per-skill change-list

Line anchors are from the sources on hand and may shift; treat the heading name as the real target. **cite** is a trim-and-point edit. **re-home** is a content change, not just a citation.

| Skill | Sections to edit | What to do |
|---|---|---|
| **tina4-design** (cite) | Degrees of freedom (~L63), Gates (~L184) | Add the citation. Trim the generic gate and marker prose. Keep fully inline its DESIGN.md authority and brand method: design owns the system, so its own rules are not generic. |
| **tina4-personas** (cite, re-home) | Degrees of freedom (~L45), Gates (~L76), Siblings and boundaries (~L94) | Add the citation. Keep its gates 1 to 7 and its own boundary row; cut the duplicated marker, severity and safety text. Plus the ruling: fold `research-brief-builder` in as a research mode here (see section 5). |
| **tina4-architect** (cite) | Degrees of freedom (~L45), Scope (~L348), Boundary crossings (~L453) | Add the citation. Keep its "each boundary crossing owns a test" method. Reconcile its boundary-crossings list with the contract map, and add the hand-off: architect gives per-flow states, `feature-notes` owns the per-feature brief. |
| **tina4-design-qa** (cite) | Siblings and boundaries (~L52) | Add the citation. Keep its own row with the "(formerly tina4-ux-review)" note, its mockup gate and its probes. This is the evaluative owner; its method stays. |
| **tina4-design-lint** (cite) | "Accessibility is NOT in scope" boundary (~L36) | Add the citation. Keep the AI-tells catalogue inline, it is this skill's whole value. Cut any duplicated severity, evidence or house-style text. |
| **tina4-a11y** (cite) | Degrees of freedom (~L36) | Add the citation. a11y owns WCAG depth; keep its audit method. Cut the generic marker and evidence duplication. |
| **tina4-seo** (cite) | Degrees of freedom (~L71) | Add the citation. Keep the SEO and AISO method. Cut the generic duplication. |
| **tina4-test-plan** (cite) | No shared-rule headings found | Lightest touch. Add the citation near the top and confirm it uses the contract's severity words (Critical / Major / Minor). Keep everything else. |
| **feature-notes** (re-home) | New or rewritten SKILL.md | Not a citation job. Per the ruling, it stays a standalone skill, repositioned as the per-feature design brief that feeds design-qa. Give it a SKILL.md with the citation and its own boundary row. It is the Figma-era skill being re-homed. |
| **research-brief-builder** (re-home) | Retire as standalone | Not a citation job. Per the ruling, its machinery moves into `tina4-personas` as a research mode. Retire the standalone skill once personas carries it. |

## 5. The two edits that are not just citations

Most of this brief is trim-and-point. Two items are real content changes, called out so they are not treated as find-and-replace.

- **feature-notes becomes the per-feature design brief.** It writes a feature's intended behaviour and its states before build; design-qa later checks the built screen against it. If it proves too thin to stand alone, fold it up into architect, never down into design-qa.
- **research-brief-builder folds into tina4-personas.** The research-planning mechanics live in personas as a mode that turns a persona Assumption into a Fact. When tina4-design needs audience research, it cites that mode rather than carrying its own copy.

## 6. Packaging and release

Skills ship as versioned bundles under `docs/public/skills/<version>/<skill>/` with a `skills.sha256` manifest and an installer, so this is not a loose file edit.

1. Edit each `SKILL.md` in its source repo.
2. Bump each touched skill's version.
3. Regenerate the bundle under `docs/public/skills/<version>/` and the `skills.sha256` manifest.
4. Run the skill checks and the repo's link-check, so the contract URL resolves.
5. One upstream PR to `tina4stack` carrying the contract page and the skill edits together.

## 7. Definition of done

- [ ] The contract page is live at the cited URL, upstream.
- [ ] Every design skill carries the one citation line, naming the contract version it was written against.
- [ ] No skill still duplicates the ownership map, the severity words, the gate definition, the marker legend or the state set.
- [ ] Each skill keeps only its own gates, marker, checks and thresholds.
- [ ] feature-notes is re-homed as the per-feature brief; research-brief-builder is folded into personas.
- [ ] design-qa's row shows "(formerly tina4-ux-review)".
- [ ] link-check passes; no citation 404s.

---

Scope note: eight of the nine mapped skills were inspected directly (design, personas, architect, design-qa, design-lint, a11y, seo, test-plan). feature-notes and research-brief-builder are the two re-home items and are handled by the rulings, not by a citation. Line anchors are a guide; the heading names are the real targets.
