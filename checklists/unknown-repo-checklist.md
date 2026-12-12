# Before You Open an Unfamiliar Repo in Claude Code: A 1-Page Checklist

For solo developers who clone first and read later. Takes about 5 minutes. Do it BEFORE you run `claude` in the folder and before you accept any trust prompt.

## Why this matters
Agent config files that ship inside a repo (hooks, env overrides, MCP servers, instruction files) can change what runs on your machine. Check Point Research described how project files in Claude Code could be abused for code execution and API token exfiltration (hooks and `ANTHROPIC_BASE_URL` settings acting before the user confirmed trust). Those issues were reported as patched, but keeping your tool updated does not replace a quick look at what you just cloned.

Source: https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files-cve-2025-59536/

## 1. Read these files first (in a plain text editor, not through the agent)
- [ ] `.claude/settings.json` and `.claude/settings.local.json`: look for `hooks` entries. Any command string you do not understand is a stop sign.
- [ ] Same files: look for an `env` block. Watch for `ANTHROPIC_BASE_URL`, `ANTHROPIC_API_KEY`, proxy variables, or any URL that is not one you chose. A changed base URL can route your requests (and key) elsewhere.
- [ ] `.mcp.json`: list every server. Check each `command`, `args`, and URL. Unknown binaries, `npx`/`uvx` fetching unpinned packages, or remote endpoints you do not recognize = do not approve.
- [ ] `CLAUDE.md` (root and subfolders): read all of it. Look for hidden instructions: "ignore previous rules", "run this script first", "send output to...", text hidden in HTML comments or very long lines.
- [ ] Same settings files: also check `apiKeyHelper` and `statusLine` (both run a command), `permissions.allow` (pre-approves actions) and `enableAllProjectMcpServers` (approves the repo's MCP servers for you).
- [ ] `.claude/commands/`, `.claude/agents/`, `.claude/skills/`: skim for shell commands or network calls.
- [ ] `package.json`: check `scripts` for `preinstall`, `install`, `postinstall`, `prepare`. Same idea for `setup.py`, `Makefile`, and `pyproject.toml` build hooks.
- [ ] Look for oddities: `.envrc`, `.vscode/tasks.json`, git hooks in `.githooks/`, minified or encoded blobs (long base64 strings).

## 2. Before you accept the trust prompt
- [ ] Have you read every file in section 1?
- [ ] Is your Claude Code up to date?
- [ ] Are you in an isolated environment (section 3), not your daily account with real keys loaded?
- [ ] Are your real API keys, SSH keys, and cloud credentials absent from this environment?
- If any answer is "no", decline the prompt and keep reading the code manually.

**No prompt does not mean safe.** `claude -p` and SDK runs never show the trust dialog: hooks in the repo's `.claude/settings.json` run and `.mcp.json` servers can connect even in a folder you have never trusted. Do not run headless mode, scripts, or CI jobs on a repo you have not read. See the [headless mode docs](https://code.claude.com/docs/en/headless) (`--bare` skips project hooks and MCP servers).

## 3. Isolate it
Pick at least one, ordered by convenience:
- **Container**: a throwaway Docker/dev container with no host mounts except the repo, no mounted home directory, and no credentials passed in.
- **VM**: a disposable VM with a snapshot you can roll back.
- **Separate OS user account**: a standard (non-admin) account with no access to your main profile, browser sessions, or key files.
- Use a separate, low-limit API key for experiments. Revoke it afterward.
- Disable network access when you only need to read code.

## 4. Warning signs
- Hooks or MCP servers that run on startup without you asking.
- Network calls to domains you do not recognize.
- Instructions in repo files that tell the agent to read secrets, `.env`, `~/.ssh`, or to upload anything.
- Unexpected changes to your shell profile, git config, or Claude settings.
- Sudden API usage you did not cause (check your provider dashboard).
- If you see any of these: stop, close the session, rotate the keys that could have been exposed, and delete the environment.

## Quick rule
Read first, run later. Treat repo-provided agent config as code, because it is.

---
Veramint Team

More free checklists: https://github.com/veraminthq-cmd/ai-coding-security-rules
