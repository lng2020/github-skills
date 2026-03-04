---
name: clean-docs
description: Clean up and rewrite legacy markdown documentation to match the actual codebase. Use when the user mentions outdated docs, stale documentation, doc cleanup, syncing docs with code, updating READMEs, or when docs reference APIs/features/configs that no longer exist. Also trigger when the user says things like "docs are wrong", "README is outdated", "update the docs", "documentation doesn't match the code", or asks to audit documentation accuracy.
allowed-tools: Read, Edit, Write, Glob, Grep, Bash(wc *), Bash(ls *)
---

# Clean Up Legacy Documentation

Rewrite markdown documentation so it accurately reflects the current codebase. The goal is documentation that a new developer could trust — no references to deleted functions, renamed configs, removed features, or outdated workflows.

## Step 1: Discover All Markdown Documentation

Find every markdown file in the repo:

```
Glob: **/*.md
```

Also check for common doc locations:
- `README.md` at repo root
- `docs/` or `documentation/` directories
- `CONTRIBUTING.md`, `CHANGELOG.md`, `ARCHITECTURE.md`
- Any `.md` files co-located with source code

Read each markdown file. For large repos with many docs, prioritize by likely staleness: READMEs first, then docs/ folder, then scattered files.

## Step 2: Understand the Actual Codebase

Before touching any docs, build a mental model of the current codebase:

1. **Project structure**: What directories exist? What's the main language/framework?
2. **Entry points**: Where does the code start? (main files, index files, app entrypoints)
3. **Public API / exports**: What functions, classes, or endpoints are actually exposed?
4. **Configuration**: What config files exist? What environment variables are used?
5. **Dependencies**: Check package.json, requirements.txt, go.mod, Cargo.toml, etc.
6. **Build & run**: How is the project built? What scripts/commands are available?
7. **Tests**: What test framework is used? How are tests run?

Use Glob and Grep to explore. Read key source files. The point is to know what the code *actually does* before judging what the docs *say* it does.

## Step 3: Identify Discrepancies

For each documentation file, compare what the docs claim against what the code actually does. Look for these common issues:

- **Dead references**: Functions, classes, files, or CLI commands mentioned in docs that no longer exist in the codebase
- **Wrong API signatures**: Parameter names, types, or return values that have changed
- **Outdated installation/setup steps**: Dependencies that were removed or replaced, build commands that changed
- **Phantom features**: Documentation for features that were removed or never implemented
- **Renamed things**: Files, directories, configs, or environment variables that were renamed
- **Stale examples**: Code snippets that wouldn't compile or run against the current codebase
- **Wrong architecture descriptions**: Component diagrams or descriptions that don't match the current structure

For each discrepancy found, verify by searching the codebase — don't assume something is gone just because you haven't seen it yet.

## Step 4: Rewrite the Documentation

Rewrite each outdated doc file to accurately reflect the codebase. Follow these principles:

- **Accuracy over completeness**: It's better to document less but be correct than to document everything and be wrong. If you're unsure about something, leave it out or mark it clearly.
- **Preserve structure and tone**: Keep the original document's organizational style and voice. If the README was casual, keep it casual. If docs were structured with headers, maintain that structure. The user chose that style for a reason.
- **Don't add what wasn't there**: Only document things the original docs were trying to document. If the old README covered installation and usage but not architecture, don't add an architecture section — just fix installation and usage.
- **Keep code examples runnable**: Every code snippet should work against the current codebase. If you include a command, make sure it's a real command. If you show an import, make sure that module exists.
- **Remove rather than fabricate**: If a documented feature no longer exists and there's no replacement, remove that section. Don't invent a replacement.

## Step 5: Report Changes

After rewriting, provide a summary:

- Which files were updated
- What major discrepancies were found (briefly)
- Any sections that were removed because the underlying feature no longer exists
- Any areas where you weren't confident and left the docs as-is

If some docs reference external systems or processes you can't verify from code alone (deployment procedures, third-party service configs), flag these for the user to review manually rather than guessing.
