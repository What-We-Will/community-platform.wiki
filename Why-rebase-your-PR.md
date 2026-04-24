# Why rebase your PR before merging

## Executive summary

Rebasing a PR onto the latest main immediately before merge keeps our history linear, our CI signal meaningful, and our reviews focused on the actual change. It costs the PR author a few minutes; not doing it costs every future reader of the repo — and every contributor trying to debug a regression — much more.

**New to rebasing?** Skip to [The workflow](#the-workflow) for the commands, or [If something goes wrong](#if-something-goes-wrong) for the safety net. Come back to the rationale once you're comfortable with the mechanics.

## What we're trying to achieve

We want main to read as a linear sequence of completed, buildable features. Each commit on main should be a meaningful, bisectable unit of work. The diff a reviewer sees on a PR should be the diff that actually lands. Our CI signal on a PR should reflect what happens when that code meets current main, not some stale base from a week ago.

## What rebasing before merge gives us

**A history you can actually debug.** `git bisect`, `git log`, and `git blame` all assume a readable history. Rebasing before merge produces a fast-forward — a straight line from the first commit of the project to the tip of main, with no branching in the log. That linearity is what makes bisect reliable and `git log` readable.

Here's what the difference looks like. A branch that was merged without rebasing:

```
*   a1b2c3d  Merge pull request #42 from alice/add-caching
|\
| * 9f8e7d6  add cache invalidation
| * 6c5b4a3  add redis client
| *   3e2d1c0  Merge branch 'main' into add-caching
| |\
| |/
|/|
* | 8a7b6c5  (main) fix logging race condition
* | 5d4e3f2  update dependency pins
| * 2b1a0f9  initial caching prototype
|/
* 0e9d8c7  previous main commit
```

Now the same work, rebased before merge:

```
* 9f8e7d6  (main) add cache invalidation
* 6c5b4a3  add redis client
* 2b1a0f9  initial caching prototype
* 8a7b6c5  fix logging race condition
* 5d4e3f2  update dependency pins
* 0e9d8c7  previous main commit
```

Same three commits of real work. One version is debuggable; the other isn't.

**Reviews focused on your change.** A rebased PR shows only your commits on top of current main. Reviewers see what you wrote, not what you wrote plus three merges of main plus the unrelated work those merges dragged in.

**CI signal you can trust.** Without a rebase, your PR's green checkmark means "passes against a snapshot of main from whenever you branched." With a rebase, it means "passes against main as it is right now." That difference matters: a *semantic conflict* — two changes that merge cleanly at the text level but break each other at runtime — only shows up once your branch is on top of current main.

A concrete example: suppose main renames `get_user()` to `fetch_user()` and updates every call site. Meanwhile your branch adds a new call to `get_user()`. The two merge cleanly — no text conflict, because you touched a different file — and CI on your PR stays green against stale main. The moment it lands, main breaks. Rebasing first catches this, because your new code now has to compile against the renamed function.

**Conflicts resolved by the person with context.** Rebasing surfaces conflicts against current main while the code is still fresh in your head. You resolve them; nobody downstream inherits them.

## The workflow

For a typical PR, once your branch is ready to merge:

```bash
git fetch origin
git rebase origin/main
# resolve any conflicts, then:
git push --force-with-lease
```

`--force-with-lease` is the safer cousin of `--force`: it refuses to push if someone else has pushed to your branch since you last pulled, which protects you from clobbering a collaborator's work. Use it by default.

**How often should you rebase?** Whenever main moves in a way that might affect you — in practice, at least once before you open the PR and once right before you ask for merge. If your PR has been open for more than a day or two, rebase again. Long-lived branches that rebase often are painless; long-lived branches that don't are where people get the idea that rebasing is scary.

**Does this project auto-rebase on merge?** Check the repo's merge settings. Some projects configure GitHub to rebase (or squash) automatically when a maintainer clicks the merge button, which means your job is mostly to keep the branch current rather than to produce a perfect final history. Others expect the author to land a clean, rebased branch ready for fast-forward. When in doubt, ask — and default to rebasing yourself, since that always works.

## If something goes wrong

Rebasing feels scary the first few times. It shouldn't — git makes it almost impossible to lose work, as long as you know these three escape hatches:

**Mid-rebase, things look wrong?** Run `git rebase --abort`. You're back exactly where you started, as if the rebase never happened. There is no penalty for aborting.

**Already finished a rebase and realized you messed it up?** Run `git reflog`. It shows every state your branch has been in, including the pre-rebase one. `git reset --hard HEAD@{N}` (where N is the entry before the rebase) puts you back. The reflog keeps entries for 90 days by default — your old commits are not gone, just unreferenced.

**Force-pushed something bad?** Same answer: reflog on your local machine still has the pre-push state. Reset to it and force-push again.

The only way to genuinely lose work with rebase is to rewrite a branch that someone else has based their work on, then have them discard their copy. For a solo PR branch, that doesn't happen.

## What this costs you

For a typical PR: one command and a push. If there are no conflicts — the usual case for a short-lived branch — you're done in under a minute. If there are conflicts, you'd have hit them at merge time anyway; rebasing just means you resolve them now, with context, rather than handing them to whoever merges next.

The case where rebasing is genuinely painful is a long-lived branch with many commits against a fast-moving main. The answer there isn't to skip the rebase — it's to keep branches short-lived and rebase often, so you're never resolving a week of drift in one sitting.

## What we're avoiding

- **Merge bubbles on main.** Commits like `Merge branch 'main' into feature/x` carry no information and make the log unreadable.
- **`git bisect` walking into irrelevant branches.** Non-linear history sends bisect down merge parents that have nothing to do with the bug, pointing at the wrong commit.
- **PRs where the diff is buried.** Reviewers shouldn't have to mentally filter out unrelated main commits to find your change.
- **Stale-base CI green.** A PR that tests clean against week-old main tells you nothing about whether it works against what's actually there now.
- **Conflicts discovered post-merge.** If you don't resolve conflicts against current main, someone else will — and they won't have your context.

## A note on squashing

Some projects prefer "squash and merge" — collapsing your branch's commits into a single commit on main. Squashing and rebasing aren't in conflict; a squash-merge of a rebased branch produces the same linear history, just with fewer commits. If this project squashes on merge, you still want to rebase first so that the squashed commit applies cleanly to current main and the CI result on your PR reflects reality.

If the project preserves individual commits, rebase interactively (`git rebase -i origin/main`) to clean up WIP commits, typo fixes, and "address review feedback" noise before merging. Each commit on main should stand on its own.

## The one rule that matters

**Rebase your own feature branch. Never rebase a branch someone else is committing to.** Rewriting shared history is what people mean when they warn that rebase is dangerous — if you rebase a branch a collaborator has based their work on, you'll force them to reconcile with history that no longer exists. For a solo PR branch (the usual case) you're safe; use `git push --force-with-lease` after rebasing.

If you're collaborating on a branch with someone else, coordinate before rebasing, or don't rebase until you're the only one working on it.

## References

- [Atlassian — Merging vs. Rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing) — the canonical explainer most teams reference.
- [DEV — What it means to rebase a PR on GitHub](https://dev.to/) — the PR-specific workflow walkthrough.
- [nim-lang/Nim issue #8664](https://github.com/nim-lang/Nim/issues/8664) — a real project adopting rebase-before-merge, with concrete bisect and log arguments.
- [endoflineblog — GitFlow considered harmful](https://www.endoflineblog.com/gitflow-considered-harmful) — shows what "spaghetti history" looks like when this discipline lapses.

## Further viewing

- [Git MERGE vs REBASE: The Definitive Guide](https://www.youtube.com/) — ~15-minute visual explainer (free).
- Destroy All Software — *Git Workflow* and *Pretty Git Logs* (paywalled, optional). Gary Bernhardt walks through the full rebase-heavy workflow and makes the case for readable logs.
