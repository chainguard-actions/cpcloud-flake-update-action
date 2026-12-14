<!-- markdownlint-disable -->

# Hardening Report: cpcloud--flake-update-action/v1.0.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **cpcloud--flake-update-action/v1.0.4** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Update ${{ inputs.dependency }}' step puts an expression straight into its run: script: `run: nix flake lock --update-input ${{ inputs.dependency }}`. The runner substitutes the caller-supplied 'dependency' input into the shell command before bash parses it, so shell metacharacters in the input run as commands. Fix: pass the input through an env: variable (e.g. DEPENDENCY: ${{ inputs.dependency }}) and use the quoted form "$DEPENDENCY".

Locations:

- `action.yml:52`

### unpinned-uses (severity: high)

These composite steps reference actions by mutable tags instead of 40-character commit SHAs: `uses: cpcloud/flake-dep-info-action@v2.0.10` (line 46), `uses: cpcloud/flake-dep-info-action@v2.0.10` (line 56), `uses: cpcloud/compare-commits-action@v5.0.27` (line 61), `uses: peter-evans/create-pull-request@v3` (line 74), `uses: peter-evans/enable-pull-request-automerge@v1` (line 88).

Locations:

- `action.yml:46`
- `action.yml:56`
- `action.yml:61`
- `action.yml:74`
- `action.yml:88`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.dependency }}" appears directly in run: block of step "Update ${{ inputs.dependency }}"; move to env: map

Locations:

- `action.yml:53`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index f8c73f1..e7d5dac 100644
--- a/action.yml
+++ b/action.yml
@@ -41,24 +41,23 @@ inputs:
 runs:
   using: composite
   steps:
     - name: Get current commit
       id: get_current_commit
       uses: cpcloud/flake-dep-info-action@v2.0.10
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
       uses: cpcloud/flake-dep-info-action@v2.0.10
       with:
         input: ${{ inputs.dependency }}
-
     - name: Get commit details for ${{ inputs.dependency }} changes
       uses: cpcloud/compare-commits-action@v5.0.27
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
       uses: peter-evans/create-pull-request@v3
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
       uses: peter-evans/enable-pull-request-automerge@v1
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

All the changes are in action.yml. I haven't run the action to test them.

- **Script injection:** the update step had the `dependency` input pasted straight into its shell command. It now goes in through a `DEPENDENCY` environment variable and runs as `nix flake lock --update-input "$DEPENDENCY"`. Because it's a single quoted value, a name containing shell characters is passed as text instead of being run.
- **Unpinned actions:** all five `uses:` references now point at full commit SHAs, with the original tag kept as a comment. These are the 2 `cpcloud/flake-dep-info-action@v2.0.10` steps, `cpcloud/compare-commits-action@v5.0.27`, `peter-evans/create-pull-request@v3` and `peter-evans/enable-pull-request-automerge@v1`. I got each SHA by looking up its tag.
- **Previous harden:** its only security change was the environment-variable fix above, so that's re-applied. Its diff also removed blank lines between steps, which affects only layout, so I didn't repeat that.

