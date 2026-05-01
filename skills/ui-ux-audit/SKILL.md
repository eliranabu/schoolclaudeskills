---
name: ui-ux-audit
description: >
  Systematic UX audit using NN Group heuristics, WCAG, F-Pattern, and Fitts's Law.
  Activate when auditing user interfaces for usability issues.
origin: SchoolClaude
tools: Read, Write, Edit
---

# UI/UX Audit

## When to Activate
- Systematic usability audit of a product
- Finding friction points in user flows
- Evaluating new designs against heuristics
- Preparing redesign recommendations

## Core Patterns

- **Nielsen's 10 Heuristics**: Visibility, match real world, user control, consistency, error prevention, recognition over recall, flexibility, aesthetic minimalism, error recovery, help
- **F-Pattern scanning**: Users scan top-left to right, then down left side — critical content in F-pattern zones
- **Fitts's Law**: Time to target = a + b × log(distance/size) — large close targets are faster to click
- **Miller's Law**: 7±2 items in working memory — chunk navigation, forms, and options appropriately
- **WCAG checklist**: Color contrast (4.5:1), keyboard nav, alt text, form labels, focus indicators
- **Heuristic severity**: 0 = no issue, 1 = cosmetic, 2 = minor usability, 3 = major usability, 4 = catastrophic
- **Error prevention audit**: Are destructive actions confirmed? Are required fields marked? Is data preserved on error?
- **Information architecture**: 3-click rule (debated but useful) — critical actions within 3 clicks from home
- **Cognitive load**: Count decisions per screen — ideal is 1-2; if > 5, candidate for progressive disclosure
- **Mobile audit**: Thumb zone analysis — bottom 60% of phone screen is primary thumb reach zone

## Example Usage

```
Audit Report Template:

HEURISTIC VIOLATIONS:
[H1] Visibility of system status
  Finding: Upload progress not shown after clicking Submit
  Severity: 3 (Major) — user has no feedback that action occurred
  Fix: Add progress indicator within 100ms of submission

[H5] Error prevention
  Finding: Account deletion has no confirmation dialog
  Severity: 4 (Catastrophic) — irreversible action without safeguard
  Fix: Two-step confirmation with typed confirmation input

WCAG ISSUES:
  [2.4.3] AA — Focus order: Tab moves from header to footer, skipping main
  [1.4.3] AA — Contrast: Gray text on white (#9ca3af on #fff = 2.85:1, fails)
  [4.1.2] A  — Name/Role/Value: Custom dropdown has no ARIA role

FITTS'S LAW ISSUES:
  - Primary CTA button: 120px wide (ok), but 800px from top of page (too far)
  - Mobile: Delete button 24px (too small for thumb target)

PRIORITY MATRIX:
  P0 (Fix now): Severity 4 issues, WCAG Level A failures
  P1 (Next sprint): Severity 3, WCAG Level AA failures
  P2 (Backlog): Severity 2, cosmetic improvements
```

## Key Principles
1. Heuristic audits catch 80% of usability issues before user testing
2. Severity + frequency = priority — frequent low-severity issues outrank rare catastrophic ones
3. Document with screenshots — abstract findings without visual proof get deprioritized
4. Audit from user perspective — what does a first-time user see and feel?
5. Always pair audit with user testing — heuristics predict; testing confirms
