---
name: re-review
description: 'Follow-up review of a merge request / pull request that was already code-reviewed earlier in this session: checks whether the author pushed fixes since that review, verifies each fix against the original finding, and reports what was fixed and how, what is still open, and how much is left. Also picks up unresolved review threads on the MR. Use whenever the user asks to re-check, re-review or follow up on an MR you reviewed before — "podívej se, jestli to opravil", "zkontroluj opravy", "re-review", "co z review zbývá", "už jsou tam fixy?", "is the feedback addressed", "check the MR again" — even if they don''t say the word review.'
---

# Re-review

A follow-up to a code review done earlier in this session. The question the user is asking is not "is this MR good?" (that was the first review) but "**what happened to my findings?**". Answer exactly that: which findings were addressed, whether each fix is actually right, and what is still open.

Keep the scope tight. You are verifying fixes, not running a second full review — a fresh full review buries the answer under new nitpicks and makes the "how much is left" number meaningless. The one exception is problems the fixes themselves introduce (see step 5).

## 1. Recover the baseline

Everything you compare against comes from the earlier review in this conversation:

- **The findings.** List every finding from the earlier review as a numbered list, keeping its original wording, file and line. If the review had sections (e.g. Standards / Spec), keep that grouping — the user remembers findings that way.
- **The reviewed commit.** The SHA the review looked at: look for `git rev-parse`, `git log`, `glab mr view` or diff output from that review. If only a branch name is visible, use the newest commit you can see in that review's output.
- **The MR.** IID / URL and branch.

If there was no earlier review in this session, say so and stop — offer to run a normal code review instead. Don't reconstruct findings from memory or guess them; the whole value of this check is comparing against what was actually said. If the findings exist but the reviewed SHA can't be recovered, say so and fall back to the commits pushed after the review's timestamp (MR system notes "added N commits" carry timestamps).

## 2. Pull in open review threads

Fetch the MR discussions so feedback from other reviewers (or your own posted comments) isn't missed. On GitLab:

```bash
glab api --paginate "projects/<url-encoded-project>/merge_requests/<iid>/discussions" | jq -s 'add'
```

Always `--paginate` (pages cap at 100 — exactly 100 results means you truncated). Keep threads that are `resolvable`, not `resolved`, and whose first note is a `DiffNote`. Merge them into the findings list, marking the source (`review` vs `thread @author`) and deduplicating against your own findings. On GitHub use `gh api` on the PR review comments instead.

Also read **replies** in threads that match your findings: an author answering "won't fix, because…" or "fixed in abc123" is part of the answer.

Never resolve threads or post comments — the reviewer resolves threads, and this skill only reports in the chat.

## 3. Did anything change?

```bash
git fetch origin <branch>
glab mr view <iid> --output json | jq -r '.sha'      # current MR head
git log --oneline <reviewed-sha>..origin/<branch>
```

- **No new commits and no new thread replies** → report that nothing changed since the review (name the reviewed SHA and when it was pushed), restate how many findings are open, and stop. Don't re-verify anything — nothing could have changed.
- **Local branch ahead of the remote**, or uncommitted changes in the checkout, while the remote is unchanged → say the fixes look like they exist locally but aren't pushed; that's not the same as "fixed in the MR".
- **History was rewritten** (`git merge-base --is-ancestor <reviewed-sha> origin/<branch>` fails — rebase or force-push) → you can't diff the commits directly. Compare the change itself with `git range-diff <old-base>..<reviewed-sha> <new-base>..origin/<branch>`, or diff both versions against their merge-base, and mention the rebase in the report.

## 4. Verify each finding

The fix delta is `git diff <reviewed-sha>..origin/<branch>`, but judge each finding against **the current code at its location**, not just the delta: a fix can land in a different file than the finding pointed to, and code the delta doesn't touch can still be fine or still be broken.

Give each finding exactly one status:

| Status       | Meaning                                                                                                                          |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| ✅ Fixed     | The problem is gone and the fix is sound.                                                                                        |
| 🟡 Partially | Some of it is addressed (one of several call sites, symptom patched but cause remains, test missing that the finding asked for). |
| ❌ Not fixed | Code at that place is unchanged, or the change doesn't address the finding.                                                      |
| 💬 Disputed  | Not changed, but the author replied with a reason. Quote it briefly and say whether the reason holds.                            |
| ⚪ Obsolete  | The code the finding was about was removed or rewritten so the finding no longer applies.                                        |

For every ✅ and 🟡, say **how** it was fixed in one line (what changed, which commit) — the user wants to know the approach, not just a checkmark. A fix that only silences the symptom (casts, a special case in the consumer, a disabled lint rule) while the cause stays is 🟡, not ✅; explain what the root-cause fix would be.

Claim only what you checked: a status needs a line you read (cite `file:line`) or a command you ran. If a finding is about behaviour and a cheap targeted test exists, run it rather than reasoning about it. If you couldn't verify something, say so instead of guessing a status.

## 5. Look at what the fixes introduced

Read the fix delta once more for problems the fixes themselves added: a regression next to the fix, a broken test, a new hack. Report these separately as **new findings** — only from the delta, not from code that was already there at review time (that would be a second full review).

## 6. Report

Answer in the user's language. Lead with the count, then the details:

```
**Re-review !<iid>** — reviewed <short-sha>, now <short-sha> (<N> new commits)

**<fixed> of <total> fixed**, <partial> partially, <open> still open, <disputed> disputed, <obsolete> obsolete.

### Fixed
1. <finding, short> — <how it was fixed> (`file:line`, <commit>)

### Partially fixed
2. <finding> — <what's done> / <what's missing>

### Still open
3. <finding> — <why it's still a problem> (`file:line`)

### Disputed
4. <finding> — author: "<reply>" — <your take>

### New findings in the fixes
- <problem> (`file:line`)

**Left to do:** <one or two sentences: what blocks approval, what's optional>.
```

Drop empty sections. Keep each line short — the user already knows the findings, they need the delta. For the "nothing changed" case the whole report is two or three lines.
