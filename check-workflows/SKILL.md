---
name: check-workflows
description: Check GitHub Actions workflow runs for failures and fix errors. Use when a push, pull request, or any GitHub action triggers a workflow, or when the user wants to check CI status.
argument-hint: "[run-id or branch-name]"
allowed-tools: Bash(gh *), Bash(git *), Read, Edit, Glob, Grep, Write
---

# Check and Fix GitHub Actions Workflow Errors

Discover all GitHub Actions workflows in the current repo, check for failed runs, diagnose errors, and fix them.

## Step 1: Discover Workflows

Find and read all workflow files:

```bash
find .github/workflows -name '*.yml' -o -name '*.yaml' 2>/dev/null
```

If no `.github/workflows/` directory exists, inform the user and stop.

Read each workflow file to understand triggers, jobs, steps, and dependencies.

## Step 2: Check Recent Workflow Runs

If `$ARGUMENTS` is provided, use it to filter (e.g. a specific run ID or branch name).

List recent workflow runs and identify failures:

```bash
gh run list --limit 20 --json databaseId,name,status,conclusion,event,headBranch,createdAt
```

Focus on runs with `conclusion: "failure"` or `conclusion: "startup_failure"`.

If all runs are passing, report success and stop.

## Step 3: Diagnose Failed Runs

For each failed run:

1. Get run details:
```bash
gh run view <run-id> --json jobs
```

2. Get failed job logs:
```bash
gh run view <run-id> --log-failed
```

3. Categorize the error:
   - **Workflow syntax errors**: Invalid YAML, wrong action versions, missing inputs
   - **Build/compile errors**: Missing dependencies, code syntax errors, version mismatches
   - **Test failures**: Failing assertions, timeouts
   - **Permission errors**: Missing secrets, insufficient token permissions
   - **Environment issues**: Wrong OS, missing tools, Docker errors
   - **Dependency issues**: Package resolution failures, lockfile conflicts

## Step 4: Fix the Issues

Based on diagnosis:

1. **Workflow file errors** (`.github/workflows/*.yml`): Fix YAML syntax, action versions, or configuration.
2. **Source code errors**: Read the relevant files, fix compilation/test/lint errors. Make minimal, targeted fixes.
3. **Dependency/environment errors**: Update the workflow to install correct dependencies or fix version pins.

Never modify secrets or tokens directly — only document what's needed and ask the user.

## Step 5: Summary

After making fixes, provide:
- Which workflow runs failed and why
- What files were modified and what changes were made
- Command to re-run: `gh run rerun <run-id>`
