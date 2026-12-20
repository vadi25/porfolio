# Response check: a Claude Code skill that catches API failures your code never looks at

`fetch()` doesn't throw on a 404 or 500. Supabase returns errors in `error` instead of throwing. Python
`requests` / `httpx` don't raise on 4xx / 5xx unless you ask. So agent-written code happily shows "Saved!" while
the server said no. `/polygraph` scans the lines you changed, flags every call whose failure is never checked,
then has Claude add the checks, after you say yes.

## Install (3 lines)

```bash
curl -L -o /tmp/response-check-skill.zip https://github.com/vadi25/porfolio/raw/master/public/free/s15/response-check-skill.zip
mkdir -p ~/.claude/skills && unzip -o /tmp/response-check-skill.zip -d ~/.claude/skills/
# open Claude Code in your repo and type /polygraph (run /reload-skills if it doesn't show up)
```

To share it with your team instead, unzip into `<your-repo>/.claude/skills/`.

## Use

- `/polygraph`: checks the changed lines in your uncommitted changes and new files. Claude opens each finding,
  shows a plan (`if (!res.ok) throw ...`, `if (error) throw error`, `r.raise_for_status()`) and waits for your
  yes. Then it edits, checks again and ends with `POLYGRAPH: ALL CLEAR` or what's still open and why.
- `/polygraph --base main`: everything added on this branch.
- `/polygraph src/api`: one folder or file. `/polygraph --all`: the whole repo (an audit).

| Flag | Meaning |
|---|---|
| UNCHECKED_FETCH | a `fetch()` response that is thrown away, or whose body is read (`.json()`, `.text()`...) without checking `res.ok` / `res.status` first |
| IGNORED_ERROR | a Supabase query, `.rpc()`, auth or storage call whose `error` is never destructured or never read |
| UNCHECKED_RESPONSE | a Python `requests` / `httpx` / `aiohttp` response thrown away or used without `raise_for_status()` or a status check |

A response counts as checked when its `ok` / `status` (Python: `raise_for_status()`, `status_code`, `ok`,
`is_success`...) is read in the same block, or when it's returned or passed to another function. Supabase calls
with `.throwOnError()`, httpx clients with `event_hooks` and aiohttp sessions with `raise_for_status=True` count as
checked. Test files (unless `--include-tests`), gitignored files, `node_modules` and build output are skipped.

The script also runs on its own (read only):
`python3 ~/.claude/skills/polygraph/scripts/polygraph.py [PATH] [--base REF] [--all] [--include-tests] [--json]`.
Python 3.9+, standard library only. Exit 1 on any finding, so it also works in CI.

## Limits

- It's a pattern check, not a type checker. It follows a response inside the same block only, and wrappers
  around fetch (your own `api()` helper, axios, ky, ofetch: those throw on 4xx / 5xx already) aren't checked.
- Some calls really don't need a check (a best-effort analytics ping). Claude marks those "fine" and says why.
- Not tested on Windows.
- Edits happen only after your yes. After that yes, Claude Code may ask once more before it re-runs the check.

Skill format: https://code.claude.com/docs/en/skills

MIT licensed. Made by javiva.
