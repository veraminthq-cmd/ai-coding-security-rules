# "Works on My Machine" Production Readiness Checklist (15 min)

A free checklist for solo developers who build with AI coding tools. AI assistants often produce code that runs perfectly on your laptop and fails after deploy: hardcoded paths, dev-only settings, missing environment variables, background jobs that silently die. Use this before you ship.

How to use: open your repo and your hosting config, then go through the boxes below. Mark a box only if you can point to the exact file or setting that does it. "I think the AI did that" does not count.

This list is generic. Check your host's docs for exact variable names and limits.

---

## 1. Paths and Files

- [ ] **No hardcoded absolute paths.** Search for `C:\`, `/Users/`, `/home/`, and `localhost` paths. Use paths relative to the project or configurable via environment.
- [ ] **No reliance on a writable local disk.** Many hosts have ephemeral or read-only filesystems. Uploads, logs, and caches go to object storage or a managed service, not the app folder.
- [ ] **File name case matches.** `Logo.png` vs `logo.png` works on Windows/macOS but fails on Linux. Check imports and asset references.

## 2. Environment Variables and Config

- [ ] **Every variable the code reads is listed.** Search for `process.env`, `import.meta.env`, `Deno.env`, `os.environ`, `getenv`. Keep a `.env.example` with names only (no values) and compare it to what is set on the host. Variables with public prefixes such as `NEXT_PUBLIC_` or `VITE_` are built into browser code, so never put secrets in them.
- [ ] **Missing variables fail loudly at startup.** The app should refuse to boot with a clear message, not continue with `undefined`.
- [ ] **Production uses its own values.** Separate database, API keys, and callback URLs from development. No dev keys in production.
- [ ] **No secrets committed.** Run a secret scan on the repo and its history before the first deploy. If it finds a real key, revoke and replace it; deleting the line is not enough.

## 3. Dev-Only Settings

- [ ] **Debug mode is off.** Check framework flags such as `DEBUG`, `NODE_ENV`, and verbose error pages. Stack traces should not reach users.
- [ ] **No dev shortcuts left on.** Look for auth bypasses, seed/test users, CORS set to `*`, and "skip verification" flags added during development.
- [ ] **URLs are not hardcoded to localhost.** Base URLs, OAuth redirect URIs, and webhook endpoints come from config and are registered with the provider for the production domain.

## 4. Build and Dependencies

- [ ] **Clean install works.** In a fresh clone or container, install and build from scratch using only the lockfile. It must not depend on something installed globally on your machine.
- [ ] **Runtime versions are pinned.** Set the language/runtime version explicitly (for example in an engines field, `.tool-versions`, or Dockerfile) to match what you tested.
- [ ] **Dev dependencies are not required at runtime.** If the production build prunes them, the app must still start.

## 5. Database and Migrations

- [ ] **Migrations run on production.** You know the exact command and who runs it. The schema in production matches the code.
- [ ] **Connection settings suit the host.** Connection limits, SSL requirements, and pooling differ from a local database. Serverless hosts often need a pooler.
- [ ] **A backup exists before the first migration.** See the backup and restore checklist.

## 6. Background Jobs and Schedules

- [ ] **Jobs have a runner in production.** A cron, queue worker, or scheduler that ran in your dev terminal does not exist on the host unless you set it up.
- [ ] **Job failures are visible.** Failed jobs are logged or alert you. Silent failure is the common case.
- [ ] **Jobs are safe to run twice.** Retries and overlaps should not duplicate emails, charges, or records.

## 7. Observability and Rollback

- [ ] **Errors reach you.** Production errors go to a log or error tracker you actually check.
- [ ] **There is a health check.** One URL or command that tells you the app is up and can reach its database.
- [ ] **You can roll back.** Know how to redeploy the previous version in a few minutes.
- [ ] **Smoke test after deploy.** Walk the three most important user flows on the live URL, not on localhost.

---

## Scoring

There are 23 checkboxes in total.

- **20-23:** Ready to ship.
- **14-19:** Fix the unchecked items first, starting with Sections 2, 3, and 5.
- **Under 14:** Do not deploy yet. Work through the sections in order.

Free to copy and share. Review AI-generated deploy configuration and code yourself before relying on it.
