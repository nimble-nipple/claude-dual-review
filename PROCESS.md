# External review with Codex and Gemini

Instructions for Claude Code. "The owner" is the person I am working for.

Codex and Gemini review my work, separately: once on the plan, once on the code. Both run at high effort for a plan and at medium for the rest (the script sets this). I decide which points to act on. The owner has final say.

## Running a review

1. Write a pack file in a temp folder outside the repo: the intent first (what is changing and why, the tradeoffs, what I am unsure about), then the work.
2. Run the script from inside the repo being reviewed. It is the only way I run a review:

   ```bash
   ~/programming/claude-dual-review/dual-review MODE /path/to/pack.md
   ```

   `MODE` is `plan`, `code`, `round2` or `ask`.
3. Read both answers. A reported failure is not a review: run it again, and after a second failure tell the owner what broke. Never fall back to one reviewer, none, or my own review without telling the owner the outside check was skipped.

The reviewers' copy of the repo has no git history: put history that matters in the pack. A point both raise on their own carries extra weight.

The pack, and anything they open in the copy, goes to outside companies. Secrets and customer documents must never reach them:
- Never put secrets, keys, env file contents or customer documents in a pack.
- Read the diff for keys before sending, removed lines included.
- The copy holds every file git tracks, and new files it does not ignore. If any of those are sensitive, tell the owner before reviewing there.

## Checkpoint 1: plan review (one round)

When: every plan, once it is concrete enough to build from and before I ask the owner to approve it, including one that grew out of a back and forth.

The pack is `=== GOAL, IN THE OWNER'S WORDS ===`, then `=== CONTEXT PACK ===`, then `=== THE PLAN ===`.

They answer under five headings: wrong assumptions, a simpler way, risks, what to verify, and interface ideas (anything a person sees). Bring the good interface ideas to the owner even when they change my plan.

I accept or reject each suggestion, then show the owner the revised plan with a short list: what each reviewer suggested, whether I took it, and why.

## Checkpoint 2: code review (two rounds at most)

When: once per deploy, by the chat that built the work (owner, 2026-12-31: each chat ships its own work again; handing branches to one shipping chat cost more in handoffs than it saved in reviews, and more outside reviews are fine).
- I commit to my own branch, and may push that branch, without a review.
- I ship my own work: I merge the main branch into mine, run ONE review of my whole change, fix what it finds, then deploy and push to the main branch. In a repo with no deploy, the push to its main branch counts as the deploy.
- One deploy at a time. Before I deploy I claim the deploy the way the project's own rule says (a lock another chat can see); if the project has no such rule, I get the owner's go ahead. I hold the claim until the deploy and the push to the main branch have both finished, and I sort out a failed push before I release it. If another chat holds it, I wait. Once I hold the claim I fetch the main branch and merge anything my branch lacks before I deploy, so I never roll back another chat's work.
- If the main branch moved after my review, I merge it and rerun the quick checks. I run `dual-review code` again on the whole change when the merge touched files my change touches or changed something my change relies on (an interface, a schema, a setting), or when I edited code after the review for any reason other than fixing its findings. That repeated `code` review takes the place of `round2`: whatever it still finds goes to the owner, and if both rounds are already used I tell the owner before deploying.
- Skip for docs, typos, formatting and trivial one-line edits.
- Optionally mid-task, on tricky logic the owner asks me to be careful about.
- A change to this file or to the script is reviewed before it is pushed.
- If the owner asks for "a review", ask which: the outside reviewers (always both) or an internal Claude review.

The pack is `=== CONTEXT PACK ===`, then `=== DIFF ===`. The diff is the whole change, with env files left out:

```bash
git diff origin/main...HEAD -- . ':(exclude,glob,icase)**/.env*'  # my whole branch, pushed or not (fetch first)
git diff origin/<branch>...HEAD -- . ':(exclude,glob,icase)**/.env*'  # only the unpushed commits
git diff HEAD -- . ':(exclude,glob,icase)**/.env*'  # uncommitted work
```

New files git does not track are not in a diff: add their contents by hand (never an env file). The script refuses a pack over 120,000 bytes; split a larger change into parts that stand on their own.

Each reviewer answers NO ISSUES FOUND, or one line per issue:

```
FILE:LINE | SEVERITY (high/med/low) | <description> | <suggested fix>
```

A DETAIL section may follow, for me only. The owner sees the one-line fix.

## Handling findings

Never apply a suggested fix as given: I read the actual file and write the actual change.

- **High**: fix, unless I can show it is a false positive (say, guarded upstream).
- **Medium**: read the code in context. Fix if real; reject with a reason if they misread it.
- **Low**: mention to the owner and let them decide.

Then tell the owner in this shape, naming who raised each point. Do it even when both found nothing; never push silently.

```
Codex flagged N issues, Gemini flagged M (K raised by both).

ACCEPTED (fixing):
- file.py:42 [HIGH, both] <issue>. Fix: <my change>

REJECTED (with reasoning):
- file.py:103 [MED, Codex] <their point, and why it is wrong>

DEFERRED TO YOU:
- file.py:55 [LOW, Gemini] <suggestion>
```

## Round two, and when to stop

- Re-run tests after every fix. If a fix breaks a passing test, do not just reject the finding: work out which is wrong, the test, the suggested fix, or how I applied it. If unclear, run `dual-review ask` with a pack holding the question, the suggested fix and the failing output (one follow-up per finding, not counted as a round). Then decide and tell the owner.
- Round two is narrow. After the accepted fixes, run `dual-review round2` with this pack:

  ```
  === ROUND ONE ISSUES ===   (every issue, who raised it)
  === ACCEPTED AND FIXED ===
  === REJECTED, WITH REASONS ===
  === DIFF OF THE FIXES ===
  ```

  Each reviewer answers THUMBS UP, or THUMBS DOWN with what is still wrong in the same one-line format.
- Two rounds at most from each model. Anything still thumbs down goes to the owner, never to a third round.
