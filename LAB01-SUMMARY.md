# Lab 01 · Advanced Git: Summary

<!--
How to fill this in
- Replace every TODO. `./scripts/check.sh summary` lists any you missed.
- Paste REAL output from your terminal inside ```text blocks. Trim long output, but don't edit it.
- "What happened and why" must be in your own words: 2–5 sentences that explain, not describe.
-->

- **Name:** Kushal S
- **ID:** 261100670014
- **Repository:** https://github.com/Kushal1706/cce5051-lab01-261100670014  <!-- e.g. https://github.com/<user>/cce5051-lab01-<id> -->
- **Final commit:** TODO  <!-- `git log -1 --format=%H` of your last commit -->
- **Git version:** 2.56  <!-- `git --version` on the lab machine -->

---

## Exercise 1 · Anatomy of a conflict

**Conflicted `team.md` (with diff3 markers):**

```text
# Team

<<<<<<< HEAD
Lead: Ravi
||||||| 7adee4b
Lead: TBD
=======
Lead: Asha
>>>>>>> feature/lead
Repo: cce5051
```

**What base / ours / theirs represented here:** The **base** (`|||||||`) section shows the original common ancestor line (`Lead: TBD`) before either branch modified it. **Ours** (`<<<<<<< HEAD`) represents the change committed on the current branch `main` (`Lead: Ravi`), while **theirs** (`>>>>>>> feature/lead`) represents the incoming change from `feature/lead` (`Lead: Asha`).

**What `git merge --abort` restored and why it was safe:** Running `git merge --abort` canceled the incomplete merge, removed the conflict markers from `team.md`, and restored the working tree and index back to `main`'s pre-merge commit (`Set lead to Ravi`). It is safe because Git refuses to begin a merge if there are uncommitted local changes in the working directory, guaranteeing that no unsaved work can be overwritten when aborting.


## Exercise 2 · Multi-file conflicts

**The `inventory.py` conflict as Git showed it:**

```text
"""Tiny inventory helpers used by the store."""


def line_total(price, qty):
    return price * qty

def total_value(items, discount_pct=0, tax_pct=0):
    """Return the total value of (price, qty) items after discount and sales tax."""
    subtotal = sum(line_total(p, q) for p, q in items)
    discounted = subtotal * (100 - discount_pct) / 100
    return round(discounted * (100 + tax_pct) / 100, 2)
```

**My final `total_value`:**

```python
def total_value(items, discount_pct=0, tax_pct=0):
    """Return the total value of (price, qty) items after discount and sales tax."""
    subtotal = sum(line_total(p, q) for p, q in items)
    discounted = subtotal * (100 - discount_pct) / 100
    return round(discounted * (100 + tax_pct) / 100, 2)
```

**Why side-picking would have been wrong for `config.ini`:** TODO

**`git lg` after the merge and `./scripts/check.sh ex02`:**

```text
TODO
```

## Exercise 3 · Rebase with repeated conflicts

**How many times the rebase stopped, at which commits, and why commit B didn't stop:** The rebase stopped **2 times**: first at commit A (`Add period to header`) and second at commit C (`Add page count to footer`). Commit B (`Add row summary`) applied automatically without stopping because it modified the `body()` function in `report.py`, which was untouched on `main` and therefore had no overlapping changes with the base.

**What `ours` and `theirs` referred to at stop 1:** During a rebase, `ours` (`HEAD`) refers to the new base onto which commits are being replayed (`main`, containing `"Monthly Sales Report"`), while `theirs` refers to the incoming commit from `feature/report-polish` currently being applied (`Add period to header`).

**`git range-diff` output and explanation of `=` and `!`:**

```text
1:  69aab5d ! 1:  db0e04f Add period to header
    @@ report.py
      
      
     -def header():
    --    return "Monthly Report"
    +-    return "Monthly Sales Report"
     +def header(period):
     +    return f"Monthly Report - {period}"
      
2:  b2cc98e = 2:  3881eb6 Add row summary
3:  8800784 < -:  ------- Add page count to footer
-:  ------- > 3:  71232a9 Add page count to footer
```

In `git range-diff`, **`=`** indicates that a rebased commit's patch is completely identical to the original commit (such as commit 2, `Add row summary`, which applied cleanly), whereas **`!`** indicates that the commit's diff changed during the rebase because a conflict had to be manually resolved.

## Exercise 4 · Reset vs revert

**What `--soft`, `--mixed`, and `--hard` do:**
- **`--soft`:** Moves the branch pointer (`HEAD`) back to the target commit while keeping all changes staged in the index and intact in the working tree (used to squash `part 1` and `part 2` into one commit).
- **`--mixed`:** Moves `HEAD` back and resets the staging index, but leaves the changes on disk in the working tree as unstaged/untracked edits (used to un-commit `Tmp: debug logging` while keeping `debug_hooks.py` to inspect/delete).
- **`--hard`:** Moves `HEAD` back and wipes out both the index and the working tree to match the target commit (running `git reset --hard HEAD~3` at the start would have immediately deleted the debug commit and both config loader commits from history and disk).

**Why the bug fix had to be a revert and not a reset:** The `"Introduce shouting bug"` commit (`a160696`) was already pushed to `origin/main` and shared with teammates. Using `git reset` would have rewritten shared history and caused `git push` to be rejected unless forced, whereas `git revert` created a new commit (`d990f9b`) on top of `origin/main` that safely inverted the bug without altering existing shared commits.

**Final `git lg` output:**

```text
* d990f9b (HEAD -> main, origin/main) Revert "Introduce shouting bug"
* 7289a99 Add config loader
* 39ac264 Add docs
* a160696 Introduce shouting bug
* 875544b Add farewell module
* 3fa09cd Add greeting module
```

## Exercise 5 · Disaster recovery with reflog

**`git reflog` output used:**

```text
67e3d41 (HEAD -> main) HEAD@{0}: reset: moving to HEAD~3
a0c2e25 HEAD@{1}: checkout: moving from experiment to main   # <-- restored main here
253625e HEAD@{2}: commit: Experiment: benchmark notes         # <-- re-created experiment here
6c8876f HEAD@{3}: commit: Experiment: parallel export
a0c2e25 HEAD@{4}: checkout: moving from main to experiment
a0c2e25 HEAD@{5}: commit: Add export tests
8a9e53a HEAD@{6}: commit: Add JSON export
430033b HEAD@{7}: commit: Add CSV export
67e3d41 (HEAD -> main) HEAD@{8}: commit (initial): Initial exporter skeleton
```

**Exact recovery commands:**

```bash
git reset --hard a0c2e25
git branch experiment 253625e
```

**Why the branch could be recovered even though its own reflog was deleted:** Deleting a branch with `git branch -D experiment` removes the branch pointer and its branch-specific reflog (`logs/refs/heads/experiment`), but it does not delete the underlying commit objects or erase the global **`HEAD` reflog** (`logs/HEAD`). Because `HEAD` had previously checked out and committed on `experiment`, the commit hash (`253625e`) remained recorded in `HEAD`'s reflog.

**One kind of loss the reflog cannot recover from:** The reflog only tracks movements of `HEAD` and branch pointers across **committed** snapshots; it cannot recover **uncommitted changes** in the working directory or staging index that were wiped by commands like `git reset --hard` or `git checkout -- <file>`.

## Exercise 6 · Interactive rebase

**Todo list used in Part A:**

```text
pick d5ca5ab # Add search index
fixup 79a79bb # fix typo in index
fixup 952f825 # fixup! Add search index
pick 83ed699 # wip
fixup 5885252 # WIP debug print
squash 89cd116 # Add query parser
fixup f268358 # Remove debug print
reword b7b02a2 # add tests
```

**Before and after `git log --oneline main..` and tree IDs:**

Before:
```text
b7b02a2 add tests
952f825 fixup! Add search index
f268358 Remove debug print
89cd116 Add query parser
5885252 WIP debug print
79a79bb fix typo in index
83ed699 wip
d5ca5ab Add search index
```
Tree ID before: `330c62f8a165d208f42487788cd8820ecb5a1203`

After:
```text
<NEW_TOP_HASH> Add search tests
32b5785 Add query parser
4f43ed0 Add search index
```
Tree ID after: `330c62f8a165d208f42487788cd8820ecb5a1203`

**Why it matters that the two tree IDs are equal:** The tree ID is a cryptographic hash of the entire final directory snapshot (every file and its exact contents). Having identical tree IDs before and after proves that the interactive rebase only reorganized the commit history without altering a single character of the working code.

**Part B reflog line and recovery command:**

Reflog line:
```text
5768679 feature/export@{1}: commit: Add XML exporter
```

Command:
```bash
git reset --hard feature/export@{1}
```

**When to choose `squash` over `fixup`:** Choose **`fixup`** when the follow-up commit is just a minor fix, typo, or cleanup whose commit message should be discarded, and choose **`squash`** when both commits contain meaningful descriptions that you want to combine or edit into a single unified commit message.

## Exercise 7 · `rebase --onto` & `--force-with-lease`

**`git lg` before and after the `--onto` rebase:**

Before:
```text
* 804e1fa (HEAD -> main, origin/main) Add logging
| * c91e6fb (origin/feature/payments, feature/payments) Add payment API
| * aa122cc Add payment model
| * d31cf8f (origin/feature/legacy-ui, feature/legacy-ui) Legacy UI: old layout
| * 06d899b Legacy UI: old theme
|/  
* e7fbc38 Initial app
```

After:
```text
* aa3bb67 (HEAD -> feature/payments) Add payment API
* d406226 Add payment model
* 804e1fa (origin/main, main) Add logging
| * c91e6fb (origin/feature/payments) Add payment API
| * aa122cc Add payment model
| * d31cf8f (origin/feature/legacy-ui, feature/legacy-ui) Legacy UI: old layout
| * 06d899b Legacy UI: old theme
|/  
* e7fbc38 Initial app
```

**Exact rejection message from `--force-with-lease`, and what `--force` would have destroyed:**

```text
To /home/msis/cce5051-lab01-sandbox/ex07-origin.git
 ! [rejected]        feature/payments -> feature/payments (stale info)
error: failed to push some refs to '/home/msis/cce5051-lab01-sandbox/ex07-origin.git'
```
A plain `git push --force` would have unconditionally overwritten `origin/feature/payments` with my local branch, silently erasing the colleague's newly pushed commit (`66f02d5 Add payment validation`) from the remote repository.

**The golden rule in my own words, and when breaking it is acceptable:** Never rewrite or rebase commits that have already been pushed to a shared branch where teammates are actively basing their work, because changing commit hashes forces everyone else's history out of sync. Breaking this rule is acceptable on a personal pull-request branch before merging—or on a shared feature branch when the team explicitly coordinates beforehand and uses `--force-with-lease` so nobody's un-fetched commits get overwritten.

## Exercise 8 · Merge vs rebase strategies

**`git lg` graph showing all three branches:**

```text
* 2b8eb4d (try-ff) Add notification docs
* c503e2c Add SMS channel
* f190be0 Add email channel
| * 62e17ec (try-noff) Merge branch 'feature/notifications' into try-noff

|/| 
| * 8569ff9 (feature/notifications) Add notification docs
| * dbcd878 Add SMS channel
| * 7ded327 Add email channel

| | * b6ac9bd (try-squash) Add email and SMS notifications
| |/  
|/|   
* | 0ee5385 (HEAD -> main) Update license holder
|/  
* 7ad2f30 Initial notifier
```

**Comparison of the three strategies:**

| Strategy | History shape | Keeps individual commits? | Easy to revert a whole feature? |
| :--- | :--- | :--- | :--- |
| **Merge commit (`--no-ff`)** | Branching graph with merge bubbles | Yes | Yes (`git revert -m 1 <merge-sha>`) |
| **Rebase + fast-forward (`--ff-only`)** | Strictly linear | Yes | Harder (must revert multiple commits individually or as a range) |
| **Squash (`--squash`)** | Strictly linear | No (collapsed into 1 commit) | Yes (`git revert <squash-sha>`) |

**Recommendation for a team of 6 developers on a service with frequent releases:** I recommend **Squash and merge** (or **Merge commit with `--no-ff`** if granular sub-commit history is needed for `git bisect`). For a 6-developer team shipping frequently, **Squash and merge** keeps `main` strictly linear and readable—one commit per pull request—while making emergency rollbacks trivial since any broken release feature can be undone with a single `git revert <sha>` command without untangling dozens of small WIP commits.


## Exercise 9 · Capstone: worktrees & parallel agents

**`git worktree list` with all four worktrees, and the "already used by worktree" error:**

```text
TODO
```

**Strategy I chose to integrate the agents' work, and why:** TODO

**Billing's wrong base: what goes wrong and how I fixed it:** TODO

**Final `git lg` of main:**

```text
TODO
```

## Evidence tasks

- **E1 merge commit (hash):** TODO
- **E2 pull request URL and merge button used:** TODO

**`./scripts/check.sh all` and `./scripts/check.sh evidence`:**

```text
TODO
```

---

## Discussion questions

**D1. Merge vs rebase.** A team of 6 developers ships a service several times a week. Which
integration strategy would you recommend for feature branches, and why? What does the team give
up with your choice?

TODO

**D2. The golden rule.** State the golden rule of rebasing in your own words. Describe one
situation where breaking it is acceptable, and what the team must do to make it safe.

TODO

**D3. `--force-with-lease`.** Explain exactly what the "lease" checks, and describe a situation
where even `--force-with-lease` can overwrite a colleague's work.

TODO

**D4. Worktrees and AI agents.** You are running three AI coding agents in parallel on one
repository. Why are worktrees a better fit than three clones? What new risk do they introduce,
and how would you manage it?

TODO

**D5. Recovery.** A teammate says *"I ran `git reset --hard` and lost a day's work"*. What
questions do you ask first, and what will you try, in order?

TODO

---

## Declaration

- **AI assistance used:** <yes/no>  <!-- replace with yes or no -->
- **If yes, which tool and for what:** TODO  <!-- write "n/a" if no -->

I confirm that all command output above was produced in my own terminal, and the explanations are
my own.
