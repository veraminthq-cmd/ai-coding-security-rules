# Regression Loop Escape Runbook for Solo Devs Using AI Coding Agents

You fix one bug, the agent breaks the thing it fixed yesterday. Stop prompting harder. Use this runbook. ~15 minutes to set up, then 5 minutes each time you get stuck.

## 1. Spot the loop (any 2 = stop and reset)
- [ ] The same bug came back after you "fixed" it.
- [ ] Fix #3 for one problem touches files unrelated to that problem.
- [ ] The agent re-introduces code or patterns you told it to remove earlier.
- [ ] The agent says "I apologize" or retries the same approach with small wording changes.
- [ ] The session is long and the agent seems to have forgotten early decisions (context was compacted or truncated).

## 2. Checkpoint before every change
- [ ] Commit before each prompt that edits code (a WIP commit is fine). One prompt = one commit. `git stash` is not a checkpoint: it takes your changes out of the working folder.
- [ ] Commit messages say what the change was meant to do, not "fix".
- [ ] You can name the last commit where the feature worked (the "last good commit").
- [ ] Tests or a 3-step manual check exist for that feature, and you ran them at that commit.

## 3. Reset instead of pushing on
- [ ] Save the broken state first (commit it on a throwaway branch), so reverting cannot lose work.
- [ ] `git diff <last-good-commit>` and read what changed (`git status` also lists new, untracked files, which the diff leaves out). Revert everything unrelated to the bug.
- [ ] Start a NEW session. Do not paste the whole old conversation.
- [ ] Give the new session only: (a) a 5-line description of the app, (b) the single failing behavior, (c) the exact expected behavior, (d) the files involved.
- [ ] Ask for a diagnosis first ("explain why this fails, change nothing"), then approve one small fix.

## 4. Pin decisions so they survive resets
- [ ] Keep a `DECISIONS.md` (or a section in your agent's instruction file): one line per decision, e.g. "Auth uses X, do not replace".
- [ ] Add "Do not change" notes for files/functions that finally work.
- [ ] For each bug you fixed, add a test or assertion that fails without the fix, so a regression is caught by a command, not by memory.

## 5. Write a 5-line loop log
- [ ] What looped, which commit was last good, what the root cause was, what finally fixed it, what test now guards it.

## Quick score
Section 1 lists symptoms, so leave it out. Count checked boxes in sections 2-5 (13 total). 11+: you are well set up to escape a loop. 6-10: add checkpoints (section 2) first. 0-5: start with sections 2 and 4 today.

*Free checklist by Veramint Team. Generic guidance, not tied to any specific tool.*
