---
name: scaffold-exercises
description: Create exercise directory structures with sections, problems, solutions, and explainers that pass linting. Use when user wants to scaffold exercises, create exercise stubs, or set up a new course section.
---

# Scaffold Exercises for F#

Create exercise directory structures with problem, solution, and explainer variants, organized with F# files.

## Directory naming

- **Sections**: `XX-section-name/` inside `exercises/` (e.g., `01-functional-fundamentals`)
- **Exercises**: `XX.YY-exercise-name/` inside a section (e.g., `01.03-pattern-matching`)
- Section number = `XX`, exercise number = `XX.YY`
- Names are dash-case (lowercase, hyphens)

## Exercise variants

Each exercise needs at least one of these subfolders:

- `problem/` - student workspace with TODOs
- `solution/` - reference implementation
- `explainer/` - conceptual material, no TODOs

When stubbing, default to `explainer/` unless the plan specifies otherwise.

## Required files

Each subfolder (`problem/`, `solution/`, `explainer/`) needs a `readme.md` that:

- Is **not empty** (must have real content, even a single title line works)
- Has no broken links

For F# exercises, include a main script file:

- `.fsx` (F# script file, recommended for interactive exercises)
- `.fs` (F# compiled file, for project-based exercises)

When stubbing, create a minimal readme with a title and a description:

```md
# Exercise Title

Description here
```

Pair each readme with an `.fsx` or `.fs` file (>1 line of code).

## Workflow

1. **Parse the plan** - extract section names, exercise names, and variant types
2. **Create directories** - `mkdir -p` for each path
3. **Create stub readmes** - one `readme.md` per variant folder with a title
4. **Create stub scripts** - one `.fsx` or `.fs` per variant folder
5. **Validate** - ensure structure is consistent

## Validation rules

- Each exercise has subfolders (`problem/`, `solution/`, or `explainer/`)
- At least one of `problem/`, `solution/`, or `explainer/` exists per exercise
- `readme.md` exists and is non-empty in each subfolder
- `.fsx` or `.fs` file exists and is non-empty in each subfolder
- No broken links in readmes
- Files follow F# naming conventions (lowercase with hyphens in directory names)

## Moving/renaming exercises

When renumbering or moving exercises:

1. Use `git mv` (not `mv`) to rename directories - preserves git history
2. Update the numeric prefix to maintain order
3. Validate structure after moves

Example:

```bash
git mv exercises/01-fundamentals/01.03-recursion exercises/01-fundamentals/01.04-recursion
```

## Example: stubbing from a plan

Given a plan like:

```
Section 02: List Processing
- 02.01 Introduction to Lists
- 02.02 Mapping and Filtering (explainer + problem + solution)
- 02.03 Folding Lists
```

Create:

```bash
mkdir -p exercises/02-list-processing/02.01-introduction-to-lists/explainer
mkdir -p exercises/02-list-processing/02.02-mapping-and-filtering/{explainer,problem,solution}
mkdir -p exercises/02-list-processing/02.03-folding-lists/explainer
```

Then create readme and script stubs:

```
exercises/02-list-processing/02.01-introduction-to-lists/explainer/readme.md -> "# Introduction to Lists"
exercises/02-list-processing/02.01-introduction-to-lists/explainer/example.fsx -> "// List introduction example"

exercises/02-list-processing/02.02-mapping-and-filtering/explainer/readme.md -> "# Mapping and Filtering"
exercises/02-list-processing/02.02-mapping-and-filtering/explainer/example.fsx -> "// Mapping and filtering examples"

exercises/02-list-processing/02.02-mapping-and-filtering/problem/readme.md -> "# Map and Filter Problem"
exercises/02-list-processing/02.02-mapping-and-filtering/problem/exercises.fsx -> "// TODO: implement the filtering function"

exercises/02-list-processing/02.02-mapping-and-filtering/solution/readme.md -> "# Map and Filter Solution"
exercises/02-list-processing/02.02-mapping-and-filtering/solution/exercises.fsx -> "let filter predicate list = // ..."

exercises/02-list-processing/02.03-folding-lists/explainer/readme.md -> "# Folding Lists"
exercises/02-list-processing/02.03-folding-lists/explainer/example.fsx -> "// Fold examples"
```
