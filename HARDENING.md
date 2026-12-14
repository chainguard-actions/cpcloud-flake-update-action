<!-- markdownlint-disable -->

# Hardening Report: cpcloud--flake-update-action/v2.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cpcloud--flake-update-action/v2.0.1** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Update ${{ inputs.dependency }}' step puts an expression straight into a run: script: `run: nix flake lock --update-input ${{ inputs.dependency }}`. A malicious dependency value could inject shell commands. Fix: pass the input through env (DEPENDENCY: ${{ inputs.dependency }}) and use the quoted "$DEPENDENCY" in the script.

Locations:

- `action.yml:51`

### unpinned-uses (severity: high)

Composite steps use tag refs instead of full commit SHAs: cpcloud/flake-dep-info-action@v2.0.11 (twice, lines 45 and 55), cpcloud/compare-commits-action@v5.0.37 (line 60), peter-evans/create-pull-request@v5 (line 75), peter-evans/enable-pull-request-automerge@v3 (line 90).

Locations:

- `action.yml:45`
- `action.yml:55`
- `action.yml:60`
- `action.yml:75`
- `action.yml:90`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.dependency }}" appears directly in run: block of step "Update ${{ inputs.dependency }}"; move to env: map

Locations:

- `action.yml:53`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 4f6d1ee..06bb2cb 100644
--- a/action.yml
+++ b/action.yml
@@ -41,24 +41,23 @@ inputs:
 runs:
   using: composite
   steps:
     - name: Get current commit
       id: get_current_commit
       uses: cpcloud/flake-dep-info-action@v2.0.11
       with:
         input: ${{ inputs.dependency }}
-
     - name: Update ${{ inputs.dependency }}
       shell: bash
-      run: nix flake lock --update-input ${{ inputs.dependency }}
-
+      env:
+        DEPENDENCY: ${{ inputs.dependency }}
+      run: nix flake lock --update-input "$DEPENDENCY"
     - name: Get new commit
       id: get_new_commit
       uses: cpcloud/flake-dep-info-action@v2.0.11
       with:
         input: ${{ inputs.dependency }}
-
     - name: Get commit details for ${{ inputs.dependency }} changes
       uses: cpcloud/compare-commits-action@v5.0.37
       id: compare_commits
       if: ${{ steps.get_current_commit.outputs.rev != steps.get_new_commit.outputs.rev }}
       with:
@@ -67,11 +66,10 @@ runs:
         basehead: ${{ steps.get_current_commit.outputs.rev }}...${{ steps.get_new_commit.outputs.rev }}
         token: ${{ inputs.github-token }}
         include-merge-commits: ${{ fromJSON(inputs.include-merge-commits) }}
-
     - name: Create a pull request to update ${{ inputs.dependency }}
       if: ${{ steps.get_current_commit.outputs.rev != steps.get_new_commit.outputs.rev }}
       id: create_pr
       uses: peter-evans/create-pull-request@v5
       with:
         commit-message: "chore(flake/${{ inputs.dependency }}): ${{ steps.get_current_commit.outputs.short-rev }} -> ${{ steps.get_new_commit.outputs.short-rev }}"
         branch: "${{ inputs.pull-request-branch-prefix }}${{ inputs.dependency }}"
@@ -81,10 +79,9 @@ runs:
         token: ${{ inputs.pull-request-token }}
         body: ${{ steps.compare_commits.outputs.differences }}
         labels: ${{ inputs.pull-request-labels }}
-
     - name: Set the PR to automerge
       if: ${{ steps.create_pr.outputs.pull-request-operation == 'created' && fromJSON(inputs.automerge) }}
       uses: peter-evans/enable-pull-request-automerge@v3
       with:
         token: ${{ inputs.pull-request-token }}
         pull-request-number: ${{ steps.create_pr.outputs.pull-request-number }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, unpinned-uses, prior-fix

**Notes:**

I made all the fixes in action.yml and have not run the action to test them. The 'Update' step no longer puts inputs.dependency straight into its run: script. It now gets the value through env (DEPENDENCY) and runs `nix flake lock --update-input "$DEPENDENCY"`. I pinned all five uses: references to full commit SHAs looked up from the tags, with the tag kept as a comment: cpcloud/flake-dep-info-action v2.0.11 (both steps), cpcloud/compare-commits-action v5.0.37, peter-evans/create-pull-request v5 and peter-evans/enable-pull-request-automerge v3. This repeats the security changes from the previous harden. That patch also deleted the blank lines between steps, which I left in place because it changes only layout. Step names and with: values still contain ${{ }} expressions; these are not run as shell, so they cannot inject commands.

