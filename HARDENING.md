<!-- markdownlint-disable -->

# Hardening Report: cpcloud--flake-update-action/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cpcloud--flake-update-action/v2.0.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the step 'Update ${{ inputs.dependency }}' puts an expression straight into a run: command: `run: nix flake update ${{ inputs.dependency }}`. Anyone who controls the input can inject shell commands. Fix: set env DEPENDENCY: ${{ inputs.dependency }} and run `nix flake update "$DEPENDENCY"`.

Locations:

- `action.yml:52`

### unpinned-uses (severity: high)

These uses: refs are tags, not full commit SHAs: cpcloud/flake-dep-info-action@v2.0.10 (lines 46 and 56), cpcloud/compare-commits-action@v5.0.28 (line 61), peter-evans/create-pull-request@v5 (line 74), peter-evans/enable-pull-request-automerge@v3 (line 89).

Locations:

- `action.yml:46`
- `action.yml:56`
- `action.yml:61`
- `action.yml:74`
- `action.yml:89`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.dependency }}" appears directly in run: block of step "Update ${{ inputs.dependency }}"; move to env: map

Locations:

- `action.yml:53`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index c5036a5..74dd5c4 100644
--- a/action.yml
+++ b/action.yml
@@ -41,24 +41,26 @@ inputs:
 runs:
   using: composite
   steps:
     - name: Get current commit
       id: get_current_commit
       uses: cpcloud/flake-dep-info-action@v2.0.10
       with:
         input: ${{ inputs.dependency }}
 
     - name: Update ${{ inputs.dependency }}
       shell: bash
-      run: nix flake update ${{ inputs.dependency }}
+      env:
+        DEPENDENCY: ${{ inputs.dependency }}
+      run: nix flake update "$DEPENDENCY"
 
     - name: Get new commit
       id: get_new_commit
       uses: cpcloud/flake-dep-info-action@v2.0.10
       with:
         input: ${{ inputs.dependency }}
 
     - name: Get commit details for ${{ inputs.dependency }} changes
       uses: cpcloud/compare-commits-action@v5.0.28
       id: compare_commits
       if: ${{ steps.get_current_commit.outputs.rev != steps.get_new_commit.outputs.rev }}
       with:

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, unpinned-uses, prior-fix

**Notes:**

Moved inputs.dependency into the step's env (DEPENDENCY) and run `nix flake update "$DEPENDENCY"`, re-applying the previous harden. Pinned all five uses: refs to full commit SHAs, keeping the tag as a comment: flake-dep-info-action v2.0.10 (2x), compare-commits-action v5.0.28, create-pull-request v5, enable-pull-request-automerge v3.

