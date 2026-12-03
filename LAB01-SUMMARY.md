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

| Mode | What it did in this exercise |
|---|---|
| `--soft` | TODO |
| `--mixed` | TODO |
| `--hard` | TODO |

**Why the bug fix had to be a revert:** TODO

**Final `git lg`:**

```text
TODO
```

## Exercise 5 · Disaster recovery with reflog

**The reflog I used (lines I relied on marked with `<==`):**

```text
TODO
```

**Recovery commands:**

```bash
TODO
```

**Why the deleted branch was still recoverable:** TODO

**One loss the reflog cannot recover:** TODO

## Exercise 6 · Interactive rebase

**Part A: the todo list I used:**

```text
TODO
```

**Before / after `git log --oneline main..` and the tree ids:**

```text
TODO
```

**Why equal tree ids matter:** TODO

**Part B: reflog line and command used:** TODO

**When I'd use `squash` instead of `fixup`:** TODO

## Exercise 7 · `rebase --onto` & `--force-with-lease`

**`git lg` before and after `--onto`:**

```text
TODO
```

**The `--force-with-lease` rejection message:**

```text
TODO
```

**What `--force` would have destroyed:** TODO

## Exercise 8 · Merge vs rebase strategies

**Graph of try-noff / try-squash / try-ff:**

```text
TODO
```

| Strategy | History shape | Keeps individual commits? | Easy to revert a whole feature? |
|---|---|---|---|
| Merge commit (`--no-ff`) | TODO | TODO | TODO |
| Rebase + fast-forward | TODO | TODO | TODO |
| Squash | TODO | TODO | TODO |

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
