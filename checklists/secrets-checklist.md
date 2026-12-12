# Keep API Keys Out of AI-Assisted Commits: A 1-Page Checklist

For solo developers who let an AI coding assistant edit files and run git. Takes about 10 minutes once, then a few seconds per commit.

## Why this matters
AI assistants read your project files, including `.env` and tool config, and then write code and commit messages for you. A key that sits in plain text anywhere in the working folder can end up in a commit, a log, or a pasted snippet. GitGuardian's State of Secrets Sprawl 2026 reports that Claude Code co-authored commits on public GitHub leaked secrets at 3.2%, against a 1.5% baseline for all public commits. That is a correlation, not proof the tool caused it. The habit is worth building either way.

Source (verify yourself): https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/

## 1. Keep secrets out of reach of the assistant
- [ ] Real keys live in `.env` (or a secrets manager), never in source files, README examples, or tests.
- [ ] `.env`, `.env.*`, `*.pem`, `*.key`, `secrets/` are in `.gitignore` BEFORE the first commit (add `!.env.example` after them so the template still gets committed).
- [ ] Commit a `.env.example` with fake placeholder values so the assistant has a safe template to copy.
- [ ] Add deny rules in your assistant's settings so it cannot read `.env*` or key files (check your tool's docs for the exact permission syntax). A read rule may not stop a script the assistant runs from opening the file, so use a sandbox if that matters.
- [ ] Use separate, low-privilege, short-lived keys for development. Never your production key.

## 2. Check tool and MCP config
- [ ] Open your MCP / agent config files. Any token pasted directly as a string? Move it to an environment variable.
- [ ] Is that config file inside a git repo? If so, ignore it or keep it in your home folder instead.
- [ ] Do not paste keys into chat prompts. Pasted text can end up in logs and history.

## 3. Add a scanner before the commit
- [ ] Install a pre-commit secret scanner (for example gitleaks or detect-secrets) and run it on staged files.
- [ ] Scan your full git history once too, for example `gitleaks git .` (detect-secrets checks current files, not old commits).
- [ ] Turn on your Git host's secret scanning / push protection if it is available for your repo.

## 4. Review what the AI is about to commit
- [ ] Run `git diff --staged` and read it. Search the diff for `key`, `token`, `secret`, `password`, `Bearer`, `sk-`.
- [ ] Look at new files the assistant created: config dumps, debug logs, test fixtures with real responses.
- [ ] Never let the assistant run `git add -A` or `git push` unattended on a repo with real credentials nearby.

## 5. If a key did leak
1. Revoke or rotate the key at the provider first. Deleting the commit is not enough, because the key is already exposed.
2. Check the provider's usage logs for activity you do not recognise.
3. Then clean history (git filter-repo or BFG) if the repo is shared, and force-push with care.
4. Add the scanner from step 3 so it cannot repeat.

## Quick test
Ask yourself: if my assistant printed my whole working folder into a public chat right now, would any real credential show up? If yes, fix section 1 first.

---
Free from Veramint Team. More free checklists and security kits: https://veraminthq-cmd.github.io/veramint/
