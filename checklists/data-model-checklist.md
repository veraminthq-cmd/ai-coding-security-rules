# Data Model & Migration Pre-Launch Checklist (15 min)

A free checklist for solo developers who build with AI coding tools such as Cursor or Claude Code. AI assistants are good at producing a schema that works for a demo with a handful of rows. Real users, retries, deletions, and a second customer expose the gaps. Use this to review your schema and migrations before you ship.

How to use: open your schema file (or migration folder) and your main query code, then go through the boxes below. Mark a box only if you can point to the exact table, column, constraint, or migration that does it. "I think the AI did that" does not count.

This list is generic. Syntax and feature names differ between PostgreSQL, MySQL, SQLite, and ORMs, so check your database's own docs.

---

## 1. Keys and Relationships

- [ ] **Every table has a primary key.** Join tables and log tables too. Prefer a single, stable, non-meaningful key (an auto-increment integer or a UUID) over something that can change, like an email.
- [ ] **Foreign keys are declared as real database constraints.** A column named `user_id` is not a relationship until the database enforces it. Check the migration, not just the ORM model. SQLite does not enforce foreign keys unless `PRAGMA foreign_keys = ON` is set on the connection.
- [ ] **Each foreign key has a deliberate delete rule.** Decide CASCADE, SET NULL, or RESTRICT on purpose for each one. Confirm that deleting a parent cannot silently wipe data you need (such as orders) or leave orphans behind.

## 2. Constraints

- [ ] **Required columns are NOT NULL.** AI-generated schemas often leave everything nullable. Mark a column nullable only when "missing" is a real, meaningful state.
- [ ] **Natural uniqueness is enforced by a UNIQUE constraint.** Emails, usernames, external IDs, and slugs need a database-level unique constraint. An application-level "check first, then insert" is not enough under concurrent requests.
- [ ] **Limited-value fields are constrained.** Status, role, and type columns use an enum or a CHECK constraint (or a lookup table) so a typo cannot create an invalid state.

## 3. Indexes

- [ ] **Columns used in WHERE, JOIN, and ORDER BY are indexed.** Many databases do not index foreign key columns automatically. Check yours, and add indexes for the lookups your app does most.
- [ ] **You checked the slow queries against realistic data volume.** Run your query planner's explain command on a table filled with far more rows than your demo data. Look for full table scans on your main screens.

## 4. Money and Numeric Types

- [ ] **Money is stored as integers in the smallest unit** (for example, cents) or as a fixed-precision decimal type. Never use floating point for amounts.
- [ ] **Currency is stored next to the amount.** A bare `price` column breaks the day you support a second currency. Store a currency code, and keep totals and line items consistent.

## 5. Timestamps and Time Zones

- [ ] **Timestamps are stored in UTC with time zone awareness.** Use your database's timezone-aware timestamp type where it exists, and convert to the user's zone only when displaying.
- [ ] **Core tables have created_at and updated_at.** Confirm that updated_at actually changes on update (through a trigger or your ORM), rather than only being set on insert.

## 6. Soft Delete and Data Retention

- [ ] **Soft delete is applied consistently, or not at all.** If you use a `deleted_at` column, every read query must filter on it. Check lists, counts, joins, and search, not just the main query.
- [ ] **Unique constraints still work with soft-deleted rows.** A deleted user's email may block a new signup, or may allow duplicates, depending on how the constraint is written. Decide which you want and test it. Also decide when personal data is truly erased.

## 7. Multi-Tenant Data

- [ ] **Every tenant-owned table has a tenant or owner column** (such as `account_id` or `user_id`), set as NOT NULL and indexed. A table without one is easy to forget when you add a second customer.
- [ ] **Tenant scoping is enforced, not just remembered.** Check that every query filters by tenant, or that the database enforces it (for example, row-level security). In PostgreSQL, table owners, superusers, and roles with BYPASSRLS skip row-level security by default, so check which role your app connects as. Test by logging in as user A and trying to read, update, and delete user B's record by ID.

## 8. Migrations

- [ ] **All schema changes live in version-controlled migration files.** No manual edits to the production database. A fresh database built from migrations alone should match the schema you expect.
- [ ] **You have run each new migration's rollback (or have a written recovery plan).** Not every change can be reversed, and dropped data does not come back. Test on a copy of your data, and take a backup before you apply the change in production.
- [ ] **Destructive and locking changes are staged.** Dropping or renaming a column, adding a NOT NULL column to a large table, changing a type, or building an index on a large table can break running code or lock the table. Prefer small steps: add the new column, backfill it, switch the code, and only then remove the old column.

---

## Scoring

There are 19 checkboxes in total. Count the ones you checked.

| Score | What it means |
|-------|---------------|
| 17-19 | Solid. Run one last restore-from-backup test, then ship. |
| 13-16 | Good base. Fix the unchecked items before real users depend on it. |
| 7-12 | Gaps that can cause data loss, duplicates, or leaks between users. Prioritize sections 1, 2, 7, and 8. |
| 0-6 | Treat this schema as a demo. Do not store payments, accounts, or user data in it yet. |

Priority order if you are short on time: tenant scoping, foreign keys and NOT NULL, migration rollback and backups, then money types.

---

## Prompt Block: Paste Into Your AI Assistant

```
Review the database schema and migration files below.
Check each of these and report PASS or FAIL with the exact table,
column, or migration file, plus a minimal fix for each FAIL:

1. Every table has a primary key
2. Foreign keys are real database constraints, each with an explicit
   ON DELETE rule
3. Required columns are NOT NULL; nullable columns are justified
4. UNIQUE constraints exist for emails, external IDs, and slugs
5. Status/role/type columns use an enum or CHECK constraint
6. Foreign key and frequently queried columns are indexed
7. Money is stored as integer minor units or fixed-precision decimal,
   with a currency code
8. Timestamps are timezone-aware and stored in UTC; created_at and
   updated_at exist and update correctly
9. Soft delete (if used) is filtered in every read query and works with
   unique constraints
10. Every tenant-owned table has a NOT NULL, indexed tenant/owner
    column, and queries are scoped by it
11. Migrations are version-controlled, have a tested rollback or a
    recovery plan, and destructive changes are staged

Do not invent database-specific behavior. If something depends on my
database or ORM version, say so and tell me what to look up.

[PASTE YOUR SCHEMA / MIGRATIONS HERE]
```

Always read the AI's review critically and test on a copy of your data before changing production. A review is a second pair of eyes, not a guarantee.

---

More free security rules for AI-assisted coding: https://github.com/veraminthq-cmd/ai-coding-security-rules

Veramint Team
