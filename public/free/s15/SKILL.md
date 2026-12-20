---
name: polygraph
description: "Finds API calls whose failure the code never looks at, so the app says saved while the server said error. Checks the changed lines of JavaScript / TypeScript / Python files: fetch() responses used or thrown away without checking ok or status (UNCHECKED_FETCH), Supabase calls whose error is never read (IGNORED_ERROR), and requests / httpx / aiohttp responses with no raise_for_status or status check (UNCHECKED_RESPONSE). Then, after the user says yes, adds the checks. Use after an agent wrote code that calls an API, before a commit or PR, or when the app shows success but nothing happened."
argument-hint: "[path] [--base main] [--all] [--include-tests]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/polygraph.py" *) Bash(git status *) Bash(git diff *) Read Grep Glob
license: MIT
---

# Polygraph: don't let the app say "saved" when the server said no

Agents write the happy path. `fetch()` doesn't throw on a 404 or 500, Supabase returns failures in `error`
instead of throwing, and Python `requests` / `httpx` / `aiohttp` don't raise on 4xx / 5xx unless asked. So the
code shows "Saved!" or renders the error page as data while the request failed. Your job: find every call in the
changes whose failure nobody checks, and add the checks after the user agrees.

## 1. Run the check

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/polygraph.py" $ARGUMENTS
```

- No arguments: the changed lines in uncommitted changes and new files. `--base main`: everything added on this
  branch. A path: only that folder or file. `--all`: every line of the repo (an audit, expect older code too).
- Test files are skipped unless `--include-tests` is passed.
- The script only reads. Exit 0 = clean, 1 = findings, 2 = error (not a git repo, bad ref): say what went wrong
  and stop.

## 2. Judge every finding

Open the file at the line shown (Read) and look at the whole function before you decide. One plain line per
finding: **fix** (and how) or **fine** (and why).

- **UNCHECKED_FETCH**: almost always **fix**. After `const res = await fetch(...)` add
  `if (!res.ok) throw new Error(\`<what failed>: \${res.status}\`);` before the body is read, or handle the
  failure the way the surrounding code already does (return an error response in an API route, set an error
  state / show an error toast in UI code instead of the success message). In a `.then(r => r.json())` chain, check
  `r.ok` first inside that callback. If the project already has a fetch wrapper that checks `ok`, use it.
- **IGNORED_ERROR** (Supabase): **fix**. Destructure `error` and handle it:
  `const { data, error } = await supabase...; if (error) throw error;` (or the project's own error handling).
  `.throwOnError()` on the query is also fine if the project already uses it.
- **UNCHECKED_RESPONSE** (Python): **fix** with `r.raise_for_status()` right after the call (before `.json()`),
  or a `status_code` check when some statuses are expected (e.g. a 404 that means "not found").
- **fine** only when a failure really doesn't matter (a best-effort analytics ping, a prefetch) or the status is
  checked somewhere the script can't see (a helper that receives the response). Say which.

## 3. Show the plan, then wait

Show a short table: file:line | finding | fix or fine | the exact change (`if (!res.ok) throw ...`,
`destructure error + if (error) throw error`, `r.raise_for_status()`). If a success message, redirect or toast
runs before the check would happen, say that it moves after the check. Then ask:
"Apply these fixes? (yes / pick some / no)". Do not edit anything before the user says yes.

## 4. After the yes

1. Make only the changes in the plan, with the Edit tool. Keep the code's style (semicolons, quotes, error types).
2. Run the check again with the same arguments. End with `POLYGRAPH: ALL CLEAR` or the list of what is still
   open and why (e.g. "analytics ping, failure is fine").

## Rules

- Never delete a request to make a finding go away, and never swallow the error (`catch {}`) to quiet it.
- Don't add retries, timeouts or new dependencies unless the user asks.
- Don't run builds, installs, servers or the requests themselves for this.
- This is a pattern check, not a type checker: it follows a response inside the same block, and counts it as
  handled when it's returned or passed to another function.
