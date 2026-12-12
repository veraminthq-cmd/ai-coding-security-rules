# Solo Review Checklist for AI Agent Pull Requests (10 minutes)

When you are the only reviewer, the risk is not that the agent writes bad code. It is that you merge a diff you never really read. Run this before every merge of an agent-authored PR.

## 1. Scope (2 min)
- [ ] The PR does what the task asked, and nothing else. Skim the file list: any file you did not expect?
- [ ] No unrelated refactors, renames, or "cleanup" mixed in. If there are, ask the agent to split them out.
- [ ] Diff is small enough to read fully. If not, split it; do not skim and approve.
- [ ] No changes to lockfiles, CI config, agent config (`.claude/`, `.mcp.json`, `CLAUDE.md`), auth, payment, or permission files unless the task was about them. Check this before you run the branch.

## 2. Tests (3 min)
- [ ] New or changed behavior has a test that fails without the change (undo the code change but keep the new test, run it, see it fail).
- [ ] The agent did not delete, skip, or loosen existing tests/assertions to get green. Search the diff for `skip`, `xfail`, `.only`, removed `assert` lines.
- [ ] You ran the tests yourself, locally or in CI you control, not just the agent's "tests pass" message.

## 3. Risk spots (3 min)
- [ ] No secrets, tokens, or real URLs/IDs added. New `.env` keys are listed in `.env.example` with placeholder values only.
- [ ] New dependencies: real package, expected name, maintained. (Typos and look-alike names are a known attack route.)
- [ ] Input from users/network is validated before it reaches a query, shell command, file path, or HTML.
- [ ] Destructive operations (delete, migrate, overwrite) are guarded and reversible.

## 4. Reversibility (2 min)
- [ ] You can revert this PR with one `git revert` and the app still works. (Squash merge gives one commit; a merge commit needs `git revert -m 1`. Reverting code does not undo a database migration.)
- [ ] Database migrations have a way back, or you have a fresh backup first.
- [ ] Merge to a branch/preview first when the change touches anything users see.

## Decide
- All boxes checked → merge.
- Any unchecked box in sections 2 or 3 → do not merge. Ask the agent to fix it, then re-run this list.
- Unchecked box in section 1 or 4 → fix it, or write down why you accept it. A box that does not apply counts as checked.
- Not sure what a chunk of the diff does → that chunk is the reason not to merge yet.

*Free from Veramint. Use, copy, and adapt freely.*
