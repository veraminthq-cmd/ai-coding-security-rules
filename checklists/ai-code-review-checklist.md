# Free: "It runs" is not "it's safe" — a 10-question self-review for AI-written code

AI-generated code often works on the first run. That tells you it does what you asked, not that it is safe. Before you merge anything an AI agent wrote, answer these 10 questions. Any "no" or "don't know" means: stop and look.

## Scope
1. **Can I explain every changed file?** If the diff touched files I didn't ask about, why?
2. **Is the diff small enough to actually read?** If not, split it. Large diffs get skimmed.
3. **Did it add or change a dependency?** Check the package name is real, old enough and widely used (see our dependency checklist).

## Inputs & access
4. **Where does user input enter, and is it validated before use?** (queries, paths, shell commands, HTML)
5. **Does every endpoint check who is asking AND whether they may touch THIS record?** (auth + ownership, not just "logged in")
6. **Are new database tables protected (RLS/row policies) by default?**

## Secrets & side effects
7. **Any key, token or password in code, config, tests or logs?** Run a secret scan before commit.
8. **Does the code call out to a new URL/host, run a shell command, or write outside the project?**

## Proof
9. **Is there a test that fails without this change?** Run it. Then break the code on purpose and confirm the test goes red.
10. **What is the worst thing this could do if my assumption is wrong?** Write one sentence. If you can't, you haven't reviewed it.

## Drop-in CLAUDE.md block
```
## Review rules
- Keep each change under ~200 changed lines; propose a split otherwise.
- Never add a dependency without stating its name, purpose and why stdlib isn't enough.
- Every new endpoint: state who may call it and how ownership is checked.
- Never print, log or commit secrets; read them from environment variables.
- Add or update a test for each behavior change, and say how to run it.
- End each task with: files changed, what could go wrong, how I verified it.
```

These are instructions, not enforcement: an agent can miss or ignore them. Keep doing your own review, and run a real secret scanner.

---
Veramint Team

More free checklists: https://github.com/veraminthq-cmd/ai-coding-security-rules
