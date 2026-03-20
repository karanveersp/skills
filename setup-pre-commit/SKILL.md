---
name: setup-pre-commit
description: Set up Husky pre-commit hooks with lint-staged (Prettier), type checking, and tests in the current repo. Use when user wants to add pre-commit hooks, set up Husky, configure lint-staged, or add commit-time formatting/typechecking/testing.
---

# Setup Pre-Commit Hooks for F#

## What This Sets Up

- **Husky.Net** pre-commit hook framework (or DotNet.Husky)
- **Fantomas** code formatter for F# (idiomatic formatting)
- **dotnet format** for C#/other project files
- **dotnet build** for type checking
- **dotnet test** execution

## Steps

### 1. Install Husky.Net

```bash
dotnet tool install husky --global
```

Or if you prefer project-local tools:

```bash
dotnet tool install husky --local
```

### 2. Initialize Husky

```bash
husky install
```

This creates `.husky/` directory and sets up git hooks integration.

### 3. Create `.husky/pre-commit`

For a typical F# project with formatting and tests:

```bash
#!/bin/sh

dotnet fantomas . --check
dotnet build
dotnet test
```

Make executable:

```bash
chmod +x .husky/pre-commit
```

### 4. Install Fantomas (if not already)

Add to your project file or install globally:

```bash
dotnet add [YourProject].fsproj -p Fantomas --version 5.0.0
```

Or globally:

```bash
dotnet tool install fantomas --global
```

### 5. Create Fantomas config `.fantomasignore` (optional)

Exclude files/directories from formatting:

```
bin
obj
packages
```

### 6. Create `.editorconfig` (if missing)

For F# formatting standards:

```ini
[*.fs]
indent_style = space
indent_size = 4
max_line_length = 88

[*.fsi]
indent_style = space
indent_size = 4

[*.fsx]
indent_style = space
indent_size = 4
```

### 7. Verify

- [ ] `.husky/` directory exists
- [ ] `.husky/pre-commit` is executable
- [ ] `husky` is installed (local or global)
- [ ] `fantomas` is available
- [ ] Run `dotnet fantomas --help` to verify
- [ ] Run `dotnet build && dotnet test` to verify build and tests work
- [ ] Test the hook: commit a file with formatting issues, should be rejected

### 8. Commit

Stage all changed/created files and commit with message:

```bash
git add .
git commit -m "Add pre-commit hooks (husky + fantomas + dotnet build/test)"
```

This will run through the new pre-commit hooks — a good smoke test that everything works.

## Notes

- Husky.Net works with both .NET Framework and modern .NET
- Fantomas is the idiomatic F# formatter; respects EditorConfig standards
- `--check` flag validates formatting without modifying files
- Include both `dotnet build` (type checking) and `dotnet test` for confidence
- For larger projects, consider separate stricter formatting in CI
