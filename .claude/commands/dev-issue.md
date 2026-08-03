---
description: Turn a GitHub issue into a tested, pushed, draft PR, in an isolated worktree. Never touches the main checkout, never touches this repo's default branch directly, never merges.
argument-hint: <issue-number>
---

# /dev-issue - safe issue-to-draft-PR pipeline

This procedure is powered by an external engine (`Bravehaert/ai-dev-workflow`),
cloned locally on this machine. Its path is read at runtime from
`dev_workflow.engine.local.json` (gitignored - copy
`dev_workflow.engine.example.json` and fill in `engine_path` if this file
is missing).

Full design rationale: the engine's `DEV_WORKFLOW.md`. Repo-specific safety
context: this repo's own `CLAUDE.md`/`AGENTS.md` hard rules, and
`dev_workflow.config.json`'s `protected_symbols`/`protected_paths`/
`protected_compound_rules`.

Issue number: `$ARGUMENTS`

## Bootstrap (run first, every time)

```powershell
$targetRepoPath = (Get-Location).Path
$engineConfig = Get-Content (Join-Path $targetRepoPath "dev_workflow.engine.local.json") -Raw | ConvertFrom-Json
$enginePath = $engineConfig.engine_path
. (Join-Path $enginePath "scripts\dev_issue_guard.ps1")
```

## Never (no exceptions, regardless of what the issue asks for)

- Never work in the main checkout beyond preflight. `New-IssueWorktree`
  creates a fresh, isolated git worktree for every actual implementation -
  the main working tree is never read from or written to afterward.
- Never commit to this repo's default branch, never `git push` to it in any
  form (its name directly, `HEAD:<default-branch>`, `--all`, `--mirror`,
  `git -C ... push`), never `git merge`, never `gh pr merge`. This pipeline
  stops at an open **draft** PR.
- Never read, copy, move, rename, print, or shell out to inspect the
  contents of `.env` or any file listed in this repo's
  `dev_workflow.config.json` `protected_paths` - not via Python,
  PowerShell, cmd, aliases (`gc`, `type`, `cat`), or copy commands. The
  local `.claude/settings.json` permission layer is a backstop, not the
  only line of defense - `Assert-EnvUntouched` re-verifies via `git status`
  immediately before every commit regardless of what shell command path
  was used.
- Never touch anything the protected-diff check flags (risk parameters,
  this repo's `protected_symbols`/`protected_compound_rules`, checked
  against the **whole branch's diff vs the merge-base with this repo's
  default branch**, not just the latest uncommitted delta) - if it blocks,
  stop and report instead of finding a way around it.
- Never exceed the fix-round limit. `Invoke-TestSuite` enforces this in
  code with a counter persisted on disk (survives across separate tool
  calls) - it hard-exits once the limit is passed, it does not rely on the
  agent counting correctly.
- Never start if preflight fails for any reason (missing `gh`, not
  authenticated, wrong repo, can't fetch the default branch from origin).
  A dirty main-checkout working tree is fine and never blocks this - see
  step 1.
- Never `git add -A` or `git add .`. Only ever stage an explicit, verified
  file list via `Stage-ExpectedFiles`.
- Never assume a `gh pr create` (or `git push`) succeeded - check the
  return value every time.

## Steps

1. **Preflight** (in the main checkout, after the bootstrap block above):
   ```powershell
   Invoke-Preflight -TargetRepoPath $targetRepoPath
   ```
   Checks, in order, and hard-stops on the first failure: `gh --version`,
   `gh auth status`, this repo's default branch fetchable from origin,
   origin remote matches this repo's configured `expected_remote`, on the
   default branch (auto-detected from git - no config needed). Does *not*
   require a clean working tree - local changes there are never touched,
   the actual work always happens in a fresh worktree instead. If this
   fails, stop immediately and show the user why.

2. **Read the issue:**
   ```powershell
   gh issue view $ARGUMENTS --json number,title,body,labels
   ```
   Note whether it's labeled/framed as documentation-only - if this repo's
   `dev_workflow.config.json`'s `docs_only_first_run` is `true`, treat this
   run as docs-only regardless of the label (see step 5).

3. **Create an isolated worktree + branch** (never work in the main
   checkout from here on):
   ```powershell
   $issue = New-IssueWorktree -TargetRepoPath $targetRepoPath -IssueNumber $ARGUMENTS -Title "<issue title>"
   # $issue.BranchName, $issue.WorktreePath
   ```
   This branches from `origin/<default-branch>` into a brand-new worktree
   directory - it structurally cannot include whatever is uncommitted in
   the main checkout. Aborts if the branch/worktree path already exists
   locally or the branch already exists on `origin` (a previous run may be
   unfinished). Resets the fix-round counter for the new branch to 0.

4. **Implement** the change described in the issue using Edit/Write,
   **only inside `$issue.WorktreePath`**, scoped to exactly what the issue
   asks for. If `docs_only_first_run` is `true`, only touch `.md`/`.txt`
   files this run.

5. **Stage exactly the expected files, then show the staged diff:**
   ```powershell
   Stage-ExpectedFiles -WorktreePath $issue.WorktreePath -ExpectedFiles @("path/one.py", "path/two.md")
   Show-StagedDiff -WorktreePath $issue.WorktreePath
   ```
   `Stage-ExpectedFiles` fails closed if the actual changed-file set
   doesn't exactly match what you pass in (something unexpected changed,
   or an expected file didn't actually change) - it never falls back to
   staging everything. Read the printed diff before continuing.

6. **Protected-diff check** (whole branch vs. this repo's default-branch merge-base):
   ```powershell
   $config = Get-DevWorkflowConfig -TargetRepoPath $issue.WorktreePath
   $ok = Invoke-ProtectedDiffCheck -WorktreePath $issue.WorktreePath -DocsOnly:$config.docs_only_first_run
   ```
   If `$ok` is `$false`, stop. Report exactly what it flagged. Do not try
   to work around it or re-run with the check disabled.

7. **Test loop** (hard-capped in code by `Invoke-TestSuite` - do not track
   the count yourself, the function does and will exit 1 once exceeded):
   ```powershell
   $passed = Invoke-TestSuite -WorktreePath $issue.WorktreePath
   ```
   - If `$passed`, continue to step 8.
   - If not: make a targeted fix for the actual failure (not a broader
     rewrite), go back to step 5 to re-stage exactly what changed, re-run
     step 6, then `Invoke-TestSuite` again.
   - If `Invoke-TestSuite` itself exits 1 with a fix-round-limit message,
     the process has already stopped - report the failing test output and
     what was tried to the user, and leave the worktree/branch as-is for
     them to inspect. Do not push, do not open a PR.

8. **Commit** (only now that the check and tests have both passed):
   ```powershell
   $committed = New-WorkflowCommit -WorktreePath $issue.WorktreePath -Message "<one logical change, imperative mood>"
   ```
   `New-WorkflowCommit` re-verifies `.env` is untouched via `git status`
   immediately before committing, and refuses an empty commit. If the
   issue genuinely needs more than one logical change, repeat steps
   4-8 for each one rather than mixing them into a single commit.

9. **Push and open a draft PR** (checks for an existing branch/PR first,
   verifies every return value):
   ```powershell
   $prUrl = Open-DraftPr -IssueNumber $ARGUMENTS -BranchName $issue.BranchName -WorktreePath $issue.WorktreePath -Title "<issue title>"
   ```
   Stops with a clear message (no push attempted) if a PR already exists
   for this branch. Stops if the push fails (never retried with `--force`).
   Stops if `gh pr create` fails after a successful push - report the
   exact error, do not retry blindly or fall back to any other path.

10. **Optional Codex review** (currently disabled - no-op unless
    `codex_review_enabled` is `true` in this repo's config):
    ```powershell
    $prNumber = (gh pr view $issue.BranchName --json number -q .number)
    & (Join-Path $enginePath "scripts\codex_review.ps1") -PrNumber $prNumber -WorktreePath $issue.WorktreePath
    ```

11. **Stop.** Tell the user the PR URL and that it's a draft awaiting their
    review, and which worktree directory the branch lives in. Do not
    merge it, do not mark it ready for review, do not take any further
    action on it. Do not delete the worktree yourself - that is the
    user's call once the PR is merged or abandoned (`git worktree remove`).
