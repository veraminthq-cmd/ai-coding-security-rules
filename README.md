# AI Coding Security Rules 🛡️

**Drop-in security rules that stop Claude Code, Cursor, Copilot, Codex and other AI coding assistants from writing the most common vulnerabilities.**

AI assistants write code fast, and they repeat the same security mistakes: hardcoded API keys, string-built SQL, endpoints that check *login* but not *ownership* (IDOR), `verify=False` "fixes", and packages that don't even exist (slopsquatting).

Every major assistant reads a project rules file on every request. Put concrete **Never / Always** rules there and the first draft gets dramatically safer.

## Quick start (30 seconds)

| Your tool | Copy this file | To |
|---|---|---|
| Codex, Gemini CLI, Aider, Windsurf, Zed, Claude Code\* | [`AGENTS.md`](AGENTS.md) | repo root |
| Cursor | [`cursor-security.mdc`](cursor-security.mdc) | `.cursor/rules/security.mdc` |

\*Claude Code reads `CLAUDE.md`; you can rename `AGENTS.md` or reference it from your `CLAUDE.md`.

**Prefer a one-click installable skill?** The same rules are packaged as the free **[Secure Coding Guardrails](https://www.agensi.io/skills/secure-coding-guardrails)** skill on Agensi (works with Claude Code and other SKILL.md-compatible agents).

**Test it:** ask your assistant for *"an endpoint that returns a user's invoices by ID"* with and without the rules. With them you should get an ownership check, input validation and a short list of remaining risks.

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

*Independent project; not affiliated with Anthropic, Cursor, GitHub, OpenAI or OWASP. Rules reduce risk; they don't guarantee security. Keep a human in the review loop.*


## Building AI agents or reviewing code?

- **[AI Agent & MCP Security Checklist](https://veraminth.gumroad.com/l/ai-agent-mcp-security-checklist)**: threat model template, around 190 checks for agents, MCP servers and MCP clients, prompt injection defence guide and incident runbook.
- **[Secure Coding Cheat Sheets: Python & JavaScript/TypeScript](https://veraminth.gumroad.com/l/secure-coding-cheat-sheets)**: six printable one-page sheets, insecure vs secure code side by side, plus a 25-point code review checklist.
