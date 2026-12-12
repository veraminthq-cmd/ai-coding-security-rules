# Before You Launch an AI-Built App: A 1-Page Auth, Permissions, and Supabase RLS Checklist

For solo developers who let an AI assistant generate the backend and are about to go live. Takes about 30 minutes for a small app.

## Why this matters
Security reporting has described AI-generated apps shipping to production with misconfigured Row Level Security (RLS) in Supabase/Postgres, leaving user data readable or writable by people who should not have access. The pattern is simple: the app works in testing because you are logged in as yourself, but the database was never told who may see which rows. The public key (publishable or legacy `anon`) ships in your frontend by design, so for any table that key can reach, RLS is what decides which rows come back.

Key names: Supabase is replacing the legacy `anon` and `service_role` keys with publishable (`sb_publishable_...`) and secret (`sb_secret_...`) keys. In this list, "public key" means publishable or `anon`, and "secret key" means secret or `service_role`. Check the Supabase docs for the current deprecation timeline.

This checklist is for securing your own app. Run every check against your own project only.

## 1. RLS basics (every table in `public`)
- [ ] RLS is enabled on every table. List the ones that are not:
```sql
select schemaname, tablename, rowsecurity
from pg_tables
where schemaname = 'public' and rowsecurity = false;
```
- [ ] Every table with RLS enabled has at least one policy (RLS on with no policies blocks everything, which often tempts people to "fix" it with a wide-open policy).
```sql
select tablename, policyname, cmd, roles, qual, with_check
from pg_policies where schemaname = 'public' order by tablename;
```
- [ ] No policy uses `using (true)` or `with check (true)` on a table holding user data.
- [ ] Policies tie rows to the user: `using (auth.uid() = user_id)`. Confirm every user-owned table actually has a `user_id` (or equivalent) column that is NOT NULL.
- [ ] Check what new and changed rows are allowed to look like. INSERT policies use `with check`. UPDATE policies reuse `using` for the new row if you omit `with check`, so write it explicitly and confirm users cannot write rows owned by someone else or reassign ownership.
- [ ] Separate policies for SELECT / INSERT / UPDATE / DELETE where the rules differ. Do not let `for all` quietly grant more than you meant.

## 2. Keys and roles
- [ ] The secret key is never in frontend code, mobile bundles, `NEXT_PUBLIC_*` / `VITE_*` variables, or the git history. It bypasses RLS.
- [ ] Search your repo and build output for `sb_secret_` and `service_role` (a legacy key is a long JWT, so also search for your own key's first characters). Rotate or replace any key that ever appeared anywhere public.
- [ ] The public key is the only Supabase key in the client.
- [ ] Views: in Postgres, views run with the owner's rights by default and can bypass RLS. Use `security_invoker = true` (Postgres 15+) or avoid exposing them.
- [ ] `security definer` functions are reviewed, have a fixed `search_path`, and check `auth.uid()` inside.
- [ ] Table and function grants to `anon` are intentional:
```sql
select grantee, table_name, privilege_type
from information_schema.role_table_grants
where table_schema = 'public' and grantee in ('anon','authenticated');
```
- [ ] Functions are executable by `PUBLIC` by default in Postgres, so revoking from `anon` alone is not enough. List what each role can run, then revoke from `public, anon, authenticated` where not needed and grant back only what you intend:
```sql
select p.proname, p.prosecdef as security_definer,
       has_function_privilege('anon', p.oid, 'execute') as anon_can_run,
       has_function_privilege('authenticated', p.oid, 'execute') as user_can_run
from pg_proc p
join pg_namespace n on n.oid = p.pronamespace
where n.nspname = 'public';
```

## 3. Test it as an attacker would (against your own project)
- [ ] Log out and query each table with only the public key. You should get zero rows or an error for private data.
- [ ] Create two test users. As user A, try to read, update, and delete user B's rows by ID. All must fail. An update or delete blocked by RLS often returns no error and simply affects 0 rows, so check the data itself.
- [ ] Try to update your own row's `user_id`, `role`, `is_admin`, or `plan` field from the client. It must fail.
- [ ] Storage buckets: check whether each bucket is public and whether storage policies restrict reads/writes per user.

## 4. Auth and permissions in app code
- [ ] Authorization is enforced by the database or the server, not only by hidden buttons or client-side `if (isAdmin)` checks.
- [ ] Server routes and edge functions verify the session/JWT and check ownership before acting. Never trust a `userId` sent in the request body.
- [ ] Admin or role data lives in a table users cannot edit (not in user-editable metadata).
- [ ] Email confirmation, password reset, and OAuth redirect URLs are limited to your real domains. Remove leftover test/localhost URLs.
- [ ] Rate limiting or CAPTCHA on sign-up and login endpoints.

## 5. Make the AI help you check
Ask it: "List every table, whether RLS is enabled, and each policy in plain English. Flag any table where one user could read or change another user's rows." Then verify with the SQL above. Its answer is a lead, not proof.

## 6. Add a rule to your CLAUDE.md
```
Every new table must ship with RLS enabled and explicit per-user policies in the same migration.
Never use the service_role key in client code. Never write a policy with using (true) on user data without asking me.
After schema changes, show me the policy list and a two-user test plan.
```

## Quick rule
No RLS + public key + real user data = not ready to launch. Test with two accounts before you ship.

---
Veramint Team. Free to share. More checklists: https://github.com/veraminthq-cmd/ai-coding-security-rules
