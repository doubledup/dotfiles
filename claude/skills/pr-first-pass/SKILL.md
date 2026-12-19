---
name: pr-first-pass
description:
    Run full-review on a colleague's PR and post its MEDIUM and HIGH findings as one review of
    Conventional Comments, a first round of feedback entirely from Claude before the user's own
    review.
argument-hint: "<pr-url|pr-number> [--dry-run] [--in-place]"
disable-model-invocation: true
---

# PR First Pass

`/pr-first-pass <pr-url|pr-number> [--dry-run] [--in-place]`. Invoking it is the user's approval to
post; with `--dry-run`, print the drafted review and replies instead of posting them. `--in-place`
passes through to full-review, for a session already in a worktree, where its own worktree can't be
created.

## Guard

`gh pr view <pr> --json author,state,isDraft,isCrossRepository,headRefOid,url` and
`gh api user --jq .login`. Stop and say why when the PR is the user's own, not `OPEN`, a draft, or
from a fork. Also stop when `gh api --paginate repos/<owner>/<repo>/pulls/<n>/reviews` holds a
review by the user whose body starts with the marker line (below) and whose `commit_id` is
`headRefOid`: this head already has a first pass.

## Review

Run `/full-review <pr> [--in-place]`, which reviews in a worktree and brings the PR's Jira issues as
intent. If it stops or marks a source `FAILED`, post nothing and report why. Keep only the HIGH and
MEDIUM findings; with none, post nothing and tell the user, listing any LOW findings. The reviewed
head is full-review's target, not the Guard's `headRefOid`: the author may push in between, so use
it for every `git show`, permalink, and `commit_id` below.

## Existing feedback

Read what the PR already holds before drafting, so the author isn't told the same thing twice. One
call returns the review threads, review bodies and conversation comments, bots included:

```sh
gh api graphql -f owner=<owner> -f repo=<repo> -F number=<n> -f query='
query($owner: String!, $repo: String!, $number: Int!) {
  repository(owner: $owner, name: $repo) {
    pullRequest(number: $number) {
      reviewThreads(first: 100) {
        nodes {
          isResolved path line
          comments(first: 50) { nodes { databaseId author { login } url body } }
        }
      }
      reviews(first: 100) { nodes { author { login } url body } }
      comments(first: 100) { nodes { author { login } url body } }
    }
  }
}'
```

Match each finding to an earlier comment by its defect, not its path or line, since code moves
between pushes. The author's answer decides, before the thread's resolved state:

- Still open with no fix claimed: reply in that thread, so the defect keeps one thread. The reply
  backs the point in a sentence, with Draft's label and decorations so its severity carries, and
  adds only what the thread doesn't hold yet. It carries no suggestion block, since a suggestion
  applies to the lines a comment is on and a reply has only the thread's: give a fix in prose, with
  a permalink. Skip it when the user wrote the earlier comment or has already answered it. An
  earlier comment that takes no replies (a review body, a conversation comment) gets the same text
  in the review body, linking it.
- Declined by the author with a reason: don't post what they answered, since pressing it is the
  user's call. Anything beyond it posts as a new comment, linking the earlier comment.
- Answered as fixed, or resolved with no reason given, yet it holds at the reviewed head: post it as
  a new comment, linking the earlier comment.

A finding that matches several earlier comments is handled once: a decline in any of them decides,
and otherwise the first bullet that fits, in the oldest thread it fits.

With nothing left to post or reply to, end as Review does for no findings, adding the findings left
out as Report lists them. If the call fails, post nothing and report why.

## Draft

Load `authored-voice` and follow its review-comment rules, with these choices. One comment per
finding:

- Label by kind of finding: `issue` for a defect, `todo` for a small, mechanical addition,
  `suggestion` for a better alternative, `question` for a finding the review couldn't verify and has
  no fix for (a finding with a fix keeps its label and asks its Open question in the text), `chore`
  for a task outside the code (a deploy or config step).
- Decorations: `blocking` for HIGH, none for MEDIUM; a domain decoration where one fits (`security`
  for a security-review finding, `test` for a test gap); `claude` last.
  `issue (blocking, security, claude): ...`
- Text: the claim as the subject, then one or two sentences on why it matters and the fix. The
  finding's Now/Example/Fix is written for a reader who hasn't seen the diff; the author has, so add
  the walk-through only when the mechanism isn't plain from the line. Use a suggestion block when
  the fix is a few lines, reading the lines it replaces with `git show <reviewed head>:<path>`,
  since full-review's worktree is gone and the working tree holds another revision. Permalinks pin
  the reviewed head; a finding about a Jira issue links it, using the PR body's existing link, or
  names the key alone when the body has none.
- Anchor each comment to its line on the diff's RIGHT side (`start_line` too for a range). A finding
  outside the diff's hunks, or with no file location (a scope gap against a Jira issue), goes in the
  review body instead, with a permalink when it has a location, since GitHub rejects inline comments
  there.

The review body opens with the marker line `Claude first pass, ahead of my own review.`, then any
findings that couldn't be anchored and any backing for an earlier comment that takes no replies. The
marker is true here because the user hasn't read the drafts, so it overrides the usual rule against
a "drafted by Claude" line. The VERDICT and Sources line are review-process notes for the user, not
the author, so they stay out of the body.

## Post

Write the payload to a file in a fresh `mktemp -d` scratch directory and post it with
`gh api repos/<owner>/<repo>/pulls/<n>/reviews --input <file>`: `commit_id` is the reviewed head,
`event` is always `COMMENT` (approving or requesting changes is the user's own review), `body`, and
`comments` as `{path, line, side, body}`, plus `start_line` and `start_side` for a range, so a
multi-line suggestion replaces the whole range. A bad anchor fails the whole request (HTTP 422) and
posts nothing. On a 422, if the PR's `headRefOid` is no longer the reviewed head, stop and report
that the author pushed; otherwise recheck each anchor against the hunks in `gh pr diff <pr>`, move
any outside them into the body, and post once more. A second failure stops and reports.

Then send each reply with
`gh api repos/<owner>/<repo>/pulls/<n>/comments/<id>/replies --input <file>`, a `{body}` payload,
where `<id>` is the `databaseId` of the thread's first comment: GitHub takes a reply only on a
thread's top-level comment. The review posts even with no comments of its own, when every finding is
a reply, since its marker is what the Guard reads. A reply that fails is reported with its text,
since the Guard stops a rerun on this head.

## Report

The review's `html_url`; full-review's VERDICT; the count of comments by label; the replies sent,
each with its `html_url`; the findings left out, each with the earlier comment's `url` and, when the
author declined it, their reason; any reduced coverage on full-review's Sources line
(`jira unavailable`, `/security-review` `partial` or `no coverage`); and the LOW findings for the
user's own pass.

After posting (or printing the `--dry-run` drafts), read `~/.claude/skills/i-have-adhd/SKILL.md` and
shape this report by it, or the Review step's nothing-posted message when that ends the run. Every
LOW finding stays listed. Its persistence doesn't carry past that message: return to the session's
usual style without a confirmation line, unless the mode is still active (turned on with
`/i-have-adhd` and not since turned off).
