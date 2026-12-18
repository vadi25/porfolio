---
name: keycard
description: Lists every API route, server action, webhook and edge function in the repo and flags the ones anyone on the internet can call - no login, session or token check, an admin / service-role key with no check in front of it, a webhook that never verifies its signature - then adds the check the project already uses, after the user says yes. Works with Next.js (app + pages router, server actions), SvelteKit, Remix, Express, Hono, Fastify, FastAPI, Flask and Supabase edge functions. Use before a deploy or PR, after an agent added endpoints, or when the user says keycard, "which routes are public", "check my API auth", "can anyone call this endpoint".
argument-hint: "[path] [--new] [--base main]"
allowed-tools: Bash(python3 "${CLAUDE_SKILL_DIR}/scripts/keycard.py" *) Bash(git status *) Bash(git diff *) Bash(git log *) Read Grep Glob
license: MIT
---

# Keycard: who can call each route?

Coding agents add API routes fast and often skip the login check, especially when the task was "make it work".
Your job: list every route, find the ones anyone can call, and protect them the way the rest of this project
already does, after the user agrees.

## 1. Run the check

```bash
python3 "${CLAUDE_SKILL_DIR}/scripts/keycard.py" $ARGUMENTS
```

- No arguments = every route in the repo. `--new` = only routes in changed / untracked files, `--base main` = also
  files changed on this branch since it left main.
- The script only reads. Exit 0 = nothing to fix, 1 = something flagged, 2 = error (say what went wrong and stop).
- It matches by code pattern, so treat each line as a lead, not a verdict. Read the route before you judge it.

## 2. Look at every flagged route

Open the file at the line shown. Then decide, in one plain line per route:

- **ADMIN_KEY / NO_AUTH**: anyone can call it. Find how the project checks users elsewhere (Grep the routes marked
  AUTH: `getUser`, `auth()`, `getServerSession`, `requireUser`, `Depends(get_current_user)`, `withAuth`...) and plan
  to add THAT same check at the top of the handler, returning 401 when there's no user. Never invent a new auth
  system. If the route really is meant to be public (a contact form, a public stats endpoint), plan to mark it
  instead.
- **UNSIGNED_WEBHOOK**: plan to verify the provider's signature with its own SDK or documented header (Stripe
  `constructEvent`, GitHub `x-hub-signature-256` HMAC, Svix...) and read the secret from an env var.
- **CHECK_MIDDLEWARE**: read `middleware.ts` / `proxy.ts`. If its `matcher` covers this path and it rejects
  logged-out users, it's fine (say so). If not, treat it as NO_AUTH.
- **CHECK_WRAPPER**: the wrapper comes from a package. Check what it does (its docs or node_modules); if it doesn't
  check the caller, treat it as NO_AUTH.
- **OWNER?**: it checks login but takes an id from the URL. Read the query: it must filter by the signed-in user
  (or their team). If any logged-in user could read or change another user's row, plan to add the owner filter.
- **PUBLIC?**: confirm with the user it's meant to be public.

## 3. Propose the plan, then wait for a yes

Show one short table: route, method, file, what's wrong, plan (add `<the project's check>` / verify signature /
add owner filter / mark public). Then ask:

```
OK to lock these down? (yes / no / pick numbers)
```

**Do not edit anything until the user says yes.** Then:

- Add the check with the Edit tool, using the project's existing helper and error style.
- For a route that stays public, add a comment on the line above the handler:
  `// keycard: public - <why>` (`# keycard: public - <why>` in Python). The script then lists it as PUBLIC.
- Never weaken an existing check, never touch routes the user said to leave, never commit or deploy.

## 4. Check again and report

Run the script again (same arguments) and the project's type check / tests if there are any. End with one line:

- `LOCKED` plus what you protected, or
- `STILL OPEN: <route: why>`.

## Notes

- Read only until the user says yes. The script never edits anything.
- OPTIONS and HEAD handlers are skipped (CORS preflight). Test, example and docs folders are skipped.
- A login check is not an ownership check: OWNER? lines are worth reading even when everything else is green.
