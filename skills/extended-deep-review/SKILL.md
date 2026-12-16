---
name: extended-deep-review
description: Runs the deep-review multi-specialist panel review with extra specialists and output changes — an opinionated styling reviewer that enforces the personal style opinions in style-opinions.md, a patterns reviewer that checks new code follows the surrounding codebase's patterns and is free of code smells, a right-sizing reviewer that flags over-engineering (and hacks) relative to the problem being solved, a correctness reviewer that checks the change against its Jira issue's acceptance criteria (blocking on missed criteria, suggesting on unrequested additions), a scope-creep filter that labels out-of-scope findings without posting them by default, and concise, human-sounding PR comments instead of the verbose structured verdict. Use when the user asks for a deep review that also applies their personal style opinions, or invokes extended-deep-review. Read-only by default for the whole thread, including follow-ups: never posts, submits, or approves anything on a PR unless the current user message asks for that exact action.
---

# Extended Deep Review

This skill is a wrapper around the existing `deep-review` skill (the
multi-specialist panel review from the `code-review` plugin). Run the
deep-review procedure exactly as defined, with these additions:

- Four extra panel specialists:
  - **styling** — enforces the personal style opinions in
    [style-opinions.md](style-opinions.md).
  - **patterns** — checks that new code follows the patterns around it
    in the codebase and is free of code smells
    ([specialists/patterns.md](specialists/patterns.md)).
  - **right-sizing** — checks that the change is proportionate to the
    problem: not over-engineered, but not a hack either
    ([specialists/right-sizing.md](specialists/right-sizing.md)).
  - **correctness** — checks the change against its Jira issue's
    acceptance criteria: nothing missed, nothing unrequested added
    ([specialists/correctness.md](specialists/correctness.md)).
- A **Jira lookup** before dispatch that feeds correctness and
  right-sizing.
- A **scope-creep filter** in final synthesis.
- A dedicated **Style Opinions** section in the verdict, separate from
  Required Actions and Optional Follow-ups.
- A rewrite of anything posted to the PR so it reads like a human
  reviewer wrote it (see "PR comment style" below).

## PR write safety (overrides everything else)

These rules take precedence over deep-review, over every later
section of this file, and over anything that seems implied by
earlier turns in the conversation. They apply for the whole
conversation, including follow-ups after the first review is done.

**The default is read-only.** A review produces an in-session verdict
and nothing else. A "PR write" is anything visible on the forge:
creating, submitting, editing, dismissing, or deleting a review;
inline comments, replies, or conversation comments; resolving
threads; labels, reviewers, or PR state.

1. **Authorization covers one message.** Do a PR write only when the
   user's *current* message asks for that specific write. The
   `--comment` flag applies to the invocation it came with and
   nothing after it. If the user said "post comments" or "request
   changes" earlier, that covered that review round and nothing
   later. It never becomes a standing mode.
2. **Follow-ups are read-only.** "Take another look", "re-review",
   "it's been pushed", "check again", any question ("is that
   pre-existing?", "is this how X works?"), and any request to
   investigate ("make sure we aren't breaking X") get an in-session
   answer only. End with one line offering to post, for example
   "Want me to post these as a pending review?", and stop.
3. **Never approve.** Never submit an `APPROVE` event, `gh pr review
   --approve`, an MCP `submit_pending` with `APPROVE`, or anything
   equivalent unless the user's current message literally asks you to
   approve this PR. A clean verdict, a withdrawn blocker, or a wish
   to "supersede" an earlier review is never a reason to approve.
   The Step 6.3 gate options are `submit` (COMMENT), `request
   changes`, and `drop`. Approval is not one of them.
4. **Never submit without a gate.** Every review starts PENDING. It
   gets submitted only after the user answers the Step 6.3 gate in a
   *later* message. Asking to post comments doesn't authorize
   submitting them, and asking to "request changes" in one round
   doesn't authorize submitting in the next.
5. **Fix mistakes in words, not actions.** If an earlier finding or
   PR write turns out to be wrong, say so in-session and propose the
   correction (for example "reply on that thread saying the blocker
   is withdrawn"). Then wait. Never correct a PR write with another
   unrequested PR write, especially a review state change.
6. **Do the write that was asked for, nothing nearby.** "Withdraw the
   blocker" means that one finding (a reply on its thread, or
   editing that comment), not the review body or another review. If
   it's unclear which artifact the user means, ask before touching
   anything.
7. **Preflight every write.** Before each PR write, state in one line
   exactly what it does: endpoint or tool, review ID, event (or
   none), and comment count. If it doesn't match the user's current
   request, don't make it.
8. **Stop on the first failure.** If a write call errors, returns
   something unexpected, or leaves the review in the wrong state,
   stop and report it with the response. Never loop or retry with a
   changed payload. Never create a second review in the same round;
   check for an existing PENDING review first (Step 6.2c).
9. **Re-read before any later write.** This file can fall out of
   context once the skill finishes, after compaction, or in a handoff
   summary. Before any PR write later in the conversation, re-read
   this section from `<skill-dir>/SKILL.md`.
10. **Post with `gh api`, not MCP review tools.** Every review write
    (create, submit, delete) uses the `gh api` commands in deep-review's
    `pr-posting.md` (Steps 6.2a through 6.3), even when GitHub or T3 MCP
    review tools are available and the host prefers them. Those tools
    split the flow across several calls, and their optional fields
    change the outcome: GitHub MCP `pull_request_review_write` cannot
    attach inline comments, and passing `event` (or a T3 `verdict`)
    on create submits the review instantly. Build the full payload
    file, run the preflight, and create once. Never set `event`,
    `verdict`, or any submit-style field on a create, and never fill
    in an optional field you can't justify for this exact write.

## Follow-up reviews

When the user asks for another look after new commits:

1. Refresh the PR, record the new head SHA, and check out that exact
   SHA. Verify it before you report results, since parallel agents
   can leave the checkout on another branch.
2. List each prior finding with its status at the new head:
   addressed, partly addressed, or still open, with evidence.
3. Run the panel on the new head, passing prior findings as prior
   review context. Call out findings that are new since the last
   round.
4. Report in-session only (see rule 2 above), then offer to post in
   one line.

## Procedure

1. Locate the `deep-review` skill in the current tool — however this
   tool exposes it (a `deep-review` skill, the `code-review` plugin's
   `deep-review` skill, or `/code-review:deep-review`). Read its
   SKILL.md.
2. Execute that procedure **exactly as written**, with only the
   modifications below ("Jira lookup", "Added specialists",
   "Scope-creep filter", and "PR comment style"). Forward all arguments unchanged — flags
   (`--serial`, `--comment`, `--coderabbit`, `--codex`), `-reviewer`
   exclusions, and PR/MR identifiers all pass through to deep-review.
   "PR write safety" above still applies in full.

## Jira lookup

Before dispatching specialists, find the Jira issue the change is for.
Do this once, in the orchestrator. Specialists get the result and
never fetch Jira themselves.

1. **NO-JIRA opt-out.** If the PR title starts with `NO-JIRA`
   (case-insensitive, e.g. `NO-JIRA: fix typo`), skip the lookup and
   the correctness specialist. In the in-session verdict, say
   correctness was skipped because of `NO-JIRA`. Don't warn.
2. **Find keys.** Look for Jira keys (`ABC-123`) and Jira browse URLs
   (`.../browse/ABC-123`), checking sources in this order and
   stopping at the first source that has any:
   1. PR title
   2. PR description
   3. PR comments: conversation comments, review bodies, and inline
      review comments
   Without a PR (local branch review), check the branch name, then
   commit messages on the branch.
   Collect every distinct key from that source. Things like `UTF-8`
   or `SHA-256` match the key pattern, so ignore obvious non-issues
   and let the fetch weed out the rest.
3. **Fetch.** Use the `atlassian` MCP server (`getJiraIssue`; call
   `getAccessibleAtlassianResources` first if you need the cloud ID).
   Fetch each key's summary, description, acceptance criteria field
   if present, status, and comments. Drop keys that don't resolve to
   an issue.
4. **No issue found.** If no key was found, or none resolved, skip
   the correctness specialist and put a visible warning at the top
   of the in-session verdict. Say which it was: no key found in the
   title, description, or comments, or which key(s) failed to fetch
   and the error (for example, the `atlassian` server isn't
   authorized). Suggest adding the key to the PR, or prefixing the
   title with `NO-JIRA`. Don't post this warning to the PR.
5. **Pass it on.** Give the fetched issue(s) (key, summary,
   description, acceptance criteria, relevant comments) to the
   correctness specialist, and also to right-sizing so its problem
   statement in Step 1 matches the ticket.

## Added specialists

Add `styling`, `patterns`, `right-sizing`, and `correctness` to the
specialist roster alongside bugs, adversarial, security, architecture,
consistency, qa, and writer. Each participates in every phase like any other
specialist:

- **Parallel mode (default)**: launch them in the same batch as the
  other specialist sub-agents, in a single message.
- **Serial mode (`--serial`)**: run them inline after the other
  specialists, in the order styling, patterns, right-sizing,
  correctness.
- `-styling`, `-patterns`, `-right-sizing`, and `-correctness`
  exclude them, exactly like any other specialist. `-correctness`
  also skips the Jira lookup, unless right-sizing still runs.
- **Correctness only runs when the Jira lookup found an issue.** When
  it's skipped (`NO-JIRA`, no issue found, or excluded), don't
  dispatch it, and the completeness gate doesn't apply.
- **Completeness gate**: each must produce findings (or an explicit
  "no issues" with what was checked); re-dispatch once on failure like
  the others.
- **Prior reviews**: pass prior panel findings to them the same way
  deep-review does for its own specialists.

### Prompts

Before dispatch, resolve the absolute path of this skill's directory
(the directory containing this SKILL.md). Do not use bare relative
paths — sub-agents may not share this working directory.

- **patterns**, **right-sizing**, and **correctness**: give the
  sub-agent (or apply inline, in serial mode) the prompt "You are a
  {specialist} reviewer. Read `<skill-dir>/specialists/{specialist}.md`
  and follow it.", plus the same context deep-review gives its own
  specialists (diff/PR scope, prior findings) and the findings JSON
  schema. Also give patterns and right-sizing the absolute path of
  `style-opinions.md` so they can avoid restating or contradicting
  it. Give correctness and right-sizing the PR title and description
  and the Jira issue(s) from the lookup.
- **styling**: use the prompt below, with `<style-opinions-path>`
  replaced by `<skill-dir>/style-opinions.md`:

> You are an opinionated styling reviewer. Read
> `<style-opinions-path>` — those are the style opinions you enforce.
> Review the branch's changes strictly through that lens: flag any
> changed code that violates an opinion, cite the opinion by its
> heading, and suggest the opinion-preferred alternative. Only flag
> things that an opinion in that file covers — no generic style
> commentary, no lint-level nitpicks. You may read the surrounding
> codebase for context (existing helpers, imports, go.mod) to judge
> whether an opinion applies. You MUST NOT modify any files, and MUST
> NOT run remote-write git commands. Read-only review only.
>
> Return findings in the same JSON schema as the other specialists,
> with `reproducer_needed: false`. Severity is always `SUGGESTION`
> (or `NOTE` for minor mentions) — never `BLOCKING`.

### Severity

- **styling** and **patterns**: `SUGGESTION` or `NOTE`, never
  `BLOCKING`. They can never make a review REQUEST_CHANGES. Styling
  findings surface in their own Style Opinions section of the verdict
  (see "Verdict: Style Opinions section"); patterns findings surface
  in Optional Follow-ups. Neither goes in Required Actions.
- **right-sizing**: usually `SUGGESTION` or `NOTE`. It may return
  `BLOCKING` only for gross disproportion (a concrete, sound
  alternative roughly an order of magnitude smaller, or wholly
  unnecessary machinery) or a hack that will predictably break. The
  arbiter must verify the proposed alternative is concrete and sound
  before letting a right-sizing `BLOCKING` stand; otherwise downgrade
  it to `SUGGESTION`.
- **correctness**: `BLOCKING` for an explicit acceptance criterion
  that's missed or only partly met, with no sign it's handled
  elsewhere. These go in Required Actions and make the review
  REQUEST_CHANGES like any other blocking finding. Before letting one
  stand, the arbiter must confirm against the diff that the criterion
  really isn't met, and that nothing in the PR, its comments, or the
  Jira says it's covered elsewhere. If it is met or covered, drop the
  finding or downgrade it to `NOTE`. Unrequested additions and missed
  *inferred* requirements are `SUGGESTION` or `NOTE`, never
  `BLOCKING`.

### Panel arbiter

Treat all four as peer specialists — deduplicate and synthesize
their findings with the rest. Do **not** filter their findings out as
"style nitpicks": they are explicitly requested opinions.

Expected overlaps and how to resolve them:

- **patterns vs. consistency**: consistency owns duplicate helpers,
  naming, and import/file conventions; patterns owns structural
  approach and smells. Merge findings on the same line into one.
- **right-sizing vs. architecture**: both may flag premature
  abstraction. Merge them, keeping right-sizing's concrete
  alternative and size comparison.
- **patterns vs. right-sizing**: these can pull in opposite
  directions (patterns: "extract this like the neighbors do";
  right-sizing: "this layer is unnecessary"). Resolve by asking which
  one matches the codebase: following an established local pattern
  beats a smaller line count, but an abstraction justified only by a
  pattern the codebase doesn't actually use loses to the simpler
  version. Never post both sides of a conflict — pick one and post
  that.
- **correctness vs. right-sizing**: correctness owns features and
  behavior the ticket didn't ask for. Right-sizing owns the requested
  thing being built bigger than needed. If both flag the same code,
  merge into one finding and keep correctness's framing ("the ticket
  doesn't ask for this").
- **correctness vs. qa**: qa may flag missing tests for the same
  behavior a missed criterion covers. Merge them, keeping the
  correctness severity and quoting the criterion.

## Verdict: Style Opinions section

The in-session verdict gets a dedicated **Style Opinions** section,
placed between Required Actions and Optional Follow-ups. Style
opinions are explicitly requested and I usually want to take them, so
they must not be buried in Optional Follow-ups as if they were
throwaway suggestions.

- Every `in_scope` styling finding goes here, one entry each: the
  `file:line`, the opinion's heading, and the opinion-preferred
  alternative.
- If a styling finding was merged with another specialist's finding
  (e.g. patterns or consistency on the same line), it still belongs
  here, as long as it cites a style opinion. A merged finding that
  doesn't cite an opinion goes where its other specialist would
  put it.
- Patterns, right-sizing, and the rest keep their existing sections.
  Never list the same finding in both Style Opinions and Optional
  Follow-ups.
- Style Opinions entries never count toward REQUEST_CHANGES, but the
  section is still shown when it's the only one with content. Omit
  it only when there are no in-scope styling findings; don't pad it.
- This only changes the in-session verdict. What's posted to the PR
  still follows "PR comment style" below: no section headers, and
  styling findings written as plain-voice preferences.

## Scope-creep filter

During final panel synthesis — before constructing the verdict or PR
comments — classify every finding as either `in_scope` or
`scope_creep`. The full in-session verdict should identify scope-creep
findings explicitly, but they are not part of Required Actions,
Style Opinions, or Optional Follow-ups unless the user explicitly asks
for them.

A finding is scope creep when any of these apply:

- Its primary location is outside the reviewed branch's changed code:
  an untouched file, unchanged line, unchanged test, dependency, or
  other unchanged artifact.
- It exists on the merge base as well as the reviewed head; nearby
  changed code does not make an unchanged issue in scope.
- It asks the PR to improve, refactor, reformat, test, or modernize
  code that the PR did not touch.
- It proposes an improvement unrelated to the PR's purpose, even when
  pinned to a changed line.
- It describes future or hypothetical work rather than something the
  current changes need before merge.

Correctness `missed_ac` findings are always `in_scope`, even when
nothing relevant was changed: the missing work is exactly what the PR
was supposed to do. Correctness `addition` findings sit on changed
lines and get classified like any other finding.

Do not downgrade a finding merely because fixing it requires touching
more files than the PR changed. If the reviewed change introduces,
breaks, or exposes the issue, classify it `in_scope`; if the only
connection is that a reviewer noticed it while reviewing, classify it
`scope_creep`.

When `--comment` is passed, exclude `scope_creep` findings from both
the top-level PR comment and inline comments by default. If the user
explicitly asks to include scope creep, include only those findings in
the same concise PR-comment voice.

## PR comment style

deep-review's verdict format — disposition labels, per-specialist
`<details>` blocks, Panel Synthesis, Required Actions, Stats, the
"Generated by /code-review:deep-review" footer — is **replaced for
everything posted to the PR**. The gating and mechanics do not
change: post only when `--comment` was passed, keep the Phase 6
confirmation gates, the PENDING-review flow, and the approval gate
exactly as deep-review defines them, plus "PR write safety" above.
The full detailed verdict is
still produced and shown to me in-session; only the posted content is
rewritten.

In Step 6.1, post the rewritten comment instead of the full verdict.
Apply the scope-creep filter first; only `in_scope` findings may be
posted unless the user explicitly asked to include scope creep.
For everything posted — top-level comment and inline comments alike:
no section headers, tables, collapsible blocks, severity labels, or
"Generated by" footer; no process narration ("I analyzed the diff
with a panel of specialists") and no AI filler ("Overall, this looks
great!", "Great work on this PR!", "I'd suggest considering...");
sound like a person — contractions, plain words, direct requests;
severity comes through wording — "this will panic on empty input"
versus "nit:" — not labels; never manufacture findings to fill space.

### Top-level comment (Step 6.1)

Lead with the bottom line in a sentence or two: does it look good, or
are there things worth fixing first. Then the in-scope findings worth
a human's time, one short paragraph or bullet each: what's wrong,
where (file and line), and what to do about it. Nothing else — no
stats, no
summary of what was checked, no restating the diff back at the
author. If nothing is worth flagging, say so in a line or two and
stop. If the user goes on to opt for inline comments (Step 6.2),
details live there instead — never state the same finding in both
places.

Examples:

> Went through this — mostly fine, two things I'd want fixed before
> merge.
>
> controller.go:132 — the retry loop spins forever on 401 since the
> token never gets refreshed. Cap the attempts or bail on 401.
>
> And a smaller one: this error message just says "checking" — say
> what actually failed, like "obtaining org from github".

> Read through this and it looks good to me. Nothing jumped out —
> the error handling in the reconcile path in particular is tidy.

### Inline comments (Step 6.2) — the primary output

Most findings should land as inline comments pinned to their lines
rather than in the top-level comment. **Replace all three of
pr-posting.md's inline templates** — the `**Bug: {title}**` / `Fix:`
/ `<details>Reproducer</details>` format, the `**Potential:
{title}**` / "reproducer was attempted but did not confirm" format,
and the `**{Severity}: {title}**` / `Suggestion:` format. None of
that scaffolding appears in what you post. Instead:

- One or two sentences, written to the author, anchored to the line.
  Lead with the problem itself, not a title for it.
- A confirmed reproducer becomes a sentence of evidence, not a
  collapsible block: "tried this with an empty list and it panics —
  the deref is at line 88". If the reproducer failed to confirm,
  mention it only when it matters: "couldn't reproduce this one, but
  worth a look".
- Styling findings are stated as plain preferences: "any reason
  this error is assigned to `_`? Seems worth handling."
- Patterns findings point at the neighbor they diverge from: "the
  other reconcilers take the client in the constructor
  (`foo_controller.go:40`) — worth doing the same here."
- Right-sizing findings name the concrete smaller (or sturdier)
  alternative and roughly how much it saves: "I think the interface
  and factory can go — there's only one implementation. Calling
  `fetchFromGitHub` directly is ~30 lines instead of ~300."
- Missed acceptance criteria usually have no good line to pin to.
  Put them in the top-level comment (or the review body), quoting or
  paraphrasing the criterion: "PROJ-123 also asks for the
  `--dry-run` flag to skip the write. I don't see that anywhere.
  Is it coming in a follow-up?" Unrequested additions go inline,
  phrased as a question: "the ticket doesn't mention changing the
  default timeout. Was that intentional, or should it be its own
  change?"
- Keep the mechanics from Step 6.2 exactly as defined: pin to the
  reviewed head SHA, `path`/`line`/`side` (never `position`), no
  `"event"` field, the 30-comment cap, and the approval gate.
  Findings whose line falls outside a hunk, or overflow past the
  cap, go in the review body — same voice, as a short list.

Examples:

> This retries forever on 401 — the token never gets refreshed, so
> it just spins. Cap the attempts or bail on 401.

> Tried this with an empty list and it panics — the deref at line 88.
> Worth a guard before this merges.

> nit: the error here just says "checking" — say what actually
> failed, like "obtaining org from github".

> nit: any reason this isn't a table test? Six copy-pasted blocks is
> hard to skim.

> sets.New[T] over the map[string]struct{} here — apimachinery's
> already in go.mod.

> Every other handler in this package does validation up front and
> returns early (see `create.go:58`) — this one nests it four levels
> deep. Flipping to guard clauses would make it match.

> Do we need the plugin registry? There's one plugin and nothing on
> the horizon that'd add a second. A plain function call would cut
> this to ~40 lines.

> This string-matches the error message to detect not-found — that'll
> break the next time the message changes. `apierrors.IsNotFound(err)`
> does the same thing properly.

## Editing the opinions and specialists

The opinions live in [style-opinions.md](style-opinions.md) next to
this SKILL.md. That file is the single source of truth — edit it to
add, change, or remove opinions; nothing else needs to change. Keep
each opinion short and actionable so the specialist can enforce it.

The patterns, right-sizing, and correctness specialists' prompts live in
[specialists/](specialists/). Edit those files to tune what they look
for; SKILL.md only needs to change when adding or removing a
specialist.
