# Feature Mockup Planner

Generate two developer handoff artifacts from a feature specification:

1. **Interactive HTML mockup** — single-file, responsive prototype with all screens, realistic data, and developer notes
2. **Project plan** — phased implementation with hour estimates, schema changes, API design, assumptions, and file references

## When to Use

- You have a feature spec, PRD, or requirements document
- You want a visual mockup and implementation plan for developer handoff
- You need to quickly scope and estimate a feature for your team

## What It Does

1. **Reads the spec** (or drafts a mini-spec if the input is vague)
2. **Explores the codebase** to find existing patterns, schemas, and reusable code
3. **Generates a project plan** with phased implementation, hour estimates, critical files, and assumptions
4. **Generates an HTML mockup** matching the project's design system with interactive elements, responsive breakpoints, and dev notes on every screen
5. **Opens in browser** for iteration

## Features

- Invokes `frontend-design` skill for design quality
- Matches project's existing design system (Tailwind, shadcn/ui, or custom CSS tokens)
- Mobile responsive (768px tablet + 480px phone breakpoints)
- Touch-friendly (44px tap targets, enlarged checkboxes)
- Plan and mockup stay in sync during iteration
- Handles vague specs by drafting a structured mini-spec first
- Realistic mock data (IDs, names, dates, SKUs)

## Installation

```bash
# First, add the marketplace (one-time):
/plugin marketplace add rgdcastro/claude-skills

# Then install:
/plugin install feature-mockup-planner@claude-skills
```

## Usage

```
# With a spec file
"Here's my feature spec: @docs/feature-spec.md — create a mockup and project plan"

# With a vague request
"I need a reporting dashboard for our admin panel — create a mockup and plan"

# Iteration
"Add a notes column to the cleanup table"
"Make the scan dialog open automatically after each scan"
```

## Output

Files are saved to `docs/plans/`:
- `YYYY-MM-DD-<feature>-plan.md` — Implementation plan
- `YYYY-MM-DD-<feature>-mockup.html` — Interactive mockup

## License

MIT
