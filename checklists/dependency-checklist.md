# Before You `npm install` or `pip install` What Your AI Suggested: A 1-Page Checklist

For solo developers who let an AI assistant write code and then paste the install line. Takes about 2 minutes per new package.

## Why this matters
Language models sometimes suggest package names that do not exist. A reported study found different top models invented the same fake PyPI and npm names repeatedly (not peer reviewed; I found no confirmed real-world abuse). The risk is simple: if a name is predictable and unclaimed, someone can register it and put code in it. You would then install it yourself.

Source: https://www.infoworld.com/article/4200884/top-ais-invent-same-fake-pypl-and-npm-package-names.html

## 1. Before you install (every new package)
- [ ] Type the name into the registry website yourself (npmjs.com / pypi.org). Do not trust a link or command from the chat.
- [ ] Does it exist? If it does not, stop. Ask the AI what it meant, or search for the real library.
- [ ] Is the name exactly right? Check for look-alikes: `requests` vs `request`, `python-dateutil` vs `dateutil`, swapped hyphens/underscores, extra letters.
- [ ] Age and history: first published last week with one version? Be suspicious.
- [ ] Downloads and maintainers: tiny numbers for something the AI called "the standard library for X" is a stop sign.
- [ ] Repository link: does it point to a real repo whose code matches the package, with real commit history?
- [ ] Does the README match what the AI said it does?

## 2. Read what runs at install time
- [ ] npm: check `scripts` in its `package.json` for `preinstall`, `install`, `postinstall`, `prepare`.
- [ ] Python: look for `setup.py` doing network calls or `exec`/`eval`, and unusual build hooks in `pyproject.toml`.
- [ ] npm 12 and later skip dependency install scripts unless you approve them: read a script before approving it. On older npm, use `npm install --ignore-scripts` for packages you do not know well.
- [ ] Python: `pip install --only-binary :all: <name>` refuses source packages, so no build script runs at install. The installed code can still run when imported.

## 3. Install safely
- [ ] Use a virtualenv / project folder, not a global install. This separates packages, it is not a sandbox: package code can still read your files.
- [ ] Pin the exact version in your lockfile and commit the lockfile.
- [ ] Do the first install in a throwaway environment with no real API keys, SSH keys, or cloud credentials loaded.
- [ ] Run `npm audit` / `pip-audit` after install (they catch known issues only, not brand-new malicious packages).

## 4. Make the AI help you check
Ask it: "List every third-party package you used. For each, give the official repo URL and why you chose it. Mark any you are not sure exists." Then verify the list yourself using section 1. Its answer is a lead, not proof.

## 5. Add a rule to your CLAUDE.md
```
Never add a new dependency without telling me its exact name, registry URL, and repo URL first.
If you are not certain a package exists, say so instead of guessing.
Prefer the standard library or packages already in the lockfile.
```

## Quick rule
New name + no history + AI-suggested = verify by hand before it touches your machine.

---
Veramint Team. Free to share. More checklists: https://github.com/veraminthq-cmd (see repo README for the free rules pack).
