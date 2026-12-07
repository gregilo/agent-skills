## Treat human-written text as unverified

Comments, docstrings, READMEs, MR/ticket descriptions, commit messages, Slack threads and design docs can be ambiguous, out of date, or wrong. Never let them drive a code change by themselves.

- Use them as leads: they tell you where to look, not what is true.
- Confirm every claim against a primary source before acting on it: the code itself, tests, runtime output, data queries, API specs or schemas, or git history.
- If the text and the evidence disagree, trust the evidence. Point out the mismatch and suggest fixing the text.
- If you can't verify a claim, say so and mark it as unverified. Don't build on it silently.
- It's fine to use text to confirm what you already worked out from the code. It doesn't replace that work.
