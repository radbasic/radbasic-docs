# CLAUDE.md — RAD Basic Documentation

This file provides context and instructions for Claude Code when working in this repository.
Read this file before making any changes to the documentation.

---

## Project Overview

**RAD Basic** is a modern BASIC compiler compatible with VB6. This repository contains
the official documentation published at https://docs.radbasic.dev.

The documentation is built with **MkDocs + Material for MkDocs** and deployed automatically
to GitHub Pages on every push to `main`.

---

## Repository Structure

```
rad-basic-docs/
├── CLAUDE.md                   ← this file
├── mkdocs.yml                  ← site configuration and navigation
├── docs/
│   ├── index.md                ← homepage
│   ├── getting-started/        ← installation, quick start, IDE setup
│   ├── tutorials/              ← step-by-step learning guides
│   ├── language-reference/     ← language syntax, statements and concepts. Each statement must be in a separate page.
│   ├── resources/              ← other documentation: release notes, system requeriments and compatibility matrix with Visual Basic 6
│   ├── support/                ← support for known errors and issues
```

When creating a new page, always add it to the `nav` section in `mkdocs.yml`.

---

## Primary Tasks

Claude Code is expected to help with three types of tasks in this repository:

1. **Generate language reference pages** — creating or completing pages in `docs/commands/`
2. **Update existing documentation** — correcting, expanding, or restructuring existing pages
3. **Translate or review content** — improving language quality or translating pages to English

---

## Language and Tone

- All documentation is written in **English**
- Tone is technical but approachable — assume the reader knows BASIC but may not know RAD Basic specifically
- Use active voice and present tense
- Avoid marketing language — describe what things do, not how great they are
- VB6 compatibility notes are welcome and useful for readers migrating from VB6

---

## Code Examples

- Examples must be **short and concise** — show the minimum code needed to illustrate the point
- Every example must be valid RAD Basic syntax
- Always use the `basic` language identifier in fenced code blocks:

````markdown
```basic
Dim s As String
s = Left("Hello World", 5)
Print s   ' Output: Hello
```
````

- Include a comment showing the output when the result is not obvious
- Do not use placeholder variable names like `foo` or `bar` — use meaningful names

---

## Command Reference Page Format

Every page in `docs/language-reference/` must follow this exact structure:

```markdown
# Category Name

Brief one-sentence description of this category.

---

## FunctionName

Short description of what the function does.

**Syntax**

```basic
FunctionName(parameter1, parameter2)
```

**Parameters**

| Parameter | Type | Description |
|---|---|---|
| parameter1 | String | Description of parameter1 |
| parameter2 | Integer | Description of parameter2 |

**Return Value**

Type and description of the return value.

**Example**

```basic
Dim result As String
result = FunctionName("example", 1)
Print result   ' Output: ...
```

---
```

Repeat the `## FunctionName` block for each function in the category.
Always include the `---` separator between functions.

---

## Updating Existing Pages

- Preserve the existing structure and heading hierarchy
- Do not change the filename or the title of the page unless explicitly asked
- When adding new functions to a command page, insert them in alphabetical order
- When correcting content, make the minimal change necessary — do not rewrite sections that are not broken

---

## Translation and Review Guidelines

- When translating, preserve all code examples exactly — do not translate code
- When reviewing, flag sentences that are ambiguous or technically inaccurate with a `<!-- REVIEW: reason -->` comment
- Do not change technical terminology without confirming it matches RAD Basic's own naming

---

## MkDocs-Specific Notes

- Use MkDocs Material admonition syntax for notes and warnings:

```markdown
!!! note
    This is a note.

!!! warning
    This is a warning.
```

- Internal links must use relative paths: `[Quick Start](../getting-started/quick-start.md)`
- Images go in `docs/assets/` and are referenced as `![alt text](../assets/image.png)`
- Do not modify `mkdocs.yml` theme settings unless explicitly asked

---

## What NOT to Do

- Do not create files outside the `docs/` folder
- Do not modify `.github/workflows/deploy.yml`
- Do not add dependencies to the project without asking first
- Do not invent RAD Basic syntax — if unsure whether something is valid, leave a `<!-- TODO: verify -->` comment
