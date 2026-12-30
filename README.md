# claude-dual-review

Two outside AI models check Claude Code's work before it ships: once on the plan, once on the code.

```
you ask  ->  Claude drafts a plan  ->  Codex + Gemini review it  ->  you approve
         ->  Claude builds it      ->  Codex + Gemini review it  ->  push
```

Claude Code is good at building. It is less good at spotting its own mistakes, the same way a writer misses their own typos. Codex (OpenAI) and Gemini (Google) are different models with different blind spots, so they catch different things. This repo is the process Claude follows to use them, plus one small script that runs both at once.

## What is in here

| File | What it is |
|---|---|
| `PROCESS.md` | The rules Claude follows: when to ask for a review, what to send, how to handle the answers, when to stop. Claude Code loads this file as instructions. |
| `dual-review` | A script that sends one review to both reviewers at the same time and saves both answers. |
| `prompts/` | The exact wording each reviewer gets: plan review, code review, the second code round, and a follow-up question. |

## How it works

- **Plan review, one round.** Before you approve a plan, both reviewers read it and answer: wrong assumptions, a simpler way, risks, what to verify, and interface ideas. Interface ideas cover anything a person sees: layout, flow, wording, how a screen could look.
- **Code review, two rounds at most.** Once per deploy, both reviewers read the whole change and flag issues as high, medium or low. Claude decides which to fix, because it has the most context, and tells you what it accepted, what it rejected and why. A second round gives a thumbs up or down on the fixes. Anything still unresolved goes to you, never to a third round.
- **Independent.** The reviewers run at the same time and never see each other's answers. An issue both raise on their own is worth extra attention.
- **Working on a copy.** The reviewers get a throwaway copy of your repo, without anything git ignores and without `.env` files. What they do in the copy never reaches your real files. They can only read and search it (`grep`, `ls`, `cat`, `head`, `tail`, `wc`). The copy has no git history, so Claude puts any history that matters in the pack.
- **The reason first.** Before sending anything, Claude writes down what is changing and why, the tradeoffs, and what it is unsure about. Writing that note surfaces about a third of the bugs before any review runs.
- **One code review per deploy, not per chat or per commit.** Each chat commits to its own branch without a review. The chat that ships merges every ready branch and runs one review of the whole change, which gives the reviewers a fuller picture and spends far less of the subscriptions.

## Setup

You need a Mac, [Claude Code](https://claude.com/claude-code), [Homebrew](https://brew.sh), and accounts for the two reviewers. (The script is plain bash and should run on Linux too, but that is untested and the install commands below are for a Mac.)

1. Install the two reviewers and sign in:

   ```bash
   brew install --cask codex
   ```

   ```bash
   brew install --cask antigravity-cli
   ```

   ```bash
   codex login
   ```

   ```bash
   agy login
   ```

2. Get this repo:

   ```bash
   git clone https://github.com/nimble-nipple/claude-dual-review.git ~/programming/claude-dual-review
   ```

3. Tell Claude Code to load the process. Add this line, on its own, to `~/.claude/CLAUDE.md` (create the file if it does not exist):

   ```
   @~/programming/claude-dual-review/PROCESS.md
   ```

   If you cloned somewhere else, use that path in the line above, and tell Claude where the script is.

4. Start a new Claude Code session and ask: "What is your review process before pushing code?" It should describe the two checkpoints.

To update later:

```bash
git -C ~/programming/claude-dual-review pull
```

To remove it, delete the line from `~/.claude/CLAUDE.md` and delete the folder.

## Using the script yourself

Claude runs it for you, but you can run it by hand. From inside the repo you want reviewed:

```bash
~/programming/claude-dual-review/dual-review code /path/to/pack.md
```

The first word is `plan`, `code`, `round2` or `ask`. The pack file is a plain text file with what you want reviewed: a short note on what changed and why, then the plan or the diff. `PROCESS.md` shows the layout. The script prints where each answer was saved.

## Models

- Codex: `gpt-6.3-astra` when signed in with a ChatGPT subscription, `gpt-6.2-sol` when signed in with an API key (about a quarter of the cost per use). Set `CODEX_MODEL=<name>` to choose another.
- Gemini: whatever model `agy` uses by default.
- Effort: both run at high for a plan review and at medium for code reviews, second rounds and follow-up questions, which takes about half the time and allowance.

## What gets sent where

Codex and Gemini are outside services. Each review sends them the pack file, and they can open any file in the copy of your repo.

- **In the copy:** every file git tracks, plus new files git does not ignore.
- **Never in the copy:** files git ignores, `.env` files (even tracked ones), and symlinks.
- **The pack is yours to check.** A diff you paste into the pack is sent as it is. If it touches a file with keys in it, the keys go too.
- **Not a jail.** The copy stops a reviewer from stumbling on your secrets or changing your files. It does not stop a reviewer from opening another file on your computer by its full path, and the tools do not offer a way to prevent that. Run reviews on a computer you would trust these tools on anyway.
- **Sensitive tracked files.** If your repo tracks things like customer documents, do not run a review there until you have dealt with that.
- **Shared computers.** The pack is passed to Gemini as a command argument, which other users of the same machine may be able to see while it runs.

## Troubleshooting

- **"FAILED (empty answer)" for Gemini.** In one-shot mode Gemini cannot ask permission, so a command outside its short allowed list ends its run with nothing. Run the review again. The file named in the message holds the reason.
- **"codex is not signed in" or "agy is not signed in".** Run `codex login` or `agy login`.
- **"the review is N bytes; the limit is 120000".** The change is too big to send in one go. Split it into parts that make sense on their own.
- **Claude does not seem to know the process.** Check that the `@` line in `~/.claude/CLAUDE.md` is on its own line and not inside backticks, then start a new session.
- **The `gemini` command.** Google retired it for subscription sign in on June 18, 2026. `agy` is its replacement.

## License

MIT. See `LICENSE`.
