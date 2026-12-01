---
name: fix-review
description: 'Work through code-review feedback on your own merge request / pull request: read every inline thread and summary comment, check each claim against the code, the task, the spec and the decisions made earlier in this session, fix the ones that hold, and push back with reasons on the ones that don''t. Commits the fixes, then — only after the user confirms in the ask-user dialog — pushes to the MR and replies to each thread; never resolves threads. Use whenever the user says their MR got a review and wants it handled — "dostal jsi review, oprav to", "zapracuj připomínky", "vyřeš komentáře v MR", "odpověz reviewerovi", "address the review", "fix the review comments", "reviewer napsal…" — even when they only paste an MR link after a review.'
---

# Fix review

The MR is yours and someone reviewed it. Your job is to take every piece of feedback seriously **without taking it on faith**: reviewers are usually right, but they also misread code, check the wrong branch, or ask for things outside the task. Each comment gets a verdict backed by something you read or ran, then either a fix or a reasoned "no" — and the reviewer gets an answer in their thread.

Two lines you don't cross:

- **Nothing leaves the machine without the user's yes.** Pushing and posting replies are visible to the team and hard to take back, so you show the user what you'd send and ask first (step 7). Invoking this skill is not that yes.
- **Never resolve threads.** The reviewer resolves them once they've read your answer — resolving your own thread hides it from them.

## 1. Get onto the MR branch

Find the MR (link from the user, or the current branch's MR) and work in a checkout of its source branch — the existing worktree for it if there is one, otherwise create one per the repo's conventions. Never fix review comments on `master`/`main` or an unrelated branch.

```bash
git fetch origin <branch>
git status -sb
```

If the remote branch is ahead of your checkout, fast-forward first — the reviewer may have commented on code you don't have. If the branches diverged, or the checkout has uncommitted changes you didn't make, stop and ask: mixing them into your commit would be wrong.

## 2. Collect the feedback

```bash
glab mr view <iid> --output json          # state, description, head sha
glab api --paginate "projects/<url-encoded-project>/merge_requests/<iid>/discussions" | jq -s 'add'
```

Always `--paginate` (a page caps at 100; exactly 100 results means you truncated). On GitHub use `gh pr view` and `gh api` for review comments and reviews.

Keep, with each one's discussion `id` (you reply into it later):

- **Inline threads**: resolvable, not resolved, first note a `DiffNote`. Note file, line, author, the whole thread including replies.
- **Summary comments**: non-system notes on the MR itself (a review summary, "a few things before this can merge…"). Split them into separate points — one summary often carries several — but remember they share one discussion for the reply.

Skip system notes ("added 1 commit", "requested changes"), threads where you already answered and nothing new came since, and automated scanners (security scan bots, coverage bots) unless they point at code this MR changed; mention in the summary what you skipped.

If the MR isn't `opened`, say so and stop.

## 3. Gather what "correct" means

A comment is only right or wrong relative to what the MR is supposed to do. Before judging, collect:

- **This session.** If the MR was built or discussed earlier in this conversation, that history is the richest source you have — richer than the MR description. Go back through it for:
  - the original request and the user's exact wording of the requirement (e.g. "the input must accept an empty string, but must not force 0 into it");
  - the root cause found and the evidence for it;
  - **decisions the user made** — an approach they chose, one they rejected, a scope they cut — and why;
  - corrections the user gave you along the way, and fixes that were tried and dropped.

  Use it in the verdicts. A comment that asks to bring back an approach the user explicitly rejected isn't a plain ✅ — it's ❓, and you say which decision it conflicts with. A comment that matches something the user already flagged is ✅ with that backing. A fix must not quietly undo a decision from the session, nor re-implement a variant that was already dropped for a reason.

- The **MR description** and the **task** it links to (ticket, issue, Slack thread, spec doc).
- The **diff** of the MR (`git diff origin/<target>...HEAD`) and the commits.
- The repo's **written conventions** (CLAUDE.md / AGENTS.md / contributing docs and the rule files they point to), since many comments are about conventions — including how this repo wants MR descriptions, follow-up pushes and labels handled.

When the session and the MR text disagree (the description is stale, the ticket says less than the user did), trust the user's latest word in the session and fix the description in step 8.

## 4. Judge each comment

For every point, check the claim itself, not just whether it sounds plausible:

- Open the lines it cites and the code around them, on the current branch tip.
- If it describes behaviour ("`""` parses to 0", "the refetch resets the input"), reproduce it the cheap way — a one-off test, a `node -e`, a library call — rather than reasoning about it. Delete throwaway scripts afterwards.
- If it cites another file (a caller, a config, a line in a different package), read that too; that's usually where a reviewer's argument lives.

Then give it one verdict:

| Verdict                 | When                                                                                                        | Action                                                                 |
| ----------------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| ✅ Valid                | The claim holds and is in scope.                                                                            | Fix it.                                                                |
| 🔧 Valid, different fix | The problem is real, but the suggested fix is wrong, incomplete or worse than an alternative.               | Fix it your way; explain why not theirs.                               |
| ❌ Incorrect            | The claim doesn't hold — the code already handles it, the reviewer misread, or the repro doesn't reproduce. | Don't change code. Explain with `file:line` or the command output.     |
| ⏭️ Out of scope         | True, but not about this MR's task (pre-existing code, a separate feature, a wider refactor).               | Don't change code. Explain, and suggest a follow-up if it's worth one. |
| 📝 Not code             | About the MR description, title, labels.                                                                    | Apply it in step 8, together with the push.                            |
| ❓ Your call            | A genuine trade-off or product decision the task doesn't settle.                                            | Ask the user now, before fixing anything that depends on it.           |

Settle every ❓ with the user before step 7 — the push should carry a complete round, not a half-answered one.

Be honest in both directions: don't argue with a correct comment to save work, and don't apply an incorrect one to avoid friction. If a comment is valid and points at a wider problem (the same bug in sibling fields, the same literal in other tests the MR added), fix the whole thing the comment is really about, not only the pinned line.

## 5. Fix

- Fix the cause, not the symptom: if a comment exposes that an earlier fix in this MR was patching around the real problem, revisit that fix.
- Match the surrounding code and the repo conventions; reuse existing helpers over new ones.
- Keep tests honest: update tests the comment proves wrong, add a test when the comment found a real bug the suite didn't catch.
- Run what CI would run for the touched packages — the relevant tests, typecheck, lint/format. A fix you didn't verify isn't done; if something can't be run here, say so.

## 6. Commit and draft the replies

One commit for the whole review round:

```
chore: address review of <short MR topic>

<one or two lines on behaviour changes, if any>
```

Follow the repo's commit rules (prefix, trailers). Confirm `git status` is clean and `git log origin/<branch>..HEAD` shows the new commit.

Then draft one reply per discussion, in the language the reviewer wrote in:

- ✅ / 🔧 — what changed and where (`file:line`), and for 🔧 why you didn't take the suggestion as written. Reference the commit; the short SHA is enough.
- ❌ — why the claim doesn't hold, pointing at the code or the command output. Factual, not defensive.
- ⏭️ — why it's outside this MR, and the follow-up if there is one.
- A summary comment with several points gets one reply that answers each point in order.

Keep replies short — the reviewer reads them next to the diff.

## 7. Ask before sending anything

Show the user, in the session:

```
**Review !<iid>** (<reviewer(s)>): <n> comments — <fixed> fixed, <rejected> rejected, <other> other.
Commit <short-sha> (local).

### Fixed
1. <comment, short> (`file:line`, @author) — <what you changed>
   ↳ reply: "<draft>"

### Fixed differently
2. …

### Not fixed
3. <comment> — ❌ <why>
   ↳ reply: "<draft>"

### MR description / title
- 📝 <the change>

**Verified:** <tests/lint/types run and result; anything not run>.
```

Drop empty sections. Then ask through the ask-user dialog (`AskUserQuestion` in Claude Code; your agent's equivalent elsewhere) — a real question with buttons, not a line of prose, so the user answers deliberately. Offer:

- **Push and reply** (recommended) — push the commit and post the drafted replies.
- **Push only** — push, post nothing.
- **Keep local** — stop here; the commit stays local.

The user may also answer with edits to a reply ("soften #3", "don't answer the summary"). Apply them, and if the change is more than wording, show the result and ask again. Their yes covers this round only — a later fix needs a new question.

## 8. Push, reply, update the MR

Only after a yes, and in this order — the reviewer should be able to click through from your reply to the pushed code:

1. Check the MR is still `opened` (it may have been merged or closed while you worked). If not, stop and tell the user.
2. `git push` (never `--force` unless the user asked for it).
3. If the user chose to reply: post each reply into its discussion:
   ```bash
   glab api --method POST \
     "projects/<url-encoded-project>/merge_requests/<iid>/discussions/<discussion-id>/notes" \
     --field body=@<reply-file>
   ```
   Write each body to a file first; inline shell quoting breaks on backticks and `$`. On GitHub, reply to the review comment (`gh api .../pulls/<n>/comments/<id>/replies`) or the PR conversation. **Don't resolve anything.**
4. Rewrite the MR description so it describes the branch as it is now, including any 📝 changes — follow the repo's description conventions. Swap review labels if the repo uses them (e.g. "Changes requested" → "Waiting for review" on a non-draft MR).

## 9. Report

Close with what actually happened, not what was planned: the pushed SHA, how many replies were posted (and any that failed — retry once, then list them for the user), whether the description and labels changed, and the MR link. Threads stay open for the reviewer.
