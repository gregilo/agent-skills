---
name: post-review-comments
description: Post review comments or thread replies that the user approved by number to a GitLab MR, append the agent tagline, then mark the user's pending GitLab to-dos for that MR done. Use only after the user approves specific drafts from draft-review-comments or verify-review-comments.
---

# Post approved review comments

Post exactly what the user approved. Nothing else.

## Rules

- Post only drafts the user approved by number or with "all" in this conversation. Use the approved text verbatim. If the text changed after approval, show it again and wait.
- Append this tagline to every body, after one blank line: `_(posted by Greg's agent)_`
- A body line that starts with `/` is rejected by the GitLab tool. If an approved draft has one, do not post it; report it and ask.
- Never approve, merge, resolve threads, or edit existing notes in this skill.

## Steps

1. Identify the MR URL from the conversation.
2. Load the diff once: `mcp__gitlab_get_merge_request --url <url> --include diffs --detail full_patch` (page with `--diffs-after` until all files are read). For each line comment (`path:line`), find the file entry whose new path is `path`, and determine how to anchor it:
   - The draft says the line was deleted or removed: anchor with `old_line` (the line in the old file) and the file's old path.
   - The file was renamed (old path differs from new path): use method `create_diff_note` with `old_path`, `new_path`, and `new_line` (or `old_line` for a deleted line).
   - Otherwise: anchor with `new_line` in a `submit_review` batch.
   - The line is in no diff hunk: do not post it; report it in step 6.
3. Line comments that are not renamed-file comments: call `mcp__gitlab_save_merge_request_review` with method `submit_review`, `url`, and `comments` entries `{ "file": "<path>", "new_line": <line> }` or `{ "file": "<path>", "old_line": <line> }` plus `"body": "<text + tagline>"`, at most 20 per call. Do not pass `verdict` or `summary`.
4. MR-level drafts: method `create_note` with `url` and `body`.
5. Thread replies (from verify-review-comments): method `reply_discussion` with `url`, `discussion_id`, and `body`.
6. If a draft cannot be anchored or a call fails for it, report that draft number and the reason, and ask the user how to proceed. Do not rephrase or relocate it on your own.
7. Mark to-dos done: `mcp__gitlab_list_todos --type MERGEREQUEST --project-id <project path> --state pending`, keep items whose `targetEntity.iid` equals the MR iid, and call `mcp__gitlab_save_todo <id> mark_done` for each.
8. Report in two to four lines: what was posted (count and kinds), failures, and to-dos marked done.
