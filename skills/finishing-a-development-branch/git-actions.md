# Git Action Recipes

Load only after the user selects an action. Substitute verified branch/path
values; never infer authorization for another action.

## Repository Voice

Before composing an authorized commit message or review request, follow the
repository's established language and message format. Infer them from explicit
project instructions first, then repository templates and recent comparable
human-authored commits or review requests. Preserve structural conventions such
as Conventional Commit prefixes while matching the human-readable summary and
body to the repository's prose language. When evidence is mixed, use the
strongest comparable repository signal; use the user's language only when
repository evidence is absent.

## COMMIT

For an authorized implementation commit, include the corresponding spec
created or updated for that change by default. Check that it describes the
delivered behavior and honor any narrower file scope the user gave. Leave
agent execution plans out unless the user or project calls for their delivery.

Inspect staged and unstaged changes before committing. Stage only verified,
authorized paths, and stop if the resulting commit would absorb pre-existing or
out-of-scope work. Reuse fresh evidence when the authorized content matches the
verified diff; staging or committing unchanged content does not require
rerunning compilation or tests. Rerun only after a relevant content, input,
environment, or claim change, or when evidence is stale or incomplete. Do not
bypass repository hooks. Then:

```bash
git add -- <authorized-paths>
git diff --cached --check
git commit -m '<subject>'
```

Report the commit SHA and subject. A COMMIT action does not authorize amend,
push, merge, PR, or cleanup.

## CLEANUP

For a request to clean up unused worktrees, list registered worktrees in the
requested repositories with `git worktree list --porcelain`. Prefer large idle checkouts.
Check for ongoing use and confirm the task is finished or explicitly retired.
Age, clean status and a merged branch alone cannot establish inactivity.
Preserve the primary and current worktrees, active sessions, locked checkouts
and work of uncertain ownership. Leave every branch intact. For detached
HEAD, verify the commit is reachable from a retained ref before removal.

Apply [Worktree Removal](#worktree-removal) to each candidate. The cleanup
request covers eligible worktrees without a discard prompt. Skip doubtful
ones, continue with the rest and report what was removed or kept and why.
Check free space before and after on the relevant volume when space matters.
Label size estimates separately from measured change.

## Worktree Removal

Use these checks for CLEANUP, post-merge cleanup and DISCARD. Work from a
retained checkout of the same repository. Confirm the registered path, branch
and HEAD still match the intended idle worktree. For a manual checkout,
require [worktree-provenance](../using-git-worktrees/scripts/worktree-provenance)
`inspect PATH` to return `manual-owned`. Use only the native cleanup handle
for a platform checkout, and only if it preserves everything outside scope.
Never infer branch ownership from checkout provenance.

From the retained checkout, run this skill's [read-only check](scripts/worktree-check)
as `<skill-dir>/scripts/worktree-check "$path"` with the candidate's absolute
path. It includes initialized submodules. Exit 0 found no local changes or ignored
paths. Exit 3 with an inventory calls for inspecting those paths, including
grouped directories. Continue if all are reproducible build outputs or
disposable caches. Preserve local configuration, drafts and uncertain items
by skipping that checkout. Skip on any other failure or incomplete inventory.
Check for unique work in submodules too. Recheck immediately before removal
if activity or contents change. Never stash or clean files to qualify.

For an eligible manual checkout use `git worktree remove "$path"`. If Git
refuses solely because of initialized submodules, repeat the ownership and
content checks, then retry once with `--force` only if they still pass.
Never force a dirty, locked, unowned or differently failing checkout.
Verify removal against the worktree list. Keep the branch if its ownership,
identity or separate deletion authority is unclear.

## MERGE

Identify the named feature and base before switching branches. Locate their
checkouts with `git worktree list --porcelain`. If the base has no separate
checkout, reuse the feature checkout for both roles. Check that switching,
updating and rebasing will preserve existing work. Substitute the selected
branch names and absolute paths below.

```bash
git -C "$base_checkout" switch "$base"
git -C "$base_checkout" pull --ff-only
git -C "$feature_checkout" switch "$feature"
```

Before rebasing, identify which commits the updated base would cause Git
to rewrite. Check publication using available remote refs and branch or PR
history. A missing upstream alone proves nothing. If any affected commits
were published, obtain explicit rewrite authority first. Resolve material
uncertainty before rewriting. Skip rebase when the base is already an
ancestor of the feature. Otherwise, once authorized, run
`git -C "$feature_checkout" rebase "$base"`.

```bash
<verify the resulting feature in "$feature_checkout">
git -C "$base_checkout" switch "$base"
git -C "$base_checkout" merge --ff-only "$feature"
<verify the merged result in "$base_checkout">
```

Keep the checkout that now holds the base. Only after successful integration
and verification may a separate, finished checkout go through
[Worktree Removal](#worktree-removal). Preserve the feature branch by default.
If deletion of that exact local branch was also requested, verify its tip
still matches the integrated commit and use `git branch -d`. Stop on refusal.

Stop on a failed update or rebase conflict. Do not merge the base into the
feature as a fallback. Force-pushing needs separate explicit authorization
even after an approved rewrite. Prefer `--force-with-lease` when authorized.

## PR

Treat `PR` as the semantic action for the provider's review request, including
a GitHub pull request or GitLab merge request. Determine the provider from
repository configuration, remote context, and available authenticated tools;
do not assume every remote is GitHub or rely on URL shape alone.

Write the MR/PR title as a commit subject for the whole change. Check the
final title against recent commit subjects in the affected module for format
and language. If the repository uses Conventional Commits, include the type
and follow its scope convention, e.g. `feat(editor): 支持显示行号`.
Pass this title explicitly when creating the request.

For the first push of a new branch in the same GitLab project, create the merge
request with GitLab push options before looking for or invoking `glab`:

```bash
git push -u origin <feature> \
  -o merge_request.create \
  -o merge_request.target=<base> \
  -o 'merge_request.title=<commit-style-title>' \
  -o 'merge_request.description=<description-with-escaped-newlines>'
```

Git push options cannot contain literal newline characters. For a structured
GitLab Flavored Markdown description, encode each intended newline as the two
characters `\n` inside the single-line option; GitLab converts them to newlines
before rendering. Do not substitute spaces or `<br>` for Markdown block
boundaries: a leading heading marker would then style the rest of the
description as the same heading. Use headings only for section labels; do not
wrap whole list items or body blocks in bold. For example:

```bash
-o 'merge_request.description=## <changes>\n\n- <item>\n\n## <verification>\n\n- `<command>`'
```

Inspect the push output and report the created merge request URL. GitLab push
options are server-side GitLab behavior, not portable Git flags. If the branch
is already pushed with no new update, do not attempt a no-op push solely to send
push options. For that case, or when richer metadata, reviewers, labels,
milestones, fork targeting, an existing merge request, or an unsafe push-option
description requires it, use authenticated `glab` or the GitLab API. If neither
is available, report the missing capability or provide a manual creation link
with the prepared title.

For GitHub:

```bash
git push -u <source-remote> <feature>
gh pr create --base <base> --head <published-head> --title "<commit-style-title>" --body-file <body-file>
```

For another or unknown provider, use its known native CLI/API when available;
otherwise report the missing capability instead of guessing commands.

For detached HEAD, first create/push the explicitly chosen branch name.

## DISCARD

Show the exact worktree and commits to discard. Include a named branch
only if the user requested its deletion. After exact `discard` confirmation
apply [Worktree Removal](#worktree-removal). Stop if removal fails.
Use `git branch -D` only for the explicitly confirmed local branch after
rechecking its name and tip. A detached checkout has no branch to delete.
