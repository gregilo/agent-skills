---
name: draft-verification-plan
description: Investigate an implemented change (an MR, PR, branch, or uncommitted diff) and draft a verification plan that shows whether the change meets its goals and has not caused regressions. The plan is written to be run at rollout by a person or an agent. Use when the user asks for a verification plan, test plan, or rollout checklist, or asks how to prove that a change works.
argument-hint: "[MR/PR URL or ID, or branch; empty for the current branch] [plan, ticket, or doc for context] [out=<file path>]"
disable-model-invocation: true
---

# Draft a verification plan

Investigate an implemented change and write a plan that a person or an agent can run at rollout. Running the plan shows two things: the change does what it is meant to do, and it has not broken anything that worked before.

This skill does not review code quality (use `review-code`) or judge whether an approach is sound (use `review-implementation-plan`). When it finds a defect while investigating, it reports the defect in the plan and still writes the plan.

## Inputs

The invocation is free text.

- The change: an MR or PR URL or ID, or a branch name. With none given, use the current branch, including uncommitted changes.
- Context: any other URL, file path, or pasted text. It may be a plan, ticket, design doc, or incident. Use it to find the goals, and treat it as unverified until the code confirms it.
- Output path: `out=<path>`, or a phrase such as "write it to <path>". No other text names an output path.

Reply with the plan. The only exceptions are the stop in step 2 and a question to the user in step 3. If no user is available to answer a question, finish the plan and list your answer under "Assumptions". If an output path was given, also write the same plan to that file.

## Boundaries

This skill reads code and runs checks. It does not change anything else.

- Do not edit repository files, stage, commit, push, check out other revisions, or create worktrees. `git fetch` is allowed. The only file you may write is the output path.
- Do not post to, approve, merge, or comment on the MR or PR. Do not change tickets, start pipelines or deploys, or change feature flags or configuration.
- You may run local commands that leave tracked files and shared systems unchanged: tests, typecheck, lint, build, and read-only git commands. If you cannot tell whether a command writes to a shared database, queue, or environment, or sends a request that changes state, do not run it, and mark its check "not run". Do not install or update dependencies. If a command fails because dependencies are missing, mark its check "not run: dependencies not installed". Record the working-tree fingerprint (below) before your first command and after your last. If the two differ, run `git status --short` and tell the user which files changed.
- You may run read-only queries against remote systems: logs, metrics, traces, error trackers, issue trackers, and MR or PR data. A read-only query searches, gets, or aggregates. Nothing else qualifies.
- Never write a secret, token, or credential into the plan. Name the environment variable or secret store that holds it.

The working-tree fingerprint hashes the status and the content of every staged, modified, and untracked file that git does not ignore. A status listing alone cannot show that a file that was already modified changed again.

```
{ git status --short; git diff --staged | shasum -a 256; git ls-files -m -o --exclude-standard -z | xargs -0 shasum -a 256 2>/dev/null; } | shasum -a 256
```

## Steps

### 1. Load the writing rules and local notes

Read [../plain-direct-writing/SKILL.md](../plain-direct-writing/SKILL.md) and the two reference files it links. Apply them to the whole plan.

Then read every file in the `references/` directory next to this file, if the directory exists. It holds an example of the output format and may hold notes about the local environment, such as how changes are deployed, rolled out, rolled back, and observed. A note says where to look. Confirm what it says against the repository before the plan depends on it.

### 2. Identify the change

- MR or PR: fetch the description with `glab mr view <id>` or `gh pr view <n>`. Get the base and head commits with `glab api projects/:id/merge_requests/<iid>` and read `diff_refs.base_sha` and `diff_refs.head_sha` (for a project other than the current repository, replace `:id` with the URL-encoded project path), or with `gh pr view <n> --json baseRefOid,headRefOid`. For a GitHub PR, the diff base is `git merge-base <baseRefOid> <headRefOid>`. Run `git fetch <remote> refs/merge-requests/<iid>/head` (GitLab) or `git fetch <remote> refs/pull/<n>/head` (GitHub) so the commits exist locally, then diff `<base>..<head>`. A local copy of the default branch can be stale and add unrelated changes to the diff.
- Branch: find the default branch with `git symbolic-ref refs/remotes/origin/HEAD --short`, falling back to `main`, then `master`. Diff with `git diff <default>...<branch>`.
- Current branch: run `git status`. Diff committed work against the default branch. Add `git diff` and `git diff --staged` for uncommitted tracked changes. Read in full every file that `git ls-files --others --exclude-standard` lists, because the diff commands omit untracked files.

If the diff is empty and there are no untracked files, or no change can be found, tell the user and stop. Do not write a plan for a change that does not exist.

Every committed input has a head commit: the MR or PR head, `git rev-parse <branch>` for a named branch, or `git rev-parse HEAD` for the current branch. A change is checked out when `git rev-parse HEAD` equals its head commit and `git status --short` prints nothing. If an MR, PR, or named branch is not checked out, read files at its head commit with `git show <head>:<path>`, and mark every local test, typecheck, and lint run "not run: the change is not checked out". For the current branch with uncommitted or untracked files, the working tree is the change: local runs cover it, and each run's Status says so.

Record the base and head commits and whether uncommitted changes are included. For a diff over about 1,000 lines, work file by file, and read generated files, lockfiles, and snapshots only to learn what they change.

### 3. State the goals

Collect the stated goals from the MR or PR description, linked tickets, the context you were given, and the commit messages. Write each goal as a statement someone can check: "After this change, <who or what> <does what>." Number the goals G1, G2, and so on, and name the source of each.

Compare the goals with the diff. If a source claims behavior the diff does not implement, or the diff changes behavior that no source mentions, record it under "Findings" with the file and line.

If no source states a goal, write the goals you infer from the diff, label them "inferred from the diff", and list them under "Assumptions" for the user to correct. Ask the user only when the diff supports more than one reading and the answer would change the checks.

### 4. Investigate what the change does

Read each changed file in full, or at least the enclosing functions and classes. Then find what the change touches beyond its own files:

- Callers and importers of every changed or removed symbol. Use the language server or `grep`.
- Contracts that other code or other systems depend on: API request and response shapes, event and message formats, database schemas and migrations, stored data, configuration keys and defaults, environment variables, permissions, feature flags, and published packages.
- Dependency, build, and infrastructure changes.
- The tests that cover the changed code, and the tests the diff adds or changes. Open each one and confirm that it asserts the behavior you are relying on. A test that exists but does not assert that behavior is not coverage.
- The CI configuration, to learn which checks already run before merge.
- The history of the changed regions (`git log` and `git blame`). Each earlier fix or revert in the same code is a regression to guard against.

Write down what changes for a user or a caller, and what the change needs to take effect, such as a migration, a flag, a configuration change, or a deploy order.

### 5. Map the regression surface

List what could break. Number the items R1, R2, and so on. For each item, say what could break, where, and why this change could cause it. Base each item on the investigation, not on a generic list. Consider only the categories the change touches:

- Callers and consumers of changed interfaces, including other services and clients on older versions.
- Existing data: rows, files, caches, and queued messages written before the change.
- Error paths, retries, timeouts, and partial failures.
- Permissions and authentication.
- Performance, load, and resource use on the changed path.
- Concurrency, ordering, and idempotency.
- Configuration, defaults, and behavior when a flag or setting is off.
- Deploy order, mixed versions during rollout, and rollback.
- Logs, metrics, and alerts that other people rely on.

For each item, decide how it is covered: by an existing test (name it), by a test the diff adds (name it), or by a new check you write in step 7. If the team could accept the risk without a check, say so and give the reason.

### 6. Establish the baseline

The baseline is how the system behaved before the change. Rollout checks compare against it.

- Default-branch results: find the CI run on the base commit of the diff for each job that covers the changed code (tests, typecheck, lint). If no run exists for that commit, use the latest default-branch run and say so. Record the tested SHA, the job name, the result, and for each failure the test name and the message. Do not check out other revisions to run the code yourself.
- Results on the change: run the narrowest existing test, typecheck, and lint commands that cover the changed code on the checked-out change (see step 2). Take the commands from the project manifest or the CI configuration. Record each command, its result, and what it ran against (the head commit, or the working tree with uncommitted changes) in the check's Status, not in the baseline table.
- Attribution: a failure on the change existed before it only when the same test name and message fail in a run on the diff's base commit. A match against a later default-branch run is evidence, not proof. With no match or no comparable run, write "attribution unresolved" and do not clear the change.
- Remote values: for each behavior the rollout will watch, query the current value over a period long enough to include normal variation. Examples are error rate, latency percentiles, throughput, queue depth, and the count of a specific log message. Record the value, the query, the period, and the source. A metric that has never fired can return no series instead of zero, so write queries that handle an empty result.
- If a source is not reachable, write the check anyway. Give the exact query and mark the baseline "capture before rollout".

### 7. Write the checks

Write the smallest set of checks that covers every goal and every regression item. Skip a check that repeats another check or tests behavior that does not depend on the change. Number the checks V1, V2, and so on. Each check has these fields, in this order:

- Covers: the goals and regression items it proves, such as G1, R2.
- Needs: access, accounts, data, tools, or values the runner must have. Include this field only when something is needed. Mark each value the runner must substitute with angle brackets, such as `<account-id>`.
- Run: the exact command, query, or numbered manual steps. Put commands in fenced code blocks so they can be copied. For a step in a user interface, name the page, the control, and the input.
- Expect: the observable result, such as an exit code, an HTTP status and body, a log line, a number with its unit and threshold, or the exact text on screen. Do not write "looks right" or "works". If the old behavior would produce a different result, say what it would produce, so that a pass shows the change took effect.
- If it fails: the action (stop the rollout, roll back, or investigate) and which step to follow. If a run can be inconclusive, such as when a time window was missed, say how to recognize it and what to do instead, so that an inconclusive run does not trigger the failure action.
- Changes state: "no", or what the check creates or modifies and how to clean it up. Prefer checks that change nothing. A check that writes data uses a test or internal account, never a customer account.
- Status: what you did with the check in this session. Use "ran, passed" with the date, "ran, failed" with the output, or "not run" with the reason.
- Result: leave blank. The runner fills it in.

Group the checks by phase.

- Pre-merge: automated tests, typecheck, lint, and any new test cases the change needs. Describe each new test case as an input and the expected output. Do not write the test code.
- Pre-rollout: capture the baseline values the rollout compares against. Confirm that migrations, flags, configuration, and secrets are in place and in the right order. Confirm that the rollback path exists and what it undoes.
- Rollout: use the mechanism the repository, the MR, or the local notes show, such as a feature flag, a canary, a percentage, a region, or a customer group. If none is shown, write a single-stage rollout and list under "Assumptions" that no staged mechanism was found. Before the first stage, confirm that the deployed version contains the change. Open the section with a sentence that lists the stages. For each stage, state what to check, how long to wait before the next stage, and the threshold that stops the rollout.
- Post-rollout: check these separately: the change is deployed, the behavior is enabled (flag, configuration, or migration), real traffic exercises it, and the outcome is correct. Passing one does not show the next. Repeat the goal checks against the live system. Compare the watched values with the baseline over a stated period. Search for new error messages and new error-tracker issues on the changed path. Check the consumers of any changed interface.
- Rollback: begin with one sentence that says whether the change can be reversed. If it can, list the steps, add a check that the system returns to the baseline, and say when that check runs. If the rollback can be rehearsed in a non-production environment, add the rehearsal to Pre-rollout. If it cannot, say so under "Assumptions". If the change cannot be reversed, such as after a data migration that cannot be undone, say so and give the plan for fixing forward.

Every threshold is a number. Derive it from the baseline. If there is no baseline, propose a number and list it under "Assumptions" for the user to confirm.

If the change replaces existing behavior and the old code path still exists, add a check that runs both paths on the same input and compares the results.

### 8. Check coverage

Before delivering, check the plan against this list and fix each gap.

- Every goal has at least one check that would fail if the change did not work.
- Every regression item has a check, a named existing test, or an accepted-risk reason.
- Every check has a command or steps, an expected result, and an action for failure. No check depends on knowledge that only the author has.
- Every "ran" status reflects a command you ran in this session, and the plan quotes the result.
- Every file path, symbol, command, and query in the plan comes from code or tools you read or ran. Mark anything you could not confirm "unconfirmed".

If the change touches several components, you may use subagents to map the regression surface of each component in parallel. Give each subagent the Boundaries above and ask for file and line citations. Read the code a subagent cites before you use its claims.

### 9. Scan the draft and deliver

Scan the plan against `../plain-direct-writing/references/patterns.md` and fix each match. Then deliver it in the format below, in the reply and, if an output path was given, in that file.

## Output format

Use these headings in this order. Omit a section that has nothing to say, except Checks and Coverage. Omit a phase heading under Checks when the phase has no checks.

```
# Verification plan: <change title>

Change: <MR or PR, or branch>, <base SHA>..<head SHA>, <whether uncommitted changes are included>. Written <date>.

## Summary

<Two to four sentences: what the change does, what the plan verifies, how many checks run in each phase, and what could not be verified.>

## Findings

<Defects or mismatches found while investigating. Each has a file:line, the consequence, and whether it blocks rollout. This is not a code review.>

## Goals and assumptions

G1. <goal> (source: <MR description, ticket, or inferred from the diff>)

Assumptions: <anything the user must confirm, including proposed thresholds>

## Regression surface

R1. <what could break, where, and why> (covered by: V2, or <existing test>, or accepted: <reason>)

## Baseline

| Item | Command or query | Value | Date | Source |
| --- | --- | --- | --- | --- |

## Checks

### Pre-merge

#### V1. <title>

- Covers: G1, R1
- Needs: <what the runner must have; omit this line when nothing is needed>
- Run: <command or steps>
- Expect: <observable result>
- If it fails: <action>
- Changes state: no
- Status: not run: <reason>
- Result:

### Pre-rollout
### Rollout
### Post-rollout
### Rollback

## Coverage

| Goal or risk | Checks |
| --- | --- |

## Not verified

<What was not run or could not be confirmed, and why.>
```
