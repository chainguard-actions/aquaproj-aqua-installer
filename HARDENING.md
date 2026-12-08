<!-- markdownlint-disable -->

# Hardening Report: aquaproj--aqua-installer/v4.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **aquaproj--aqua-installer/v4.2.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Three composite steps write a path built from the inherited process env var AQUA_ROOT_DIR straight to $GITHUB_PATH. The calling workflow sets AQUA_ROOT_DIR, and nothing strips newlines first (no printf '%s' ... | tr -d '\n\r'). A value with embedded newlines would add any directories it likes to PATH. Affected lines: (1) line 61 `echo "${AQUA_ROOT_DIR:-${XDG_DATA_HOME:-$HOME/.local/share}/aquaproj-aqua}/bin" >> $GITHUB_PATH` (non-Windows; XDG_DATA_HOME is also inherited); (2) line 67 `echo "${AQUA_ROOT_DIR:-$HOME/AppData/Local/aquaproj-aqua}/bin" >> $GITHUB_PATH` (Windows, bash); (3) line 73, the pwsh step that writes $env:AQUA_ROOT_DIR to $env:GITHUB_PATH via Out-File.

Locations:

- `action.yaml:61`
- `action.yaml:67`
- `action.yaml:73`

### script-injection (severity: high)

Rule (b) violation in the 'aqua i' step. The line `aqua i $OPTS -- "${pkgs[@]}"` expands OPTS (from inputs.aqua_opts) without quotes. That line is not an array assignment, so the SC2086/SC2206 exemption does not apply. Also, `pkgs+=($line)` (line 131) expands $line, which comes from inputs.packages, without quotes and without a shellcheck disable directive, so it does not qualify for the exemption either.

Locations:

- `action.yaml:136`
- `action.yaml:131`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection

**Notes:**

Fixed both findings in action.yaml.

1. github-env-injection: all three steps that add aqua's bin directory to PATH now remove CR and LF before writing to $GITHUB_PATH. The two bash steps build the path into a variable, run it through printf '%s' | tr -d '\n\r', and write it to a quoted "$GITHUB_PATH". The pwsh step works out the same path as before, removes CR/LF with -replace "[`r`n]", "" and then uses Out-File as upstream did. The defaults and fallback logic are unchanged, including upstream's quirk where the pwsh step writes $env:AQUA_ROOT_DIR without '/bin' on the end.

2. script-injection: the 'aqua i' step no longer expands $OPTS unquoted on the command line. It now splits OPTS into an array with an unquoted assignment and passes that as "${opts[@]}". Because the step already runs set -f, this splits on whitespace exactly as upstream did and does no globbing. pkgs+=($line) keeps upstream's whitespace split but now has a shellcheck disable=SC2206 directive. Neither form runs anything inside the value.

Nothing was run to test these changes.

