<!-- markdownlint-disable -->

# Hardening Report: cpcloud--flake-update-action/v1.0.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cpcloud--flake-update-action/v1.0.2** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Update ${{ inputs.dependency }}' step puts an input expression straight into the shell command: `run: nix flake lock --update-input ${{ inputs.dependency }}`. The input value goes into the script before bash runs, so shell metacharacters in it would run as commands. Fix: pass the input through env (e.g. DEPENDENCY: ${{ inputs.dependency }}) and use it double-quoted: `nix flake lock --update-input "$DEPENDENCY"`.

Locations:

- `action.yml:52`

### unpinned-uses (severity: high)

These composite steps reference actions by tag instead of a full 40-character commit SHA: `uses: cpcloud/flake-dep-info-action@v1.1.0` (lines 46 and 56), `uses: cpcloud/compare-commits-action@v5.0.10` (line 61), `uses: peter-evans/create-pull-request@v3` (line 74), `uses: peter-evans/enable-pull-request-automerge@v1` (line 87).

Locations:

- `action.yml:46`
- `action.yml:56`
- `action.yml:61`
- `action.yml:74`
- `action.yml:87`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.dependency }}" appears directly in run: block of step "Update ${{ inputs.dependency }}"; move to env: map

Locations:

- `action.yml:53`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, unpinned-uses

**Notes:**

I moved inputs.dependency out of the shell command in the 'Update' step. It now goes in through the step's env: block as DEPENDENCY, and the command uses it double-quoted: nix flake lock --update-input "$DEPENDENCY". I also pinned all five uses: references to full commit SHAs found with lookup_action_sha, keeping the original tag as a comment: flake-dep-info-action v1.1.0 (both places), compare-commits-action v5.0.10, create-pull-request v3 and enable-pull-request-automerge v1. Nothing has been run or tested.

