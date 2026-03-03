---
name: feature-mockup-planner
description: Use when the user has a feature spec, PRD, or requirements document and wants a visual HTML mockup and implementation plan for developer handoff. Triggers on requests like "create a mockup", "make a prototype", "plan this feature", "create a dev handoff", or "make this into a project plan with mockup".
---

# Feature Mockup & Project Plan Generator

Generate two developer handoff artifacts from a feature specification:
1. **Interactive HTML mockup** — single-file, dark-themed, tabbed prototype with all screens
2. **Project plan** — phased implementation with hour estimates, schema changes, API design, and file references

## Process

```dot
digraph flow {
  "Read spec" -> "Explore codebase";
  "Explore codebase" -> "Ask clarifying questions";
  "Ask clarifying questions" -> "Generate project plan";
  "Generate project plan" -> "Generate HTML mockup";
  "Generate HTML mockup" -> "Open in browser";
  "Open in browser" -> "Iterate with user";
}
```

### 1. Read the Spec (or build one)

Read the feature spec file the user provides. Extract:
- All screens/views described
- Data models and schema changes
- User roles and permissions
- Edge cases and error handling
- UX requirements (mobile, touch, offline, etc.)

**If the spec is vague** (e.g., "add a reporting dashboard", "we need user management") — it's missing screens, data models, or workflows. In this case:
1. Explore the codebase first (Step 2) to understand what exists
2. Draft a structured mini-spec covering: screens, user flows, data model, permissions, and edge cases
3. Present the mini-spec to the user for approval before generating plan or mockup
4. Use AskUserQuestion to confirm scope: "Based on the codebase, here's what I think this feature needs — does this match your expectations?"

The mini-spec doesn't need to be as detailed as a full PRD. It just needs enough to answer: **what screens exist, what data flows through them, and who can do what.**

### 2. Explore the Codebase

Launch Explore agents (up to 8 in parallel) to understand:
- **Existing feature patterns**: page structure, context providers, component conventions
- **Data models**: existing schemas that the feature extends or references
- **Reusable code**: hooks, components, utilities that can be reused (scan queues, dialogs, tables, export patterns)
- **Permissions**: existing permission system and how to extend it
- **i18n**: translation file structure

### 3. Ask Clarifying Questions (bias toward skipping)

**Default: don't ask.** The spec + codebase exploration should answer most questions. Only ask when there's genuine ambiguity that would change the plan structure — not for nice-to-know details.

**Ask only if:**
- The spec describes something that contradicts what exists in the codebase (e.g., spec says "lanes" but codebase has no lane concept)
- There are two equally valid architectures and you can't determine which the user wants (e.g., replace vs coexist)
- A critical constraint is missing that would change the schema or API design

**Never ask about:**
- Implementation details you can decide yourself (naming, file structure, component breakdown)
- Things already answered by the spec or codebase exploration
- Preferences you can make a reasonable default for and iterate on later

**Maximum 1 round, maximum 2 questions.** Bundle related questions into a single AskUserQuestion call. If you're unsure, make a reasonable assumption, note it in the plan, and let the user correct during iteration.

### 4. Generate Project Plan

Write to `docs/plans/YYYY-MM-DD-<feature>-plan.md`. Structure:

```markdown
# Feature Name — Implementation Plan

## Context
Why this change is needed. 2-3 sentences.

## Mockup
Link to the HTML mockup file: `docs/plans/YYYY-MM-DD-<feature>-mockup.html`
Open in browser to see all screens with interactive elements and dev notes.

## Assumptions
List decisions made during planning that the developer should validate:
- e.g., "Only 1 active session at a time (not per-scope)"
- e.g., "Pallets in LTL zone use the same warehouseLocation model"
Flag each with who should confirm (PM, tech lead, etc.)

## Estimated Timeline
| Phase | Description | Hours | Rationale |
Table with all phases, hours for a senior dev familiar with codebase.
Total at bottom. Note which phases can run in parallel (e.g., backend 1-6 || frontend 7-10).

## Phase N: [Name]
**Estimate: Xh** — brief rationale
**Depends on:** Phase X (if applicable)

For schema phases: table of columns with types and purposes.
For API phases: table of procedures with inputs/outputs.
For frontend phases: component list, reuse notes, key UX points.

## Critical Files
Table of files to modify.

## Reusable Existing Code
Table of what to reuse and where it lives.

## Verification
Numbered checklist of end-to-end tests.
```

**Hour estimates should be realistic for a senior dev who knows the codebase.** Account for code reuse — if scan logic, offline queues, or table patterns already exist, don't pad hours.

### 5. Generate HTML Mockup

**REQUIRED:** Invoke the `frontend-design` skill before generating the HTML. Use it to guide visual design decisions, layout quality, and polish.

Write to `docs/plans/YYYY-MM-DD-<feature>-mockup.html`. Single self-contained file.

#### Match the Project's Design System

Before writing any CSS, extract the project's existing design tokens:
1. **Check for Tailwind config** — read `tailwind.config.*` or `app/globals.css` for CSS custom properties
2. **Check for shadcn/ui theme** — read the project's CSS variables (e.g., `--background`, `--foreground`, `--primary`, `--muted`, `--border`, `--radius`)
3. **Check existing components** — look at how cards, tables, buttons, badges, and dialogs are styled in the actual app

Map the project's tokens into the mockup's CSS variables so the mockup looks like it belongs in the real app:

```css
/* Example: mapping shadcn/ui dark theme tokens */
:root {
  --bg: /* from --background */;
  --surface: /* from --card */;
  --surface2: /* from --muted */;
  --border: /* from --border */;
  --text: /* from --foreground */;
  --text-muted: /* from --muted-foreground */;
  --accent: /* from --primary */;
  --green: /* from --chart-2 or project's success color */;
  --amber: /* from --chart-4 or project's warning color */;
  --red: /* from --destructive */;
  --radius: /* from --radius */;
}
```

Also match:
- **Font family** — use the same font stack as the project
- **Border radius** — match the project's radius values
- **Spacing scale** — use similar padding/gap values
- **Component patterns** — if the project uses pill badges, use pills; if it uses rounded rectangles, match that

#### Structure
- **Title bar** — app name + feature name, matching the project's navigation style
- **Tab bar** — one tab per screen/view in the feature flow
- **Each screen** is a `<div class="screen">` toggled by tab clicks
- **Annotation callouts** on each screen explaining UX intent to the developer
- **Dev note callouts** (dashed border) with implementation details (API calls, state management, edge cases)
- **Interactive elements**: buttons navigate between screens, inputs accept text, checkboxes toggle, dialogs open/close
- **Footer or header link** to the companion plan file: "See implementation plan: `YYYY-MM-DD-<feature>-plan.md`"

#### Mandatory Responsive Breakpoints

```css
/* Tablet (768px) */
@media (max-width: 768px) {
  /* - Two-panel layouts collapse to single column */
  /* - Tables get horizontal scroll */
  /* - All buttons min-height 44px (touch targets) */
  /* - Checkboxes enlarged to 24px */
  /* - Dialogs expand to 95% viewport width */
  /* - Card headers wrap */
}

/* Phone (480px) */
@media (max-width: 480px) {
  /* - Navigation simplified (hide breadcrumbs) */
  /* - Stats grids go single column */
  /* - Input actions stack vertically below input */
  /* - Dialogs stack buttons full-width */
  /* - Minimal padding */
  /* - Headings smaller */
}
```

#### JavaScript Rules
- **Use safe DOM methods only** — `createElement`, `textContent`, `appendChild`. Never `innerHTML`.
- **Single state object** pattern for interactive elements
- **All dialogs**: open/close via class toggle on overlay, close on backdrop click
- Use `var`-free JS (`const`/`let` only) — but note linters may flag inline `<script>` in HTML files; this is acceptable for mockup files.

#### Content Guidelines
- Use **realistic mock data** (real-looking IDs, names, dates, SKUs)
- Show **multiple rows** in tables (4+ rows with varied statuses)
- Pre-populate **form fields** with example values where helpful
- Show **edge states**: empty notes, filled notes, checked/unchecked items

### 6. Open and Iterate

Run `open <file>.html` to launch in browser. Ask user for feedback. Common iterations:
- Adding/removing screens
- Changing interaction flow (e.g., inline input vs dialog)
- Mobile layout adjustments
- Adding fields or columns

**Keep plan and mockup in sync.** Every mockup change that adds a field, column, or interaction must be reflected in the plan (schema columns, API inputs/outputs, component descriptions). Update both files together — never change one without checking the other.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Linter/formatter strips `<style>` and `<script>` contents | Project formatters (Biome, Prettier) may empty inline tags in HTML files. **Always verify the file after writing** — re-read it and check that `<style>` and `<script>` still have content. If corrupted, rewrite from the working copy. Consider saving the HTML outside the project root or adding it to the formatter's ignore list. |
| Changing mockup without updating plan | Every new field, column, dialog, or interaction in the mockup must be reflected in the plan (schema, API inputs, component list). Always update both together. |
| Hardcoded colors that don't match the project | Extract CSS variables from the project's theme (tailwind config, globals.css, shadcn tokens) |
| Skipping frontend-design skill | Always invoke `frontend-design` before generating the HTML |
| Using a generic dark theme instead of project theme | Map project's `--background`, `--primary`, `--border`, etc. into mockup CSS variables |
| Putting CSS/JS in external files | Everything inline in one HTML file |
| Using innerHTML | Use createElement + textContent |
| Forgetting mobile breakpoints | Always include 768px and 480px media queries |
| Generic placeholder data | Use realistic IDs, names, dates |
| Padded hour estimates | Account for existing code reuse |
| Missing dev notes | Every screen needs a dev-note callout |
| Annotation-free screens | Every screen needs an annotation explaining UX intent |
| Non-interactive mockup | Buttons should navigate, inputs should accept text, dialogs should open |
| Different font/radius than the project | Match the project's font-family and border-radius exactly |
