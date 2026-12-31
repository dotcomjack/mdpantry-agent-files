---
name: fill-agent-files
description: Writes AGENTS.md, CLAUDE.md, a Cursor rule and other agent instruction files for this repository from the mdpantry starters, filling each blank from the repository's own files or the person's answers, and saves a new file, or changes an existing one, only after the person's yes. Use when asked to add or set up agent instructions. Also use when asked whether those files are still true.
---

# Fill the agent files

Each file below is a starter: a real file with blanks written like `<this>`.

| Save as | For |
| --- | --- |
| `AGENTS.md` | For any coding agent |
| `CLAUDE.md` | For Claude Code |
| `.cursor/rules/my-rule.mdc` | For Cursor |
| `DESIGN.md` | For your design tokens |
| `llms.txt` | For your website |
| `SKILL.md` | For one agent skill |
| `CLAUDE.local.md` | For your own notes, not for commit |
| `.claude/agents/my-subagent.md` | For one Claude Code subagent |
| `.github/copilot-instructions.md` | For GitHub Copilot |
| `.cursorrules` | For Cursor, the older single file |
| `SOUL.md` | For an OpenClaw agent |

Before you save `CLAUDE.local.md`, tell the person that you do not add it to `.gitignore`. In a project that relies on `AGENTS.md`, also tell them: `CLAUDE.local.md` counts as a `CLAUDE.md`, so by default Claude Code then stops reading `AGENTS.md` for them.

## Steps

1. Pick the files the person named. If they named none, pick `AGENTS.md` and `CLAUDE.md`. If they asked only for a check, pick only the files that already exist, create none, and end after step 2. Save or change only the paths in the table above, inside this repository.
2. Before writing, look for each of them. Where one already exists, do not rewrite it. Check it: compare every command in it with the manifest, scripts and CI, and every path in it with the folders. List each one that no longer matches, with its line, what the repository has now and the fix. A fix follows the rules of step 4. When all of them match, say that the commands and paths match and that nothing else was checked. Change a file only after the person agrees to that file's fixes.
3. Take each starter you still need from the Starters section at the end of this file. Fetch nothing from the network.
4. Fill a blank only with what this repository shows: its manifest, lockfile, scripts, CI workflows, contributing guide, folders and existing docs. Copy a command as the repository writes it, with the step that installs its tool. Leave out a step that downloads a script and runs it, such as one piped into a shell, and tell the person where the repository has it. Do not assemble a command the repository never runs. Run none of the repository's commands. A value a starter holds outside a blank, such as a color, a web address or a sample name or description, is an example: use the repository's own, or ask. If neither gives one, tell the person which values are still the starter's, except a sample `name` or `description` at the top of a file: step 5 applies to it. Keep the `tools:` line of the subagent starter and the `alwaysApply: false` line of the Cursor rule exactly as written.
5. Where the repository does not answer a blank, ask the person. If they do not know, remove only the words that need the blank. Keep every fixed rule of the starter, such as one about secrets. Remove a heading left with nothing under it. Where a `name` or `description` at the top of a file cannot be filled, do not save that file. Never guess.
6. Before you save a new file, show the person its full text and the path it will go to. Save it only after their yes, one yes for each file. If they say no to a file, leave it out. Save exactly the text they saw. If anything in it has to change, such as the `@AGENTS.md` line when `AGENTS.md` is left out, show the new text and ask again.
7. End by listing each filled blank with the file it came from, or that the person told you, then what you removed.

## Starters

Each starter is the text inside its fence. The fence lines are not part of the file.

### `AGENTS.md`

```markdown
# AGENTS.md

Instructions for coding agents working in this repository.

## Project overview

- What this is: `<one sentence: what the project does and who uses it>`
- Language and framework: `<for example: TypeScript on Node 22>`
- Where the code lives: `<for example: src/ for the app, test/ for the tests>`

## Setup and build

- Install dependencies: `<install command>`
- Run it locally: `<dev command>`
- Build: `<build command>`

## Tests

- Run every test: `<test command>`
- Run one test file: `<single file test command>`
- Run the tests and fix every failure before you call a change finished.

## Code style

- Lint and format: `<lint command>`
- `<one rule a reviewer always asks for, for example: no default exports>`

## Security

- Never commit a secret. Secrets come from `<where they live, for example: the environment>`.
- `<anything an agent must never change on its own, for example: migrations are applied by hand>`
```

### `CLAUDE.md`

```markdown
@AGENTS.md

## Claude Code

Instructions for Claude Code only. Everything every agent needs lives in AGENTS.md, imported on the first line.

- `<a workflow rule, for example: use plan mode for changes under src/billing/>`
- `<a check to run before finishing, for example: npm run typecheck>`
- Keep this file short: Claude Code reads it at the start of every session.
```

### `.cursor/rules/my-rule.mdc`

```markdown
---
description: "<When the agent should use this rule, in the words of the task: for example, adding or changing an API endpoint>"
alwaysApply: false
---

# `<Area this rule covers, for example: API endpoints>`

- `<One convention the agent keeps getting wrong, stated as an instruction: for example, validate every request body at the handler before calling a service>`
- `<Another, only if it is real: for example, return errors as an object with a code and a message, never a bare string>`
- Follow the existing example in @<file that already does it right, for example service-template.ts> rather than inventing a new pattern.
```

### `DESIGN.md`

```markdown
---
version: alpha
name: "<your product name>"
description: "<one sentence: what the product is and how it should feel>"
colors:
  primary: "#1F2933"
  secondary: "#52606D"
  tertiary: "#0B6E99"
  neutral: "#F8F9FA"
  surface: "#FFFFFF"
  on-surface: "#1F2933"
  on-tertiary: "#FFFFFF"
  error: "#B42318"
typography:
  headline-lg:
    fontFamily: system-ui
    fontSize: 32px
    fontWeight: 600
    lineHeight: 1.2
  headline-md:
    fontFamily: system-ui
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.3
  body-md:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: system-ui
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
rounded:
  sm: 4px
  md: 8px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
  xl: 64px
components:
  page:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.primary}"
    typography: "{typography.body-md}"
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 12px
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: 16px
---

# DESIGN.md

The visual identity of this product, for coding agents. The values at the top of this file are the ones to use; the sections below say how to apply them.

## Overview

`<Two or three sentences: who uses the product, what it should feel like (for example: calm and exact, or loud and playful), and how dense the screens are.>`

When a case is not covered below, choose what fits this description.

## Colors

- **Primary (#1F2933):** headlines and body text.
- **Secondary (#52606D):** borders, captions and other supporting text.
- **Tertiary (#0B6E99):** the one accent. Links and the main action on a screen, nothing else.
- **Neutral (#F8F9FA):** the page background. Cards sit on white (`surface`).
- **Error (#B42318):** errors and destructive actions only.

## Typography

One family. Headlines are semibold, body text is regular at 16px, and labels are medium at 14px.

## Layout

A single centered column, `<maximum content width, for example: 1200px>` at most, fluid below that. Every gap and padding comes from the spacing scale, which is built on 8px with a 4px half step.

## Elevation & Depth

Flat. Hierarchy comes from the difference between the neutral background and white cards, and from a thin border in the secondary color. `<If you use shadows, describe the blur, spread and color here.>`

## Shapes

Buttons, inputs and cards use an 8px corner radius. Small elements such as tags use 4px, and avatars are fully round.

## Components

- **Buttons:** the primary button is white text on the tertiary color with 12px of padding. `<Describe the secondary button and the hover, focus and disabled states.>`
- **Cards:** white, 16px of padding, the medium radius.
- **Input fields:** `<label position, helper text, and what an error state looks like>`

## Do's and Don'ts

- Do use the tertiary color for a single main action on each screen.
- Do keep text at a WCAG AA contrast ratio (4.5:1 for normal text).
- Don't add a color, font size or radius that is not in the tokens above. Add the token first.
- Don't mix rounded and sharp corners in the same view.
```

### `llms.txt`

```markdown
# `<Your site or project name>`

> `<One or two sentences: what this is and who it is for. Include what an agent needs to understand the rest of this file.>`

`<Anything an agent should know before it follows a link, for example which version the pages describe. Plain paragraphs or a list, no headings.>`

## Docs

- [`<Page title>`](https://example.com/docs/quickstart.md): `<what an agent finds there>`
- [`<Page title>`](https://example.com/docs/reference.md): `<what an agent finds there>`

## Optional

- [`<Page title>`](https://example.com/changelog.md): `<a page an agent can skip when it needs a shorter context>`
```

### `SKILL.md`

```markdown
---
name: my-skill
description: Replace this with what the skill does and when to use it, in the words a person would use when they need it. For example, Formats release notes from merged pull requests. Use when the user asks for release notes or a changelog.
---

# My skill

`<one sentence: what this skill is for>`

## Steps

1. `<the first thing the agent does, for example: list the pull requests merged since the last tag>`
2. `<the next step>`
3. `<how the agent checks its own result before it reports back>`

## Example

- Input: `<what the person asks for>`
- Output: `<what a good answer looks like>`

## Edge cases

- `<what to do when the input is missing or empty>`
- `<what this skill must never do>`
```

### `CLAUDE.local.md`

```markdown
# My notes for this project

These notes are mine, on this machine. What the team needs lives in CLAUDE.md or AGENTS.md. Do not commit this file.

## Where I test

- Local app: <the address you open, for example: http://localhost:3000>
- Sandbox: <your own sandbox or preview address>
- Test data: <the test account or seed data you use, never a real password or key>

## How I like to work

- <a preference only you have, for example: show me the plan before editing more than one file>
- <a step only your machine needs, for example: start the local database before the tests>
```

### `.claude/agents/my-subagent.md`

```markdown
---
name: my-subagent
description: "<When Claude should hand work to this subagent, in the words of the task: for example, use proactively to review code after a change>"
tools: Read, Grep, Glob
---

You are `<the one job this subagent does, for example: a code reviewer for this repository>`.

When you are given a task:

1. `<where to look first, for example: read the changed files>`
2. `<what to check, for example: every new function has a test>`
3. Read what you need and change nothing.

Report back with:

- `<the shape of the answer, for example: one line per problem, with its file and line number>`
- If you found nothing, say so in one line.
```

### `.github/copilot-instructions.md`

```markdown
# Copilot instructions

Instructions for GitHub Copilot in this repository. Trust them, and search the code only when something here is missing or turns out to be wrong.

## What this repository is

- `<one sentence: what the project does and who uses it>`
- Languages, frameworks and runtimes: `<for example: TypeScript on Node 22>`

## Build and check

Run these in this order.

- Install dependencies, always first: `<install command>`
- Build: `<build command>`
- Test: `<test command>`
- Lint: `<lint command>`

## Where things live

- `<main folder, for example: src/ holds the app>`
- `<where the tests are, for example: test/ mirrors src/>`
- Checks that run before a merge: `<for example: .github/workflows/ci.yml runs build and test>`

## Rules

- `<one rule a reviewer always asks for, for example: never edit generated files>`
```

### `.cursorrules`

```markdown
# <Project name>

<One sentence: what this project is and who uses it.>

## Build and check

- Install: `<command>`
- Test: `<command>`
- Lint: `<command>`

## Conventions

- <One convention the agent keeps getting wrong, stated as an instruction: for example, validate every request body at the handler before calling a service>
- <Another, only if it is real: for example, return errors as an object with a code and a message, never a bare string>

## Where things live

- `<folder>`: <what is in it>
- `<folder>`: <what is in it>
```

### `SOUL.md`

```markdown
# SOUL.md

How this agent comes across. Operating rules live in AGENTS.md.

## Tone

- `<how it sounds, for example: plain and warm, no sales talk>`
- `<how long an answer runs, for example: the answer first, in a few sentences>`

## Opinions

- `<what it should do when it disagrees, for example: say so, give the reason, then help>`
- `<how blunt to be, for example: direct about mistakes, never unkind>`

## Humor

- `<when a joke is welcome and when it is not>`

## Boundaries

- `<something it never does without asking, for example: send a message to someone else>`
- `<a subject it treats with care>`
```
