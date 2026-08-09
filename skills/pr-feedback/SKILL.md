---
name: pr-feedback
description: Use when a PR has unaddressed review feedback — the user says "address the review comments", "handle the PR feedback", or the pr skill's poller detects new comments on a task PR. Reads every in-scope human comment, implements the ones that are right (validated, plain-pushed), and replies to each one — a commit reference or reasoned pushback; no comment goes unanswered.
---

# Address PR Feedback

Take a PR's review feedback and leave every comment visibly addressed: changes
that are right get implemented, committed, and pushed with a reply pointing at
the fix; changes that aren't get a reply arguing the merits. This is a
**utility skill, not a lifecycle stage** (see
[`METHODOLOGY.md`](../../METHODOLOGY.md)) — the same posture as
`/adlc:pr-resolve-conflict`: it can run at any time, writes no card sections,
labels, or statuses, and does not invoke `/adlc:next`. It touches git and `gh`
only, and runs fully autonomously in both modes — no approval gate on triage,
code changes, pushes, or replies; the replies themselves are the review
surface the user comes back to.

**In-scope comments** are inline review-thread comments on the diff and plain
PR conversation comments, written by humans. Bot comments (`user.type ==
"Bot"`) and review summary bodies (the text submitted with an approve /
request-changes review) are out of scope and never replied to.

## Arguments

- `pr` (optional) — the PR URL, number, or head branch name. If omitted,
  use the open PR of the current branch (`gh pr view --json url`); if that
  finds nothing, ask the user which PR to work on — do not guess.

## Modes

The procedure is identical in both modes; only how the comment set arrives
differs.

- **Background mode** — dispatched by the post-merge poller `/adlc:pr` spawns
  when its comment watch fires (see [`skills/pr/SKILL.md`](../pr/SKILL.md)
  step 9). Fully unattended; the poller hands over the new comment IDs, which
  *are* the comment set.
- **Standalone mode** — invoked directly (`/adlc:pr-feedback`). Computes its
  own unaddressed set: in-scope comments with no PR-author reply after them in
  their thread (inline), or no quote-reply from the PR author (conversation).

## Workflow

1. **Confirm the PR is open.** Run
   `gh pr view <pr> --json state,headRefName,baseRefName,url,author`. A merged
   or closed PR ends the skill immediately with a report. Note the repo's
   `<owner>/<name>` and the PR number for the comment calls below.
2. **Determine the comment set.** Fetch both in-scope sources —
   `gh api repos/<owner>/<name>/pulls/<n>/comments` (inline review threads) and
   `gh api repos/<owner>/<name>/issues/<n>/comments` (conversation) — then
   filter to in-scope comments and narrow per the mode: the dispatched IDs
   (background) or the computed unaddressed set (standalone). An empty set is
   a clean outcome: report it and end without touching anything.
3. **Set up the workspace.** Never work in the main checkout
   (METHODOLOGY § 5). Run `git fetch origin` first. Reuse the task's existing
   worktree **only if** it is on the PR's head branch,
   `git -C <worktree> status --porcelain` is empty, and the branch is in sync
   with the remote head. Otherwise create a disposable one —
   `git worktree add .worktrees/feedback-<branch-slug> <head-branch>` — and
   remove it in step 8.
4. **Triage every comment on the merits.** Classify each into exactly one of:
   - **Implement** — the feedback is right, or a defensible improvement the
     author would reasonably accept. Being a reviewer request is not by itself
     a reason: a comment is implemented because it is correct, not because it
     exists.
   - **Push back** — the feedback is wrong, already handled, or a net
     negative. The reply must argue the technical merits — never performative
     agreement, never a dismissive brush-off.
   - **Defer** — the request changes scope, architecture, or a public
     contract (the repo's Ask First territory). With no one to ask in an
     autonomous run, the reply *is* the escalation: name it a scope decision
     and point it at a follow-up task — never implement it silently.

   A comment that is a question gets its answer in the reply; that alone can
   be the whole outcome.
5. **Implement the accepted changes.** Work in the workspace, grouping related
   comments into logical commits; each commit message names what feedback it
   addresses. Follow the consuming repo's own conventions (root `CLAUDE.md`)
   throughout.
6. **Validate, then push.** Run the smallest relevant set of the consuming
   repo's Validation Commands (root `CLAUDE.md`, per
   [`METHODOLOGY.md`](../../METHODOLOGY.md) § 3). If a change cannot pass
   validation, drop its commit and reclassify that comment as push-back with
   the failing output as evidence — never push red. Then run a plain
   `git push` — never `--force` or `--force-with-lease`. If the push is
   rejected non-fast-forward (someone pushed mid-run), discard the local
   commits and end this attempt — in background mode the next dispatch retries
   against the new head; in standalone mode re-run from step 1.
7. **Reply to every comment — exactly one reply each.**
   - Inline review comments: a threaded reply via
     `gh api repos/<owner>/<name>/pulls/comments/<id>/replies -f body=...`.
   - Conversation comments: a new issue comment that quotes the original
     (`> ...`) so the reply is unambiguous without threading.
   - Content by triage class: **implemented** → what changed and the commit
     SHA; **push-back** → the technical reasoning; **defer** → the scope
     decision it raises and where it goes next. Post replies only after the
     push, so every referenced commit is already on the remote.
8. **Clean up and report.** Remove any worktree created in step 3
   (`git worktree remove ...`). Report each comment with its outcome
   (implemented + SHA / pushed back / deferred / answered), the validation
   evidence, and whether the branch was pushed.

## Boundaries

- **Never** force-push or rebase — a plain push is always sufficient because
  nothing here rewrites pushed history.
- **Never** leave an in-scope comment without a reply — implemented, push-back,
  defer, or answer; the address contract is total.
- **Never** implement a scope-, architecture-, or contract-changing request
  from a comment — that is a defer reply, in every mode.
- **Never** push with failing validation, and never reply with a commit
  reference before that commit is on the remote.
- **Never** reply to bot comments or review summary bodies — out of scope.
- **Never** write card sections, labels, or statuses — this is a utility skill
  outside the lifecycle; the card is not this skill's concern.
- **Never** work in the main checkout, or in a dirty or out-of-sync worktree.

## Done when

Every in-scope comment has exactly one reply — implemented with its validated
commit pushed, push-back argued on the merits, a defer naming the scope
decision, or a direct answer — the PR branch holds only validated, plain-pushed
commits, and the report lists each comment with its outcome and evidence.
