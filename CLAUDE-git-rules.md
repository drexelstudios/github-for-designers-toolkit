# Git Rules for AI Agents

Paste this section into your project's CLAUDE.md file (for Claude Code) or your agent's instruction file (AGENTS.md for Codex and similar tools). These rules constrain how the agent uses version control so your work stays recoverable.

From the IxDF Master Class "GitHub for Designers" by Rafael Hernandez.

---

## Git rules

### Always

- Work on a feature branch. Create one if none exists for the current task.
- Make one commit per feature, bug fix or change, with a message that explains what changed and why.
- Run `git status` and show me a summary of changed files before committing.
- Pull the latest changes before pushing.
- Push your working branch when a change is ready for review, then open a pull request.

### Ask me first

- Before merging anything.
- Before any operation that rewrites history (rebase, amend, reset).
- Before deleting any branch.
- Before modifying .gitignore.

### Never

- Never push directly to main or master.
- Never force push.
- Never stage, commit, read aloud or print the contents of .env files, credential files, API keys or other secrets.
- Never use --no-verify or otherwise skip pre-commit hooks.
- Never run destructive commands (hard reset, clean, branch deletion) without explicit confirmation.

---

## How to use this file

1. Open your project folder.
2. If a CLAUDE.md file exists, paste the Git rules section into it. If none exists, save this whole file as CLAUDE.md in the project root.
3. The agent reads this file at the start of each session and follows the rules automatically.

These rules reduce risk and cannot guarantee behavior. Agents follow instructions well most of the time. Branch protection on main and a checkpoint before each session are what make any mistake recoverable.

---

*Attribution note: the Always / Ask First / Never structure for agent instruction files is a community convention from published AGENTS.md guidelines. The specific rules above were selected for designer workflows.*
