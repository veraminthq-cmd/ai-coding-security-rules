# Backup & Restore Rehearsal Checklist for Solo Devs Using AI Coding Agents

A backup you have never restored is a guess. Use this before letting an AI agent touch anything connected to production data. ~30 minutes.

## 1. Separate what the agent can reach
- [ ] Agent works against a local/staging database, never production credentials.
- [ ] Production connection strings are not in `.env` files the agent can read.
- [ ] Agent tokens are scoped read-only where possible (no DROP/DELETE/admin rights).
- [ ] Destructive commands (`rm -rf`, `DROP`, `TRUNCATE`, `terraform destroy`, force-push) require your manual confirmation in the agent's permission settings. (Command rules are a speed bump, not a boundary: a script can do the same thing. Limiting what the credentials can do matters more.)

## 2. Backups live somewhere else
- [ ] At least one backup is stored outside the same volume/account/project as the live data.
- [ ] The credentials that can delete the live data cannot also delete the backup.
- [ ] Backups are automatic (scheduled), not "when I remember".
- [ ] You know the retention: how many days/versions are kept.
- [ ] Code is in a git remote you control; the agent cannot force-push to the main branch (branch protection on, and the agent's token has no admin rights that could turn it off; on GitHub Free, protected branches are for public repos only).

## 3. Rehearse the restore (the part people skip)
- [ ] Pick the latest backup. Restore it into a NEW empty database/project (not over the live one).
- [ ] Run the app against the restored copy. Log in, open 3 key pages, create one record. **First turn off outgoing email, payments, webhooks and scheduled jobs**, or the copy may act on real users. It holds real data: protect it and delete it afterwards.
- [ ] Write down: how long it took, which steps were unclear, what was missing (env vars, storage files, migrations).
- [ ] Check non-database data too: uploaded files, secrets/config, DNS/domain settings.

## 4. Write a 10-line recovery note
- [ ] Where backups are, how to restore (exact commands), who/what holds the credentials.
- [ ] Store it outside the repo the agent edits (printed or in a separate notes app).

## 5. Repeat
- [ ] Put a recurring reminder (monthly) to re-run section 3.
- [ ] Re-run it after any major schema change or hosting change.

## Quick score
Count the checked boxes: (17 boxes total) 0-8 = high risk, 9-14 = patchy, 15-17 = solid. This is a self-check aid, not a guarantee.

Context: public write-ups describe cases where an AI agent deleted production data along with backups stored in the same place. The common lesson is separation of access and an off-volume backup.

— Veramint Team
