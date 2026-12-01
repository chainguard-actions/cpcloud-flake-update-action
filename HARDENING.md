<!-- markdownlint-disable -->

# Hardening Report: cpcloud--flake-update-action/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cpcloud--flake-update-action/v2.0.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the step 'Update ${{ inputs.dependency }}' puts an expression straight into the shell command: `run: nix flake update ${{ inputs.dependency }}`. The value of inputs.dependency is pasted into the script before bash runs it, so shell metacharacters in that value become commands. Fix: pass it through env (DEPENDENCY: ${{ inputs.dependency }}) and use it double-quoted: nix flake update "$DEPENDENCY".

Locations:

- `action.yml:52`

### unpinned-uses (severity: high)

Five uses: references in the composite steps point to a mutable tag instead of a full commit SHA: cpcloud/flake-dep-info-action@v2.0.10 (lines 46 and 56), cpcloud/compare-commits-action@v5.0.28 (line 61), peter-evans/create-pull-request@v5 (line 75) and peter-evans/enable-pull-request-automerge@v3 (line 89).

Locations:

- `action.yml:46`
- `action.yml:56`
- `action.yml:61`
- `action.yml:75`
- `action.yml:89`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.dependency }}" appears directly in run: block of step "Update ${{ inputs.dependency }}"; move to env: map

Locations:

- `action.yml:53`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, unpinned-uses

**Notes:**

Moved inputs.dependency into the env: block as DEPENDENCY, and the update step now runs nix flake update "$DEPENDENCY". Pinned all 5 uses: references to full commit SHAs found with lookup_action_sha, keeping the tag as a comment: flake-dep-info-action v2.0.10 (both uses), compare-commits-action v5.0.28, create-pull-request v5 and enable-pull-request-automerge v3. Nothing has been run or tested. Upstream left the input unquoted, so it was split on spaces. Quoting it means only one dependency name works, which fits its description ("The flake dependency to update").

