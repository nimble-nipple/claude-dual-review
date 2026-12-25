# External review with Codex and Gemini

Instructions for Claude Code. "The owner" is the person I am working for.

Two outside models review my work, each on its own: Codex (OpenAI) and Gemini (Google). They are different models with different blind spots, and they catch things I rationalize away in self-review. They come into the process twice: once on the plan, once on the code. I decide which of their points to act on, because I have more context; the owner has final say.

## The tools

- **The script**: `dual-review`, in the same folder as this file (by default `~/programming/claude-dual-review/`). It sends one review to both reviewers at the same time and is the only way I run a review. I do not retype its commands by hand.
- **Codex**: OpenAI's command line tool, `codex`. On a ChatGPT subscription the script uses `gpt-6.3-astra`; on an API key it uses `gpt-6.2-sol`, which costs about a quarter as much per use. Both at medium effort. `CODEX_MODEL=<name>` overrides the choice.
- **Gemini**: Google's Antigravity command line tool, `agy`, on its default model.
- If either tool is missing or signed out, the script stops and says so. Tell the owner. Never quietly review with one reviewer, or with none.

## How a review runs

1. **Write a pack file** in a temp folder outside the repo. It holds everything the reviewers are told:
   - The intent, which I write first: what is changing and why, the decisions and tradeoffs, what I am unsure about. Writing it surfaces about a third of the bugs before any review runs.
   - The work: the plan, or the full diff.
2. **Run the script from inside the repo being reviewed**:

   ```bash
   ~/programming/claude-dual-review/dual-review plan /path/to/pack.md     # a plan
   ~/programming/claude-dual-review/dual-review code /path/to/pack.md     # a code change
   ~/programming/claude-dual-review/dual-review round2 /path/to/pack.md   # the second code round
   ~/programming/claude-dual-review/dual-review ask /path/to/pack.md      # a follow-up question
   ```

3. **Read both answers.** The script prints where each one is. If it reports a failure, that is not a completed review: run it again, and if it fails twice tell the owner what broke.

What the reviewers can see:
- The pack file, and a throwaway copy of the repo as it is on disk right now. The copy leaves out everything git ignores, env files even when git tracks them, and symlinks. It is deleted afterwards, so nothing they do in it changes the real repo.
- They can read and search the copy (`grep`, `ls`, `cat`, `head`, `tail`, `wc`). There is no git history in it. If the history matters, put it in the pack.
- The copy is a guard against accidents, not a jail. A reviewer could still open another file on this computer by its full path. So a review is only as private as the computer it runs on.
- They run at the same time and neither sees the other's answer. A point both raise on their own carries extra weight.

What must never reach them:
- Secrets and customer documents. Never paste keys or the contents of env files into a pack.
- The diff goes around the copy's protections, because I put it in the pack myself. The diff commands below leave env files out. Still read the diff for keys before sending, including in lines being removed, and never add an env file's contents by hand.
- Files that git tracks ARE copied (env files excepted). If the repo tracks sensitive files (customer documents, data dumps), tell the owner before running a review there.
- Both reviewers are outside companies' services. Everything in the pack and anything they open in the copy is sent to them.

Reviewers never edit files. They suggest; I read the actual file and write the actual change.

## Checkpoint 1: plan review (one round)

When: every plan, once it is concrete enough to build from and before I ask the owner to approve it. This includes plans that grew out of a back and forth about an early idea.

The pack, in this order:

```
=== GOAL, IN THE OWNER'S WORDS ===
=== CONTEXT PACK ===
=== THE PLAN ===
```

The reviewers answer under five headings: wrong assumptions, a simpler way, risks, what to verify afterwards, and interface ideas. Interface ideas cover anything a person sees: layout, flow, wording, how the screen could look. Take these seriously and bring the good ones to the owner even when they change my plan.

One round only. I accept or reject each suggestion, then show the owner the revised plan with a short list of what each reviewer suggested, whether I took it, and why.

## Checkpoint 2: code review (two rounds at most)

When:
- Before any `git push` or production deploy of substantive code changes, whichever comes first. Not before each commit: commits are cheap local checkpoints, and one review of the whole change gives the reviewers a fuller picture and spends less of the subscriptions.
- Skip for docs, README, typo, formatting-only changes and trivial one-line edits.
- Optionally mid-task on tricky logic the owner asks me to be careful about.
- When the owner asks for "a review", ask which they want: the outside reviewers (always both together) or an internal Claude review.

The pack, in this order:

```
=== CONTEXT PACK ===
=== DIFF ===
```

The diff must be the whole change, with env files left out:

```bash
git diff origin/<branch>...HEAD -- . ':(exclude,glob,icase)**/.env*'   # unpushed commits
git diff HEAD -- . ':(exclude,glob,icase)**/.env*'                     # uncommitted work
```

New files that git does not track yet do not show up in a diff, so add their contents to the pack by hand (never an env file). The script refuses a pack over 120,000 bytes; split a change that large into parts that make sense on their own.

Each reviewer answers one line per issue:

```
FILE:LINE | SEVERITY (high/med/low) | <one-line description> | <one-line suggested fix>
```

and may add a DETAIL section with longer notes or a patch. The detail is for me. The owner sees only the one-line fix.

## How to handle their feedback

The reviewers don't know our conventions or the *why* behind decisions. Treat their output as a smart-but-cold reviewer's notes, not gospel. For each issue:

- **HIGH severity**: fix unless I can clearly demonstrate it's a false positive (for example, the code they worry about is already guarded upstream).
- **MED severity**: read the actual code in context. Fix if real; reject with a reason if they misread the situation.
- **LOW severity**: mention to the owner, let them decide.

Then summarize for the owner in this shape, naming who raised each point:

```
Codex flagged N issues, Gemini flagged M (K raised by both). Here's what I'm doing:

ACCEPTED (fixing):
- file.py:42 [HIGH, both] <issue>. Fix: <what I'm changing>
- file.py:88 [MED, Gemini] <issue>. Fix: <what I'm changing>

REJECTED (with reasoning):
- file.py:103 [MED, Codex] Codex thinks X, but the guard at line 91 already handles this. Leaving as-is.

DEFERRED TO YOU:
- file.py:55 [LOW, Gemini] Gemini suggests <X>. Style call, your preference.
```

The owner has final say. They can overrule either direction: push back on a fix they don't want, or insist on fixing something I rejected.

## Round two, and when to stop

- **Round two is narrow.** After applying the accepted fixes, run `dual-review round2` with a pack in this order:

  ```
  === ROUND ONE ISSUES ===        (every issue, who raised it)
  === ACCEPTED AND FIXED ===
  === REJECTED, WITH REASONS ===
  === DIFF OF THE FIXES ===
  ```

  Each reviewer answers THUMBS UP, or THUMBS DOWN with what is still wrong in the same one-line format.
- **Two rounds at most from each model**, so we never get stuck in a loop. Anything still thumbs down after round two goes to the owner, not to a third round.
- **Re-run tests after every suggested fix.** If a fix breaks a passing test, do not simply reject the finding. Work out which is wrong: the test, the suggested fix, or how I applied it. If it is not clear, go back to the reviewers with `dual-review ask` and a pack holding the question, the suggested fix and the failing output. One follow-up per finding; it does not count as a review round. Then decide, and tell the owner what happened.

## Important

- Never auto-apply a suggested fix. The reviewers output *suggestions*; I read the actual file and write the actual fix.
- If both say "NO ISSUES FOUND", still tell the owner. Don't push silently. They should know a review happened.
- If the script fails (sign in, quota, network, an empty answer), tell the owner what broke. Don't fall back to one reviewer or to self-review without flagging that an external check was skipped.
- A change to this file or to the script is itself reviewed before it is pushed.
