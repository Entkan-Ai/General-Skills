---
name: lets-start
description: Run first, automatically, when starting, creating or setting up any engineering or coding project. Checks that git and GitHub are ready and asks the user before fixing anything.
---

# Let's Start

Make sure git and GitHub work before any project work begins. If something is broken, show it and ask before fixing it.

## When to run

- Run before writing code, scaffolding or installing dependencies, when the user starts a new project or opens one for the first time in this conversation.
- Run once per project per conversation.
- Skip it for general coding questions, single snippets, or when the user says to skip it.

## Step 1: Check

These commands only read. Run them from the project folder, one at a time, so that one failure does not hide the next. They work in PowerShell, bash and zsh.

| # | Check | Command | OK when |
|---|---|---|---|
| 1 | Git installed | `git --version` | Prints a version |
| 2 | Git identity | `git config user.name` and `git config user.email` | Both print a value |
| 3 | Project is a repo | `git rev-parse --show-toplevel` | Prints this project's folder |
| 4 | GitHub CLI installed | `gh --version` | Prints a version |
| 5 | GitHub login | `gh auth status` | Active github.com account is logged in |
| 6 | GitHub remote | `git remote get-url origin` | Prints the expected GitHub URL |
| 7 | Remote reachable | `git ls-remote origin` | Exits without an error; empty output is fine for a new repo |
| 8 | Working state | `git status --short --branch` | No conflicts, and not in the middle of a merge or rebase |

How to read the results:

- If check 1 fails, stop checking: the git checks depend on it.
- If check 3 prints a parent folder, such as the user's home folder, it is not OK. Say which folder is the repo. A parent that is clearly this project's monorepo is fine.
- If check 3 or 6 fails, skip the checks that depend on it and mark them "skipped".
- Checks 4 and 5 are optional when check 7 passes and the user does not need `gh`. Report them as a note, not a failure. Reaching a public repo does not prove push access, so say that push access is unconfirmed.
- Uncommitted changes are a note, not a failure. Never discard them.
- If a command waits for a password or login, stop it and mark that check as failed.
- Tell a network or sandbox error apart from a real login problem. If you cannot tell, say so.

**If you have no terminal** (for example, in a normal ChatGPT chat), do not claim that you checked anything. Give the user the commands above, ask them to paste the output, and wait. Tell them to remove any token from it first.

## Step 2: Report

Show a short list, one line per check, using ✅ OK, ❌ needs fixing, ⚠️ note or ⏭️ skipped. Report only what the commands actually returned.

## Step 3: Decide

**Everything is OK:** say "Git and GitHub are ready" and continue with the user's project request.

**Something is ❌:** stop before any project work. For each problem, give one line on what is wrong and one on the fix. Then ask:

> Git/GitHub isn't ready yet. Should I fix these, or do you want to do it yourself?

Wait for the answer. If the user wants to continue without fixing, respect that, mention once what will not work, and carry on.

## Step 4: Fix, only after a yes

| Problem | Fix |
|---|---|
| Git missing | Windows: `winget install --id Git.Git -e`. macOS: `xcode-select --install`. Debian/Ubuntu: `sudo apt install git` |
| Identity missing | Ask for the name and email, then set `git config --global user.name "NAME"` and `git config --global user.email "EMAIL"`. Offer their GitHub noreply address so that their real email stays private |
| Not a repo | Confirm the folder, then `git init -b main` |
| GitHub CLI missing | Windows: `winget install --id GitHub.cli -e`. macOS: `brew install gh`. Linux: follow the official GitHub CLI install guide |
| Not logged in | Ask the user to run `gh auth login` themselves and finish it in their browser |
| No remote | Ask whether a GitHub repo already exists. If yes: `git remote add origin URL`. If no: ask for the name and visibility, then `gh repo create NAME --private --source . --remote origin` |
| Remote unreachable | Check the URL, the login and the network, in that order. Show the exact error |
| Conflicts, or unfinished merge or rebase | Explain the state and let the user choose how to resolve it |

After installing something, the terminal may need to be reopened before the command is found.

After fixing, run the failed and skipped checks again. Continue only when they pass or the user chooses to go on. If the same fix fails twice, stop and show the error.

## Rules

- Never ask for, print or store a password, token or private key. Logging in is always the user's step.
- Default to a **private** repo. Create a public one only when the user says so.
- Never force push, reset, clean, delete, or replace an existing remote as part of this skill.
- A yes to fixing the setup is not a yes to commit or push. Ask separately.
- Before a first commit, make sure `.gitignore` covers `.env` files, keys and dependency folders.