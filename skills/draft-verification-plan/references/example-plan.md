# Example verification plan

This is a made-up example of the output format. The change, commands, numbers, and names are invented. Replace every one of them with findings from the real change. Do not copy a check into a real plan unless it applies.

# Verification plan: Rate-limit POST /v1/exports per account

Change: MR !412, `3f9a1c2..b71e0d4`, no uncommitted changes. Written 2026-12-07.

## Summary

The change limits each account to 20 requests per minute on `POST /v1/exports` and returns HTTP 429 with a `Retry-After` header above that, behind the flag `export_rate_limit`. The plan has 12 checks: 2 before merge, 2 before rollout, 4 during rollout, 3 after rollout, and 1 for rollback. V1 and V3 have run. V2 cannot run until the test cases are written, and the other checks run at rollout. Finding 1 blocks rollout.

## Findings

1. `exports/limiter.py:58` compares the request count with `account.plan.export_limit`. That value is `None` for accounts on the legacy plan, and `count > None` raises `TypeError`, so those accounts get HTTP 500. This blocks rollout. V2 case 2 covers the fix.

## Goals and assumptions

G1. An account that sends more than 20 requests to `POST /v1/exports` in one minute gets HTTP 429 with a `Retry-After` header (source: MR description).

G2. Requests within the limit behave as before (source: MR description).

G3. The limit applies per account, not per user or per IP address (inferred from the diff: the limiter key is `account_id`, `exports/limiter.py:31`).

Assumptions:

- The rollout has two stages: internal accounts, then all accounts. The MR does not define stages, so the plan proposes these.
- No staging environment has the flag, so the rollback in V12 is not rehearsed before rollout.
- All thresholds are proposals. V3 flags a 5xx share or an account count above 2 times the Baseline value, and a scheduled export success rate below 98.6%. V7 stops the rollout at a 5xx share of 1% (5 times the 0.2% baseline), at more than 3 distinct accounts with a 429 in 10 minutes (the 3 accounts above the limit in the baseline week), and at a request rate above 1.5 times the rate 7 days earlier. V11 allows a drop of 1 percentage point. V12 allows a 5xx share of 0.5% (2.5 times the baseline). Confirm them before rollout.

## Regression surface

R1. Clients that retry on every non-2xx status could add load when they receive 429 (`client/retry.py:12` retries all statuses). Covered by: V7.

R2. Accounts on the legacy plan have no `export_limit` (finding 1). Covered by: V2, V10.

R3. Scheduled exports call the same endpoint from a worker that uses one account for many jobs, so they could reach the limit. Covered by: V7, V11.

R4. `exports/limiter.py:44` allows the request when Redis is unreachable. Covered by: the existing test `tests/test_limiter.py::test_redis_down_allows_request` (run in V1), and V10.

## Baseline

| Item | Command or query | Value | Date | Source |
| --- | --- | --- | --- | --- |
| Export tests, run on the MR base commit | CI job `test-exports` at `3f9a1c2` | 64 passed | 2026-12-06 | CI |
| 5xx share of `POST /v1/exports`, 7-day mean | `(sum(rate(http_requests_total{route="/v1/exports",method="POST",status=~"5.."}[7d])) or vector(0)) / sum(rate(http_requests_total{route="/v1/exports",method="POST"}[7d]))` | 0.2% | 2026-12-07 | metrics |
| Accounts with more than 20 export requests in one minute, last 7 days | logs matching `route:"/v1/exports" AND method:POST`, count by `account_id` per minute, keep counts above 20 | 3 accounts | 2026-12-07 | logs |
| Scheduled export success rate, 7 days | `sum(increase(export_jobs_total{kind="scheduled",result="success"}[7d])) / sum(increase(export_jobs_total{kind="scheduled"}[7d]))` | 99.6% | 2026-12-07 | metrics |

## Checks

### Pre-merge

#### V1. Existing export tests pass

- Covers: G2, R4
- Run:

  ```
  pytest tests/exports -q
  ```

- Expect: exit code 0 and `64 passed`, the same as the CI run on the base commit.
- If it fails: do not merge. Compare the failing test names and messages with the CI run on the base commit before changing anything.
- Changes state: no
- Status: ran, passed on 2026-12-07 (`64 passed` on head commit `b71e0d4`, which is checked out)
- Result:

#### V2. New test cases cover the limit and the legacy plan

- Covers: G1, G2, G3, R2
- Run: add these cases to `tests/exports/test_limiter.py`, then run `pytest tests/exports/test_limiter.py -q`.
  1. An account with a limit of 20 sends 21 requests in one minute. Requests 1 to 20 return 202. Request 21 returns 429 with a `Retry-After` value between 1 and 60.
  2. An account on the legacy plan (`export_limit` is `None`) sends 1 request. It returns 202.
  3. Two accounts each send 20 requests in one minute. All 40 requests return 202.
- Expect: exit code 0 and 3 new passing tests. Without the fix for finding 1, case 2 fails with HTTP 500.
- If it fails: do not merge. Fix the limiter, not the test.
- Changes state: yes. It adds test cases to `tests/exports/test_limiter.py` in the working tree.
- Status: not run: the cases do not exist yet
- Result:

### Pre-rollout

#### V3. Record the baseline values

- Covers: G2
- Needs: read access to metrics and logs
- Run: run the three remote queries in the Baseline table over the 7 days before the rollout.
- Expect: the 5xx share and the account count are each at most 2 times the value in the table, and the scheduled export success rate is at least 98.6%.
- If it fails: find out why the value is worse before starting the rollout. Then write the new values into the table and recompute the thresholds in V7, V11, and V12 from them.
- Changes state: no
- Status: ran on 2026-12-07, and the values are in the Baseline table. Run it again on the day of the rollout.
- Result:

#### V4. Confirm the flag is off and can be turned off

- Covers: G2
- Needs: access to the flag console
- Run:
  1. Open the flag console.
  2. Open `export_rate_limit` in the production environment.
  3. Read the state and the targeting rules.
  4. Check that the state control is enabled for your account.
- Expect: the state is `off`, there are no targeting rules, and the state control is enabled.
- If it fails: do not deploy. Turn the flag off, or ask the flag owner for edit access.
- Changes state: no
- Status: not run: needs flag console access
- Result:

### Rollout

The rollout has two stages: internal accounts, then all accounts. Run V5, V6, V7, V8, and then V7 again. Each run of V7 starts 30 minutes after the stage change before it.

#### V5. The deployed build contains the change

- Covers: G1
- Needs: the production host name and the merge commit SHA of MR !412
- Run:

  ```
  curl -s https://<host>/healthz | jq -r .git_sha
  ```

- Expect: the output starts with `<merge-commit-sha>`.
- If it fails: wait for the deploy to finish, then run it again. If the SHA is still different after 15 minutes, stop and ask the deploy owner.
- Changes state: no
- Status: not run: the change is not deployed yet
- Result:

#### V6. The limit applies to a test account (stage 1)

- Covers: G1, G3
- Needs: `<test-account-id>` (an internal account that sends no other export requests during this check), `<host>`, an API token for that account in the `EXPORT_TOKEN` environment variable, and a runner clock within 1 second of the server clock
- Run:
  1. In the flag console, open `export_rate_limit` in the production environment.
  2. Add the targeting rule "account is internal" with treatment `on`, and save.
  3. The limiter counts requests per account in fixed clock minutes (`exports/limiter.py:36`). Run this. It waits until the clock shows second 2, 3, or 4 of a minute, so that a clock difference of up to 1 second cannot put the first request in the previous server minute. It sends 25 requests with a 5-second limit on each, prints each status line and each `Retry-After` line, and then prints the clock minute and second at the start and at the end:

     ```
     until [ "$(date +%S)" -ge 2 ] && [ "$(date +%S)" -lt 5 ]; do sleep 0.5; done
     start=$(date +%s)
     for i in $(seq 1 25); do curl -s --max-time 5 -D - -o /dev/null -X POST -H "Authorization: Bearer $EXPORT_TOKEN" -H "Content-Type: application/json" -d '{"format":"csv"}' https://<host>/v1/exports | tr -d '\r' | grep -iE '^(HTTP/|retry-after:)'; done
     end=$(date +%s)
     echo "start: minute $((start / 60)) second $((start % 60)); end: minute $((end / 60)) second $((end % 60))"
     ```

- Expect: the last line shows a start second from 2 to 4, an end second of 58 or lower, and the same minute number at the start and the end. There are 25 status lines. Responses 1 to 20 show status `202` and no `retry-after` line. Responses 21 to 25 show status `429`, each followed by a `retry-after` line with a whole number from 1 to 60. Without the change all 25 show `202`.
- If it fails: if the last line is outside those limits, or fewer than 25 status lines appear because a request timed out, the attempt is inconclusive and does not count as a failure. Wait 61 seconds and run step 3 again. After 3 inconclusive attempts, stop and ask the flag owner. If an attempt inside those limits shows other responses, turn the flag off and follow V12.
- Changes state: yes. It turns the flag on for internal accounts and creates up to 20 exports on the test account. Delete the exports from that account's exports page.
- Status: not run: the flag is not on yet
- Result:

#### V7. Error rates and load stay under the thresholds after each stage change

- Covers: G2, R1, R3
- Needs: read access to metrics and logs
- Run: 30 minutes after each stage change, run these over those 30 minutes.
  1. The 5xx query from the Baseline table, with `[5m]` in place of `[7d]`.
  2. The log query `route:"/v1/exports" AND status:429`, counting distinct `account_id` per 10 minutes.
  3. The query `sum(rate(http_requests_total{route="/v1/exports",method="POST"}[5m]))`, and the same query with `offset 7d`.
  4. The log query `job:scheduled_export AND status:429`, counting matches.
- Expect: (1) the 5xx share is under 1% in every 5-minute window. (2) No more than 3 distinct accounts in any 10-minute window. (3) The current rate is under 1.5 times the offset rate. (4) The count is 0.
- If it fails: do not start the next stage. Turn the flag off and follow V12.
- Changes state: no
- Status: not run: runs after the flag is on
- Result:

#### V8. Move the flag to all accounts (stage 2)

- Covers: G1
- Needs: access to the flag console
- Run:
  1. In the flag console, open `export_rate_limit` in the production environment.
  2. Replace the targeting rule "account is internal" with the rule "all accounts" with treatment `on`, and save.
  3. Reload the page and read the state and the targeting rules.
- Expect: the state is `on` and the only targeting rule is "all accounts" with treatment `on`.
- If it fails: turn the flag off and follow V12.
- Changes state: yes. It turns the limit on for all accounts. Undo it with V12.
- Status: not run: runs after V7 passes for stage 1
- Result:

### Post-rollout

#### V9. The limit is enforced on live traffic at 100%

- Covers: G1, G3
- Needs: read access to logs
- Run: 24 hours after V8, run the log query `route:"/v1/exports" AND status:429`, grouped by `account_id`, and the Baseline log query for accounts above 20 requests in one minute, both over those 24 hours.
- Expect: every account with a 429 also appears in the Baseline log query result. A 429 for an account that never sent more than 20 requests in a minute means the limiter counts wrongly. If no account has a 429, real traffic did not reach the limit: write "inconclusive" in Result, and rely on V6 for enforcement.
- If it fails: turn the flag off and follow V12, then investigate the limiter key.
- Changes state: no
- Status: not run: runs after V8
- Result:

#### V10. No new errors on the limiter path

- Covers: R2, R4
- Needs: read access to logs and the error tracker
- Run: over the 24 hours after V8, search logs for `level:ERROR AND logger:exports.limiter`, and list the error tracker issues for the exports service that were first seen in that period.
- Expect: 0 log lines and 0 new issues. Without the fix for finding 1, legacy-plan accounts would produce `TypeError` lines here.
- If it fails: open a bug with the first log line. If the 5xx share is above the V7 threshold, turn the flag off and follow V12.
- Changes state: no
- Status: not run: runs after V8
- Result:

#### V11. Scheduled exports still complete

- Covers: G2, R3
- Needs: read access to metrics
- Run: run the scheduled export success rate query from the Baseline table over the 24 hours after V8.
- Expect: the value is 98.6% or higher, within 1 percentage point of the 99.6% baseline.
- If it fails: list the accounts with failed scheduled exports, then raise the limit for the worker's account or turn the flag off.
- Changes state: no
- Status: not run: runs after V8
- Result:

### Rollback

The change can be reversed by turning off the flag `export_rate_limit`. No data is migrated. Run V12 whenever the flag is turned off in production.

#### V12. Turning the flag off removes the limit

- Covers: G2
- Needs: access to the flag console, `<test-account-id>`, `<host>`, and `EXPORT_TOKEN` as in V6
- Run:
  1. In the flag console, set `export_rate_limit` to `off` in production.
  2. Wait 2 minutes.
  3. Run step 3 of V6.
- Expect: all 25 responses show status `202` and none is followed by a `retry-after` line, and the 5xx share of `POST /v1/exports` is 0.5% or lower within 10 minutes.
- If it fails: revert MR !412 and redeploy, then tell the flag owner.
- Changes state: yes. It turns the flag off and creates up to 25 exports on the test account. Delete the exports from that account's exports page.
- Status: not run: runs only when the flag is turned off in production
- Result:

## Coverage

| Goal or risk | Checks |
| --- | --- |
| G1 | V2, V5, V6, V8, V9 |
| G2 | V1, V2, V3, V4, V7, V11, V12 |
| G3 | V2, V6, V9 |
| R1 | V7 |
| R2 | V2, V10 |
| R3 | V7, V11 |
| R4 | V1, V10 |

## Not verified

V2 needs the new test cases. V4 needs flag console access. V5 to V12 run at rollout. The thresholds in V3, V7, V11, and V12 are proposals.
