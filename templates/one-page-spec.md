# One-Page Spec Template: fill before you prompt your AI coding tool

For solo developers using Cursor, Claude Code, or similar tools.

A Red Hat article from February 2026 makes a simple point: people who get good results from AI coding tools tend to specify what they want instead of just "vibing". This template is one way to do that in about ten minutes. Copy it, fill it in, and paste it at the top of your prompt (or save it as a file the tool can read).

Nothing here is a guarantee of better output. It is a checklist that makes you decide things before the tool decides them for you.

---

## 1. Goal (one sentence)

> One sentence, one outcome. If you need "and", consider splitting into two specs.

Goal: ______________________________________________

## 2. Context / files

- Language, framework, versions: ____________________
- Files the tool should read first: ____________________
- Files it will probably need to change: ____________________
- Related code to imitate (existing pattern, naming, style): ____________________
- How to run the app and the tests: ____________________

## 3. Constraints

- Must use / must keep: ____________________
- Must not add (new dependencies, new services, new config): ____________________
- Performance, compatibility, or backward-compat limits: ____________________
- Scope limit (for example "only this endpoint"): ____________________

## 4. Do-NOT-touch list

Name files, folders, and behaviors that must stay unchanged.

- [ ] ____________________ (for example migrations, lockfiles, CI config)
- [ ] ____________________ (for example public API response shapes)
- [ ] ____________________ (for example `.env` files, secrets, deploy scripts)

Tell the tool: "If a change outside the allowed files seems necessary, stop and ask."

## 5. Acceptance tests

Write these as checks you can run or observe. Tick each one yourself after the work is done.

- [ ] Happy path: ____________________
- [ ] Failure path: ____________________
- [ ] Edge case: ____________________
- [ ] Existing tests still pass
- [ ] New tests added for the behavior above

## 6. Security checks (5 items)

- [ ] **Input validation:** Every new input (body, query, header, file) is validated for type, length, and allowed values on the server side.
- [ ] **Secrets:** No keys, tokens, or passwords in code, tests, logs, or error messages. Values come from environment or a secret store.
- [ ] **Authentication and authorization:** New routes check who the caller is and whether they may do this action. Default is deny.
- [ ] **Dependencies:** No new package unless you approved it. If one is added, check that the name is spelled correctly, it is maintained, and the license fits.
- [ ] **Errors and logging:** Errors do not leak internals (stack traces, SQL, paths). Logs do not contain personal data or credentials.

## 7. Review step (before you accept the diff)

1. Read the whole diff, not just the summary the tool gives you.
2. Confirm that no file from the Do-NOT-touch list changed.
3. Look for unrequested extras: new dependencies, renamed things, deleted tests, loosened checks.
4. Run the acceptance tests yourself.
5. Walk through the Security checks above against the actual code.
6. Commit only when you can explain each change in your own words.

---

## Filled example: add rate limit to login endpoint

**Goal:** Add a per-IP rate limit to `POST /login` so repeated failed attempts are temporarily rejected.

**Context / files**
- Node 20, Express 4, TypeScript. Tests with Vitest (`npm test`).
- Read first: `src/routes/auth.ts`, `src/middleware/index.ts`.
- Likely to change: `src/routes/auth.ts`, new `src/middleware/rateLimit.ts`, new `tests/rateLimit.test.ts`.
- Follow the style of the existing middleware in `src/middleware/`.

**Constraints**
- Limit: 5 failed attempts per IP per 15 minutes, then respond `429` with a `Retry-After` header. (These numbers are example values; pick your own.)
- In-memory store is fine for a single instance (counts reset on restart and are not shared between instances); keep it behind a small interface so it can be swapped later.
- No new dependencies.
- Only `POST /login` is affected.

**Do-NOT-touch**
- [ ] `src/db/migrations/`
- [ ] `package.json` and the lockfile
- [ ] The success response shape of `/login`
- [ ] `.env*` files

**Acceptance tests**
- [ ] Five wrong passwords from one IP, then the sixth request returns `429` with `Retry-After`.
- [ ] A correct login from a different IP is not affected.
- [ ] After the window passes (use fake timers), the same IP can try again.
- [ ] A successful login does not return `429` under the limit.
- [ ] Existing tests pass.

**Security checks**
- [ ] Input validation: email and password fields are still validated before any lookup.
- [ ] Secrets: nothing new logged; passwords never appear in logs.
- [ ] Auth: the limiter runs before the credential check, and the response does not reveal whether the account exists.
- [ ] Dependencies: none added.
- [ ] IP source: if the app is behind a proxy, confirm how the client IP is read (`trust proxy`) so the header cannot be spoofed to dodge the limit.

**Review step**
- Diff touches only the three expected files.
- No test was deleted or loosened.
- I can explain how the window resets and where counters are stored.

---

Veramint Team

Free spec templates and checklists in our GitHub repo: https://github.com/veraminthq-cmd/ai-coding-security-rules
