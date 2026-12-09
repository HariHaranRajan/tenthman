---
name: tenthman-review
description: Review a branch, MR or PR diff through six independent lenses (security, spec, error handling, performance, simplicity, open cross-check), then have a skeptic verify every finding. Supports a follow-up round that checks earlier issues for fixes. Use for "review this MR/PR/branch", "re-review after fixes", or an MR comment report. Read-only; it never changes code.
---

# Tenth Man review

Review a change through several independent reviewers, then verify the result. The output is a ranked list of findings that a skeptic has checked, written as one MR comment.

This works with any repo and any agent (Claude Code, Cursor, Codex, and others). If your agent can run subagents in parallel, run one subagent per lens. If it cannot, run the lenses one after another in the same session. Finish each lens and write down its findings before you start the next one.

## Inputs

| Input | Required | Example |
|---|---|---|
| Repo path | yes | `/work/review_feature_x` (a read-only copy, see Step 1) |
| Base commit | yes | merge-base of the branch and its target |
| Paths in scope | no | `src/feature_x/ config/security.xml` |
| Feature doc or spec | no | `docs/feature_x.md`, external API docs |
| Previous review | no | the earlier review's `.md`. This turns on the status check |
| Link pattern | no | `https://<host>/<repo>/blob/<branch>/<path>#L<line>` |

## Prerequisite: ponytail-review

Lens E needs the `ponytail-review` skill from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT). Check that it is installed before Step 1. If it is missing, stop, show the user the install steps for their agent, and wait. Do not install it yourself.

| Agent | Install |
|---|---|
| Claude Code (CLI or desktop) | Send `/plugin marketplace add DietrichGebert/ponytail`, then send `/plugin install ponytail@ponytail` as a separate prompt. |
| Codex | `codex plugin marketplace add DietrichGebert/ponytail`, then `codex plugin add ponytail@ponytail`. Trust its hooks in `/hooks`. |
| GitHub Copilot CLI | `copilot plugin marketplace add DietrichGebert/ponytail`, then `copilot plugin install ponytail@ponytail`. |
| Cursor | `git clone https://github.com/DietrichGebert/ponytail`, then `node ponytail/scripts/cursor-hooks.js install`. |
| Any other agent | Clone the repo and copy `skills/ponytail-review/SKILL.md` into the agent's skills or rules folder. |

Start a new session after the install. The plugin installs also turn on ponytail's always-on mode. If you do not want it, copy only `skills/ponytail-review/SKILL.md`. Full list: the repo's `INSTALL.md`.

If the user chooses to go on without it, use the fallback checklist in lens E, and say so in the report.

## Hard rules

- **Read only:** never edit, stage, commit, check out, or stash in the reviewed copy.
- **Scope:** review only the code the change adds or modifies. Read the code around it only to confirm or reject a finding.
- **Evidence:** every finding needs `file:line` in the current files, a concrete failure scenario (input or state, then the wrong result), and evidence you read in the code.
- **Unverified behaviour:** if you could not confirm a behaviour, mark the finding low confidence and name the link that is unverified.
- **No style nits:** no lint, formatting or comment-style findings.
- **External specs:** read them online and do not trust memory.
- **Writing:** short plain sentences.

## Step 1: Prepare a read-only copy

Use a separate worktree, so your own checkout stays untouched:

```bash
git fetch origin <target> <branch>
```

```bash
git worktree add --detach ../review_<name> origin/<branch>
```

```bash
git merge-base origin/<target> origin/<branch>
```

The change under review is `git -C ../review_<name> diff <merge-base> HEAD -- <paths>`.

If the branch has merged other feature branches, set `<paths>` to the feature's own files.

## Step 2: Context map (one pass, shared by all lenses)

For each external method, class or config the change calls, note:
- **Where:** `file:line` of the real implementation.
- **What matters:** return values and exceptions on failure, caching, threads, whether state is local to one server or stored in the DB, transactions, and security-filter rules.

Keep it under about 1,500 words. Mark anything you could not find as NOT FOUND. Every lens reads this map instead of reading the same code again.

## Step 3: Status check (only when a previous review exists)

For each numbered issue in the previous review, read the current code and mark it:
- **FIXED:** the failure scenario can no longer happen.
- **PARTLY_FIXED:** say exactly what remains.
- **NOT_FIXED:** the code is unchanged, or the fix does not stop the scenario.
- **NO_LONGER_APPLIES:** the code was removed or redesigned.

Check the code path, not commit messages. Give the current location.

## Step 4: Six lenses

Each lens works on its own, with no view of the other lenses' findings. In a follow-up round, report only new issues, plus:
- **Regressions:** bugs that a fix introduced.
- **False fixes:** items marked fixed that are not fixed.

**A. Security.** Can anyone without the right access read, write or create data, or steal a credential? Check:
- authentication and authorization on every entry point;
- token or secret creation, storage and logging;
- feature flags enforced on the server;
- input validation, injection, XSS, CSRF and SSRF;
- security configuration.

**B. Functionality and spec.** Does the code do what the feature doc and any external protocol or API spec require? Follow each flow end to end. Check the edge cases, status codes and headers against the spec as published online.

**C. Error handling and data safety.** Can an operation fail while the caller is told it succeeded? Can data be lost or corrupted? Check:
- swallowed exceptions;
- catch-all handlers that return the wrong status code;
- partial writes;
- null handling;
- stream handling;
- the error messages the user sees.

**D. Performance, memory and threads.** Which slow or heavy work runs on the request (user) thread? How much memory does each request use? Does the code work on many servers at once? Check:
- DB and network calls per request;
- locks and synchronized blocks;
- caches;
- data that grows without limit;
- memory leaks;
- log volume.

**E. Simplicity.** Ask: *"Can this code be simplified without making it more complex?"* Follow the `ponytail-review` skill (see Prerequisite), scoped to the change and report only. Fallback only when the user chose to go on without it (based on ponytail-review, MIT, DietrichGebert/ponytail):
- **Delete:** dead code, unused options, speculative features.
- **Reuse:** the repo already has this helper. Name its path.
- **Standard library or platform:** it already does this, or a new dependency was added for a few lines.
- **YAGNI:** an abstraction with one implementation, or config that nobody sets.
- **Merge:** near-copies that must change together.
- **Split:** one function that does unrelated jobs. Split by job, never by line count.

Offer a simpler version only when it is easier to read and keeps the same behaviour, validation and error handling. Prefer fixes that delete code. A shortcut with a comment that names its limit is a decision, not a finding. Rate these low or medium unless they hide a real bug.

**G. Independent cross-check.** This lens has no focus area on purpose. Review the whole change as a senior engineer for any real bug. It catches what the five focused lenses miss.

Each finding: `title, file, line, severity, description, failure_scenario, evidence, suggested_fix, confidence, introduced_by_fix`.

## Step 5: Verify (the step that matters most)

One skeptic takes all the findings:

1. **Merge duplicates** that share a root cause, and list every lens that found each one.
2. **Try hard to disprove each finding** by reading the actual code, and the external spec for spec claims. When a finding depends on behaviour you cannot find, mark it REFUTED.
   - **CONFIRMED:** you read the code path that proves it.
   - **PLAUSIBLE:** one link is still unverified.
3. **Re-check fixes.** In a follow-up round, re-verify every earlier item marked FIXED or NO_LONGER_APPLIES.
4. **Set the severity on real impact:**
   - **Critical:** data loss or unauthorized access.
   - **High:** a broken core flow or a security weakness.
   - **Medium:** wrong behaviour in edge cases, or a real performance risk.
   - **Low:** cleanup.
5. **Assign one topic to each finding:** Security, Functionality and spec, Locking and concurrency, Error handling and reliability, Performance, or Simplification and maintenance.
6. **Rank** the findings that survive, most severe first. Keep the refuted ones aside with the reason.

Show only CONFIRMED and PLAUSIBLE findings to the reader. Mark PLAUSIBLE ones "needs live test".

## Step 6: Write the MR comment

```markdown
## Code review: <feature>

Branch `<branch>` at `<short sha>`. Line numbers refer to this commit.

**Summary:** <2-3 sentences: overall state, what must be fixed before merge.>

| Topic | Issues |
|---|---|
| Security | #1 to #4 |
| ... | ... |

### Security

**1. <Short title that states the problem>**
- **Severity:** High
- **Location:** [path/File.java:50-54](<link>), [:88](<link>)
- **Issue:** <What happens, who is affected, the concrete scenario. 2-4 sentences.>
- **Fix:** <One or two sentences.>
```

Follow-up round:
- **Numbering:** keep the earlier numbers and continue from the last one.
- **Top of the comment:** add a "Fixed: #2, #5, ..." line and a table with the columns `Topic | Open from round 1 | New in round 2`.
- **Open items:** under each topic, give each still-open earlier item with its severity, location and what remains. Then list the new items, marked "(new)".
- **Before posting:** read the existing MR comments. Drop any finding that is already raised in another thread. If a finding only adds to another thread, reply in that thread instead.

## Step 7: Clean up

```bash
git worktree remove ../review_<name>
```

## Notes

- **Nothing is fixed during the review.** Fixes happen only after the reader picks which findings to act on.
- **No compile or run.** The review cannot compile or run the code, so give PLAUSIBLE findings a test on a dev build.
- **Line links drift.** Links that point to a branch drift after new pushes. Re-run the review before posting if the branch has moved.
- **Cost.** With parallel subagents, plan for roughly 8 to 9 agent runs per round. For a change of about 3,000 lines, one round took about 15 minutes.
