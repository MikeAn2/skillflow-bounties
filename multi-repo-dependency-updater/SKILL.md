---
name: multi-repo-dependency-updater
description: Plan and apply a pinned public npm dependency update across multiple independent projects. Use when a user wants a reviewable, per-repository change to package.json and package-lock.json, including peer-conflict checks and repeat runs.
---

# Multi-repo dependency updater

## Overview

Use this Manus skill to move one direct npm dependency to an explicit stable release across a list of project roots. Each repository gets its own plan. A failed peer check in one project leaves the others available for review.

## Instructions

1. Establish the exact package, version and project roots from the request. Ask for missing targets. Never infer authorization to change adjacent checkouts. Read the project’s contribution instructions before editing.
2. Locate `scripts/update.py` relative to this file. Pass each directory as one argument. Run a plan first. It reads npm's cache by default. Add `--online` only when allowed to contact the public npm registry. Use `--allow-major` only for an explicitly requested major release.
3. Show the user the current and proposed versions, any additions or removals in `lock_changes`, and all blocked or skipped projects. The review ID binds the project path and before/after bytes. It does not grant permission. Keep the output local unless the user requests sharing.
4. For each change the user authorized, pass its full `review_id` using `--apply`. Repeat the flag for multiple approvals. Keep the same inputs and flags. If a receipt no longer matches, present the fresh plan before applying it. Do not weaken peer resolution to get a green result.
5. Check the diff and re-run the plan. Expect `unchanged` on updated projects. Run the project's normal tests only if appropriate and authorized. Report any remaining conflicts, failed checks or untested behavior. This helper does not commit, push or publish.

## Examples

Assume `updater` points to the bundled Python script.

```sh
python3 "$updater" ms@2.1.3 ./api "./web app"
python3 "$updater" react@19.0.0 ./client ./legacy --allow-major
python3 "$updater" ms@2.1.3 ./api "./web app" --apply "$reviewed_id"
```

The first command previews a patch. The second checks a major change and surfaces peer conflicts. The third applies one reviewed change. Run the first command again to verify the updated project.

## Scope

Requires a Unix shell, Python 3.9+, Node.js and npm with lockfile version 3. Supports exact, caret and tilde specifications in production and development dependencies. See [the README](README.md) for setup, status codes, safety limitations and runnable tests.
