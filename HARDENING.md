<!-- markdownlint-disable -->

# Hardening Report: aquaproj--aqua-installer/v4.2.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **aquaproj--aqua-installer/v4.2.1** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The non-Windows bash step writes the inherited, workflow-controlled env var AQUA_ROOT_DIR to $GITHUB_PATH without the newline strip: `echo "${AQUA_ROOT_DIR:-...}/bin" >> $GITHUB_PATH`. If the value contains a newline, extra PATH entries get added. Strip it first with printf '%s' "$AQUA_ROOT_DIR" | tr -d '\n\r' before writing.

Locations:

- `action.yaml:59`

### github-env-injection (severity: high)

The Windows bash step writes the inherited env var AQUA_ROOT_DIR to $GITHUB_PATH without the newline strip: `echo "${AQUA_ROOT_DIR:-$HOME/AppData/Local/aquaproj-aqua}/bin" >> $GITHUB_PATH`.

Locations:

- `action.yaml:65`

### github-env-injection (severity: high)

The pwsh step writes the inherited $env:AQUA_ROOT_DIR to $env:GITHUB_PATH (Out-File -Append) without removing newline characters, so a multi-line value adds extra PATH entries.

Locations:

- `action.yaml:71`

### script-injection (severity: high)

Rule (b): workflow-controlled data is expanded without quotes in the install step. The array assignment `pkgs+=($line)` (from inputs.packages via PKGS) has no '# shellcheck disable=SC2086/SC2206' directive on its line or the line above, so the exemption does not apply. `aqua i $OPTS -- "${pkgs[@]}"` expands OPTS (from inputs.aqua_opts) without quotes.

Locations:

- `action.yaml:129`
- `action.yaml:134`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection

**Notes:**

All findings are fixed in action.yaml. I haven't run the action to test the changes.

- **GITHUB_PATH writes (3 steps):** each step now builds the path into a variable, removes newline and carriage-return characters, and only then appends it. The two bash steps use `printf '%s' ... | tr -d '\n\r'` and write to a quoted "$GITHUB_PATH". The pwsh step uses `-replace "[`r`n]", ""`. The logic that picks the directory is unchanged, including the pwsh step's existing behaviour of not adding `/bin` when AQUA_ROOT_DIR is set.
- **Install step:** `pkgs+=($line)` now has a `# shellcheck disable=SC2206` line above it. The unquoted `$OPTS` is replaced by `opts=($OPTS)` (with the same directive) and `aqua i "${opts[@]}" -- "${pkgs[@]}"`. The step keeps `set -f`, so this splits on whitespace exactly as upstream did, with no globbing and no evaluation. An empty OPTS still adds no argument.

