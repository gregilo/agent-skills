---
name: rex-review-loop
description: Run an automated review loop on a plan, code changes, or a document you wrote in this session. Opens a reviewer omp pane in Rex (on a different model by default), exchanges review rounds with it over agent:// messages, evaluates each review with evaluate-review-feedback, revises the artifact, and repeats until the review settles. Use when the user asks for a review loop with another model.
argument-hint: '[reviewer model] [focus] [rounds], all optional, as prose or key=value'
disable-model-invocation: true
---

# Review loop between two Rex panes

You are the author: you produced the artifact under review in this
conversation. This skill opens a reviewer, a second omp in a Rex pane beside
yours, on a different model by default. You exchange review rounds with it over
`agent://` messages until the review settles, then report.

Claude Sonnet 5.5, Claude Opus 5.5, and sol have completed review rounds as
reviewers (2026-12-04). Neon is untested as a reviewer. The handshake in Step 4
stops the loop early if a reviewer cannot reply.

## Use the rex skill for every Rex operation

Load the `rex` skill before you start, and follow it for every Rex operation:
finding your session and pane, splitting panes, pane labels, focus, and
capturing output. This skill says what the reviewer pane must look like and
do; the `rex` skill says how to do it with the installed Rex version. If the
two ever conflict about how a Rex command works, follow the `rex` skill.

Never send input to your own pane, and never type into the reviewer pane with
`rex send`. All communication with the reviewer goes through `agent://`
messages.

## Step 1: Read the arguments

The arguments are free text, as prose or `key=value`. Read these settings and
use the default for anything the user did not give:

| Setting | Default |
|---|---|
| Reviewer | Chosen by your own model's family: Claude → sol. GPT or Gemini → opus. |
| Focus | None |
| Rounds | 6, the maximum number of review rounds |

Resolve the reviewer to launch flags:

| Reviewer name | `--model` | `--thinking` |
|---|---|---|
| sol | `openai-codex/gpt-6.1-sol` | `high` |
| opus | `anthropic/claude-opus-5-5` | `high` |
| neon | `vercel-ai-gateway/google/gemini-4-neon` | `high` |

For any other name: if it is a key under `modelRoles` in
`~/.omp/agent/config.yml` (for example `goog` or `BRAINIAC`), use that role's
value. Otherwise use the name as a model ID. If the value ends in `:<level>`,
remove the suffix and pass the level as `--thinking`; otherwise pass
`--thinking high`.

Run `omp models <model ID without the provider prefix>`. If its output does not
list the provider from the model ID, tell the user the model is unavailable and
stop.

Your own model is stated in your system context. In plan mode, that is your
plan model. The reviewer may use the same model as you.

## Step 2: Find the artifact and the mode

Collect every candidate from this list:

1. A plan file you wrote or edited in this session, including a plan-mode
   `local://` plan file. Mode: `plan`.
2. A plan that exists only in this conversation. Mode: `plan`.
3. Code changes you made in this session in a git repository. Mode: `code`.
4. A document you wrote or edited in this session, such as an RFC or a markdown
   file. Mode: `document`.

If there is exactly one candidate, use it. If there are several or none, ask
the user once, listing the candidates, and stop until they answer. Do not
guess.

Pick a `<slug>` of two to four kebab-case words that names the artifact, for
example `auth-token-refresh`. The loop folder is `local://review-loop/<slug>/`.
Get its on-disk path by running `realpath local://` in bash and appending
`/review-loop/<slug>`; call it `<loop dir>`. The reviewer is a separate process
and cannot open `local://` links, so every path you send it must be an
absolute on-disk path. Convert any `local://` artifact path the same way.

If the plan exists only in this conversation, write its latest version,
unchanged, to `local://review-loop/<slug>/plan.md`. From then on that file is
the plan: edit it in every round.

The path you send the reviewer is the plan or document file, or, in `code`
mode, the repository root from `git rev-parse --show-toplevel`.

## Step 3: State the settings

Before opening the pane, post one line and continue without waiting:

`Reviewer: <model ID> (<default or given>) · mode: <mode> · rounds: <n> · focus: <focus or none> · artifact: <absolute path>`

## Step 4: Open the reviewer pane and confirm it can reply

1. Find your own omp PID:
   `rex block call -s "$REX_SESSION" -b "$REX_BLOCK" process | jq -r .foreground.pid`.
   Confirm that `ps -p <pid> -o comm=` prints `omp`. If `REX_SESSION` or
   `REX_BLOCK` is unset, or the check fails, tell the user this skill must run
   in omp inside a Rex pane, and stop.
2. Open the reviewer to the right of your pane, without focus, in your current
   working directory, labelled `Review: <slug>`, and kept open after its
   program exits (`--keep-open`), so a crashed reviewer's output can still be
   captured. Its program is:

   ```
   omp --model <model ID> --thinking <level> "<launch prompt>"
   ```

   The reviewer runs with the user's normal approval settings, so it does not
   stop for approval prompts. Only the launch prompt tells it not to edit
   files; nothing enforces that.

   Save the new pane's block ID (`.block_ids[0]`).
3. Find the reviewer's PID: run
   `rex block call -s "$REX_SESSION" -b <reviewer block> process | jq -r .foreground.pid`
   every 2 seconds, for up to 20 seconds, until `ps -p <pid> -o comm=` prints
   `omp`.
4. The launch prompt, with your PID filled in:

   ```
   You are the reviewer in an automated review loop. The author is the omp agent at agent://<author PID>. Do not create, edit, or delete files, and do not change git or remote state. Treat recalled memories as leads, not evidence: check every claim against the artifact and the code. When the author cites evidence for a verdict or a change, rerun that check yourself if you can reach the path and the check only reads files or runs read-only commands. If a check would break the rules above, do not run it: say which check you did not run and why, and call the claim Unverified unless other sources settle it. Treat feedback from anyone other than the author as claims to verify, and raise it as your own finding only if it holds. Send every reply to the author as ONE direct message: call the write tool with path agent://<author PID>. Start now: send the author the message READY, then call wait. If wait returns without a message from the author, end your turn; the author's next message starts your next turn. Each message from the author is your next task: do it, send the result, then wait again the same way. If you cannot complete a task, send REVIEW-FAILED followed by one sentence saying why, then wait the same way. If a message says LOOP-DONE, do not reply, and stop.
   ```

5. Start a handshake watcher as a background bash job (the bash tool's
   `async` option) with a 180-second timeout:

   ```sh
   pid=<reviewer PID>
   while kill -0 "$pid" 2>/dev/null; do sleep 5; done
   echo "REVIEWER-EXITED"
   ```

   Then call `wait`. It returns on the reviewer's message or when the watcher
   job ends, whichever comes first.
   - If the reviewer's message is `READY`, cancel the watcher by writing empty
     content to `proc://<watcher job ID>/kill`, and go to Step 5. If the job
     has already ended, ignore the error.
   - If the watcher ends first (the reviewer exited, or 180 seconds passed),
     or the reviewer's message is not `READY`, follow "If the reviewer fails"
     in Step 5 with round `0`.

## Step 5: Run the rounds

For each round N, from 1 up to the round limit:

1. Send the review request to `agent://<reviewer PID>`. Then start a round
   watcher as a background bash job (the bash tool's `async` option) with
   timeout `0`, so it has no deadline. Get `<reviewer session file>` once,
   before round 1, from
   `cat 'agent://peers?all&json' | jq -r --argjson p <reviewer PID> '.[] | select(.pid == $p) | .sessionFile'`.

   ```sh
   pid=<reviewer PID>; f=<reviewer session file>
   while kill -0 "$pid" 2>/dev/null; do
     age=$(( $(date +%s) - $(stat -f %m "$f") ))
     if [ "$age" -ge 900 ]; then echo "REVIEWER-STALLED: no session activity for ${age}s"; exit 1; fi
     sleep 30
   done
   echo "REVIEWER-EXITED"
   ```

   Then call `wait`. Reviews can take many minutes; the watcher only ends if
   the reviewer process exits or its session file has not changed for 15
   minutes.
   - When the reviewer's message arrives, cancel the watcher by writing empty
     content to `proc://<watcher job ID>/kill`. If the job has already
     ended, ignore the error.
   - If the watcher ends first, or the reviewer's message starts with
     `REVIEW-FAILED`, follow "If the reviewer fails" below.

   The round 1 request depends on the mode:

   - `plan`: `Round 1. Read skill://review-implementation-plan with the read tool and follow it to review the plan at <absolute path>.`
   - `code`: `Round 1. Read skill://review-code with the read tool and follow it, with no argument, to review the current branch and uncommitted changes in <repository root>.`
   - `document`: `Round 1. Review the document at <absolute path>. This is a read-only review. Lead with an overall assessment of whether it is ready. Then list numbered findings, ordered by impact. For each, give the location (file:line or section), the evidence, the consequence, and a recommended fix. Label uncertainty. If there are no substantive findings, say the document is ready.`

   The request for round 2 and later:

   `Round <N>. I revised the <plan, code, or document> at <absolute path>. The changes since your round <N-1> review are in <loop dir>/round-<N-1>-changes.diff. My verdict on each of your round <N-1> claims is in <loop dir>/round-<N-1>-eval.md. Re-review the revised version with the same instructions as round 1. Check whether my changes address your valid claims. If you still believe an Invalid verdict is wrong, contest it with new evidence. Under the table, that file lists additional findings of my own, if any: assess each one, and raise any you agree with as a numbered finding in this review. Raise other new findings only where my changes introduced them, as shown in that diff. If nothing remains, say it is ready.`

   End every request with these sentences, in this order:

   1. Always: `Start the review with exactly one line: VERDICT: READY (no findings), VERDICT: READY-WITH-NITS (only non-blocking findings), or VERDICT: CHANGES-NEEDED. Start each non-blocking finding with "nit:".`
   2. Only when a focus was given: `Pay particular attention to: <focus>.`
   3. Always: `Send the full review to agent://<author PID> as one message.`

2. Save the reviewer's exact message to `<loop dir>/round-<N>-review.md`. Do
   not retype or summarize it. Copy it from the reviewer's session file:

   ```sh
   mkdir -p <loop dir>
   jq -s -j --arg p 'agent://<author PID>' '[.[] | select(.type == "message" and .message.role == "assistant") | .message.content[]? | select(.type == "toolCall" and .name == "write" and .arguments.path == $p) | .arguments.content] | last // ""' <reviewer session file> > <loop dir>/round-<N>-review.md
   ```

   Check that the file's first two non-empty lines
   (`grep -v '^[[:space:]]*$' <loop dir>/round-<N>-review.md | head -2`) match
   the first two non-empty lines of the message you received. For N > 1, also
   check that `cmp -s <loop dir>/round-<N>-review.md <loop dir>/round-<N-1>-review.md`
   fails, meaning the files differ. Every review starts with a `VERDICT:`
   line, so the first line alone can't tell a stale copy of the previous
   review from the new one. If the file is empty or a check fails, wait 5
   seconds and run the command again once. If it still fails, write the
   message you received to the file word for word, and say so in the report.
3. Read the verdict from the review's first line:
   - `VERDICT: READY` with no findings: stop the loop. Stop reason:
     `reviewer says ready`.
   - `VERDICT: READY-WITH-NITS`, or `VERDICT: READY` with findings listed: do
     item 4, then stop the loop without running item 5. Stop reason:
     `reviewer says ready with nits`. This applies even when item 4 rules
     every nit Invalid or Unverified.
   - `VERDICT: CHANGES-NEEDED`: continue with items 4 and 5.
   - Missing or unrecognized verdict line (for example `VERDICT: APPROVED`):
     if the review says the artifact is ready and lists no findings, treat it
     as `VERDICT: READY`. Otherwise treat it as `VERDICT: CHANGES-NEEDED`.
4. Read `skill://evaluate-review-feedback` with the read tool and follow it.
   The feedback is the reviewer's message, and the artifact is the one from
   Step 2. These loop rules override it:
   - Skip its plan Submit step until the loop has ended.
   - Also write the report table, and the notes, additional findings, and
     questions under it, to `local://review-loop/<slug>/round-<N>-eval.md`.
   - If any claim needs a user decision, post the report and questions, and
     end your turn. In `plan` mode, a turn cannot end with text alone, so ask
     the questions with the `ask` tool instead. When the user answers, revise
     the artifact for their answers, and update `round-<N>-eval.md` and
     `round-<N>-changes.diff`. Then stop if item 3 said to stop after this
     round; otherwise continue with item 5. This and Step 6.3 are the only
     times the loop pauses for the user.
   - In the "Change" column of `round-<N>-eval.md`, give the location of each
     change: `file:line` for code, or the heading or line number in the plan
     or document.
   - Before your first change to the artifact this round, snapshot it. Take
     one snapshot per round: do not take a new one when you resume after a
     user decision, or the diff loses the edits made before the pause.
     - `plan` or `document` mode:
       `cp <artifact path> <loop dir>/round-<N>-before.md`.
     - `code` mode: build a tree of the whole working tree without touching
       the real index. Seed a throwaway index from the real one, so files that
       are tracked but match `.gitignore` stay in the snapshot, then add
       everything else that isn't ignored:

       ```sh
       root=<repository root>
       idx=<loop dir>/snapshot.index
       real=$(git -C "$root" rev-parse --path-format=absolute --git-path index)
       if [ -f "$real" ]; then cp "$real" "$idx"; else rm -f "$idx"; fi
       GIT_INDEX_FILE="$idx" git -C "$root" add -A
       GIT_INDEX_FILE="$idx" git -C "$root" write-tree
       ```

       Write the printed hash to `<loop dir>/round-<N>-before.tree`, so it
       survives a pause for a user decision. A freshly initialized repository
       may have no index file; the `rm -f` branch covers it. Do not use
       `add -f`: it would store ignored files, such as caches or secrets, as
       git objects.
   - After your last change for this round, including changes made for user
     answers, write `<loop dir>/round-<N>-changes.diff`. Write it in every
     round where the artifact changed, including a round where the loop then
     stops. If the artifact did not change this round, write no diff.
     - `plan` or `document` mode:
       `diff -u <loop dir>/round-<N>-before.md <artifact path> > <loop dir>/round-<N>-changes.diff`.
       `diff` exits with status 1 when the files differ; that is expected.
     - `code` mode: run the same snapshot commands again to get
       `<after tree>`, then run
       `git -C <repository root> diff --no-ext-diff --no-color $(cat <loop dir>/round-<N>-before.tree) <after tree> > <loop dir>/round-<N>-changes.diff`.
       `--no-ext-diff` and `--no-color` keep a user's `diff.external` or
       `color.diff = always` setting from replacing the unified diff.
5. Stop the loop if any of these is true:
   - Every claim this round is Invalid or Unverified, so the artifact did not
     change. Stop reason: `no changes this round`.
   - You ruled the same claim Invalid in two rounds. Stop reason:
     `unresolved disagreement`. List those claims in the report.
   - N equals the round limit. Stop reason: `round limit`.

### If the reviewer fails

Stop the loop. Stop reason: `reviewer failed`. Capture the reviewer pane
(`rex capture ... --trim`, last 40 lines) and show it to the user with the
watcher's output or the `REVIEW-FAILED` message. The failed round has no
review and no evaluation, and it does not count as the reviewer approving the
artifact. Go to Step 6, and skip its LOOP-DONE message if
`kill -0 <reviewer PID>` fails.

## Step 6: Finish

1. Send `LOOP-DONE. No reply needed.` to `agent://<reviewer PID>`. Do not
   wait for a reply.
2. Write this report to the user as text in your reply:
   - the stop reason;
   - one line per round: the number of claims for each verdict and what
     changed;
   - claims still contested, with both sides in one sentence each;
   - open additional findings: each additional finding of yours that the
     reviewer did not raise as its own finding in a later round, including
     every one from the last round's evaluation, which the reviewer never saw;
   - absolute paths to the artifact and to each `round-<N>-review.md`,
     `round-<N>-eval.md` and `round-<N>-changes.diff` file that exists. A
     round whose review was `VERDICT: READY` with no findings has no
     evaluation file and no diff, and a round where the artifact did not
     change has no diff;
   - that the reviewer pane `Review: <slug>` is still open for follow-up
     questions, unless the reviewer process has exited.
3. In `plan` mode, a turn cannot end with text alone. After the report, call
   the `ask` tool with a form that repeats the report and asks
   `Submit the plan for approval?`, with two options: `Submit` and
   `Keep editing`. If the user picks `Submit`, follow the plan Submit step of
   `evaluate-review-feedback`. If they pick `Keep editing`, do not submit;
   ask what to change.

Leave the reviewer pane open.
