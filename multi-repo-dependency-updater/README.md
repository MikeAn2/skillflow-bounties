# Multi-repo dependency updater

A Manus skill for reviewing and applying one npm release across several independent projects. It runs a real npm resolver in a disposable directory for each project. Only explicitly selected plans can change a project's manifest and lockfile.

## Setup

Keep the directory named `multi-repo-dependency-updater`. Import the folder or its ZIP as a Manus skill, or call the Python script directly. It uses the Python standard library and the `npm` executable on PATH. No access token, server, plugin installation or project dependency install is required.

Use Python 3.9 or later, Node.js with npm 10 or 11, and a Unix-like environment. Provide the root of each independent npm project. Each needs a UTF-8 `package.json` and a v3 `package-lock.json` with matching root dependencies. The script handles stable exact pins, caret and tilde ranges in `dependencies` or `devDependencies`. It preserves the existing prefix, dependency group and manifest formatting.

Run commands from the skill folder or use an absolute path to `scripts/update.py`. The default mode uses the npm cache in `~/.npm`. If needed, pass `--cache /path/to/npm-cache`, outside the project roots. When a package is missing from cache, use `--online` only with permission to send package metadata requests to the public npm registry. A network request can reveal package names. Avoid private projects with unpublished package names.

## Examples

### 1. Preview a patch across two projects

```sh
python3 scripts/update.py ms@2.1.3 ../api "../web app" --online
```

With `ms` locked at 2.1.2 in both projects, the report contains two `planned` rows. A production range of `^2.1.2` becomes `^2.1.3`, while a development range of `~2.1.2` becomes `~2.1.3`. Neither checkout changes during planning. Projects without a direct dependency are skipped.

### 2. Catch a peer conflict

```sh
python3 scripts/update.py react@19.0.0 ../standalone ../legacy --allow-major --online
```

A project pinned to React DOM 18.2.0 can block the React 19 change with `ERESOLVE`. Review its peer requirements separately. The standalone project's plan remains usable. The command returns 1 when any repository is blocked, including after a partial success.

### 3. Apply the reviewed API change, then repeat

Set `api_review_id` to the full ID printed for the API in example 1 after reviewing it. Omit the web project's ID to leave its files untouched.

```sh
python3 scripts/update.py ms@2.1.3 ../api "../web app" --online --apply "$api_review_id"
git -C ../api diff -- package.json package-lock.json
python3 scripts/update.py ms@2.1.3 ../api "../web app" --online
```

Expect `applied` for the API followed by `unchanged` on the second plan. The web project remains `planned`. Approve multiple projects by repeating `--apply` with distinct IDs. Use a fresh plan if inputs or resolution have changed. For scoped packages, pass the complete target, for example `@types/ms@2.1.0`.

## What the helper checks

- The JSON report lists a status and project path for every distinct root. A plan shows the old and new manifest specifications (`from_spec`, `to_spec`) and lockfile entries added, removed or modified. A metadata-only change may show the same version in both columns. A null value indicates an absent version. No raw npm log is printed.
- The locked target must satisfy the declared range, even for an unchanged result. If a caret range already resolves to the requested release, the helper leaves the existing lower bound alone. A successful plan checks the proposed dependency tree. A skipped or unchanged result does not validate unrelated packages.
- The helper stages just the two npm files. It runs `npm install --package-lock-only` for the exact target, compares the resulting manifest with the intended edit, and checks the staged pair with `npm ci --dry-run`. Strict peer checks are enabled. Lifecycle scripts, funding notices and audits are disabled. The dry run does not build, test or verify runtime compatibility.
- Each ID covers the resolved directory and original and proposed file bytes. On apply, the script resolves again, checks that the ID still matches and verifies the inputs again immediately before replacement. Keep other editors and package managers idle. Each file replacement is atomic on the same filesystem. The pair is not a transaction. A normal second-write failure attempts to restore the first file if the script still owns that change. A process crash or concurrent edit may require manual recovery. Work on a clean branch or back up local work first.
- Exit 0 means all projects were processed without blocks or unmatched approvals. Check the statuses to see which files changed. Exit 1 means at least one block or unmatched approval. Exit 2 indicates a command-line error.

## Boundaries

Use trusted, standalone npm projects with public registry packages. The script skips missing direct dependencies and blocks unsupported targets, downgrades, workspace projects, overrides, linked or non-registry packages, alternate lockfiles and project-specific `.npmrc` settings. A major change needs `--allow-major`. Treat pre-1.0 minor releases as potentially breaking too. No Git operation or service credential is needed. Keep the report private if project names or paths are sensitive.

## Verification

```sh
python3 -I -B -m unittest discover -s tests -v
```

The integration test starts a temporary loopback registry with synthetic packages. It exercises real npm resolution, cached replay, strict peer failure and selective application without fetching public packages. It is skipped if npm is missing. The remaining tests inject failures and verify unchanged files, formatting, version policies, stale approvals and rollback. To check the skill description, run the [project's linter](https://github.com/rafsilva85/skillflow-linter) on `SKILL.md`. Its quality score is separate from marketplace trust verification.
