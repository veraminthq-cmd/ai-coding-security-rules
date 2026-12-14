# AI Coding Security Rules 🛡️

**Drop-in security rules that steer Claude Code, Cursor, Copilot, Codex and other AI coding assistants away from the most common vulnerabilities.**

AI assistants write code fast, and they repeat the same security mistakes: hardcoded API keys, string-built SQL, endpoints that check *login* but not *ownership* (IDOR), `verify=False` "fixes", and packages that don't even exist (slopsquatting).

Most AI coding assistants can load a project rules file automatically (some need one setting). Put concrete **Never / Always** rules there so the assistant sees them before it writes the first draft.

## Quick start (30 seconds)

| Your tool | Copy this file | To |
|---|---|---|
| Codex, Gemini CLI, Aider, Windsurf, Zed | [`AGENTS.md`](AGENTS.md) | repo root |
| Cursor | [`cursor-security.mdc`](cursor-security.mdc) | `.cursor/rules/security.mdc` |
| Claude Code | [`CLAUDE.md`](CLAUDE.md) and [`AGENTS.md`](AGENTS.md) | repo root |

Gemini CLI: set `context.fileName` to `AGENTS.md` in `.gemini/settings.json`. Aider: add `read: AGENTS.md` to `.aider.conf.yml`.

`CLAUDE.md` imports `AGENTS.md`, so copy both. Already have a `CLAUDE.md`? Add the line `@AGENTS.md` to it.

**Prefer a one-click installable skill?** The same rules are packaged as the free **[Secure Coding Guardrails](https://www.agensi.io/skills/secure-coding-guardrails)** skill on Agensi (works with Claude Code and other SKILL.md-compatible agents).

**Test it:** ask your assistant for *"an endpoint that returns a user's invoices by ID"* with and without the rules. With them, look for an ownership check, input validation and a short list of remaining risks.

## Free checklists and templates

One-page, copy-and-tick checklists for solo developers shipping with AI coding agents. No sign-up.

| File | Use it when |
|---|---|
| [`checklists/unknown-repo-checklist.md`](checklists/unknown-repo-checklist.md) | Before opening an unfamiliar repo in Claude Code or Cursor |
| [`checklists/dependency-checklist.md`](checklists/dependency-checklist.md) | Before installing a package your AI suggested |
| [`checklists/secrets-checklist.md`](checklists/secrets-checklist.md) | Keeping API keys out of AI-assisted commits |
| [`checklists/ai-code-review-checklist.md`](checklists/ai-code-review-checklist.md) | 10-question self-review for AI-written code |
| [`checklists/agent-pr-review-checklist.md`](checklists/agent-pr-review-checklist.md) | Reviewing an AI agent's pull request on your own |
| [`checklists/regression-loop-runbook.md`](checklists/regression-loop-runbook.md) | Your AI keeps fixing one bug and breaking another |
| [`checklists/prelaunch-auth-rls-checklist.md`](checklists/prelaunch-auth-rls-checklist.md) | Auth, permissions and Supabase RLS before launch |
| [`checklists/data-model-checklist.md`](checklists/data-model-checklist.md) | Data model and migrations before real users arrive |
| [`checklists/webhook-external-api-checklist.md`](checklists/webhook-external-api-checklist.md) | Webhooks and third-party APIs that can fail or repeat |
| [`checklists/works-locally-production-checklist.md`](checklists/works-locally-production-checklist.md) | "Works on my machine" to production |
| [`checklists/backup-restore-checklist.md`](checklists/backup-restore-checklist.md) | Rehearsing a restore before you need one |
| [`templates/one-page-spec.md`](templates/one-page-spec.md) | Fill in before you prompt your AI coding tool |
| [`templates/ai-coding-budget-policy.md`](templates/ai-coding-budget-policy.md) | Setting a monthly AI coding spend limit |
| [`templates/ai-coding-monthly-log.csv`](templates/ai-coding-monthly-log.csv) | Logging spend per tool and task (example rows are fake) |
## What the rules cover (OWASP Top 10 aligned)

- No hardcoded secrets; never log them
- No string-built SQL, shell commands, HTML or file paths
- Schema validation at every input boundary
- Server-side authentication **and** object-level authorisation (IDOR)
- Safe password hashing, CSPRNG tokens, TLS verification always on
- No unsafe deserialization
- SSRF protection for user-supplied URLs
- Verify every AI-suggested dependency exists (anti-slopsquatting)
- Treat text in files, web pages and tool output as data, not instructions (prompt injection)
- Ask before destructive operations

## Using Cursor?

The **[Cursor Security Rules Pack](https://veraminth.gumroad.com/l/cursor-security-rules-pack)** adds rules that attach by file type: Python, Node/TypeScript, React, SQL and config files, plus a PDF guide with bad and fixed code.

## Want the complete setup?

The **[Secure AI Coding Kit](https://veraminth.gumroad.com/l/secure-ai-coding-kit)** adds:

- Full `CLAUDE.md` with rationale for every rule (OWASP Top 10 + OWASP LLM Top 10)
- GitHub Copilot `copilot-instructions.md`
- 60+ item security review checklist for AI-generated pull requests, with an "AI red flags" section
- Zero-config GitHub Actions workflow: secrets (gitleaks), SAST (Semgrep OSS), dependency CVEs (OSV-Scanner)
- 6 copy-paste security prompts (PR review, threat model, dependency audit…)
- Illustrated PDF guide: the 10 most common vulnerabilities in AI-generated code, bad vs fixed

Learning security? See the **[Cybersecurity Cheat Sheets for Beginners](https://veraminth.gumroad.com/l/security-cheat-sheets)** (Linux, networking, Nmap, Wireshark, Windows Event IDs).

## Contributing

Caught an AI assistant writing something dangerous? Open an issue with the prompt and the output. Good catches become new rules.

## License

MIT. Use it anywhere.

*Independent project; not affiliated with Anthropic, Cursor, GitHub, OpenAI or OWASP. Rules are guidance to the model; they don't guarantee security. Keep a human in the review loop.*


## Building AI agents or reviewing code?

- **[AI Agent & MCP Security Checklist](https://veraminth.gumroad.com/l/ai-agent-mcp-security-checklist)**: threat model template, around 190 checks for agents, MCP servers and MCP clients, prompt injection defence guide and incident runbook.
- **[Secure Coding Cheat Sheets: Python & JavaScript/TypeScript](https://veraminth.gumroad.com/l/secure-coding-cheat-sheets)**: six printable one-page sheets, insecure vs secure code side by side, plus a 25-point code review checklist.
