# Guardrail Setup Checklist

The set-once guardrails: three one-time setups per project. About fifteen minutes total. Do these before your first serious AI agent session.

From the IxDF Master Class "GitHub for Designers" by Rafael Hernandez.

> Note: GitHub's interface changes over time and menu labels may differ slightly from what's written here. The setting names are searchable inside GitHub's Settings page if a menu has moved.

---

## Guardrail 1: Protect your main branch

**Why:** so no agent (and no rushed human) can push directly to main. Every change arrives as a pull request you review and approve.

- [ ] Open your repository on github.com
- [ ] Go to Settings, then find Branches (or Rules / Rulesets, depending on your interface version)
- [ ] Add a protection rule for the `main` branch
- [ ] Enable "Require a pull request before merging"
- [ ] Optional: if a teammate reviews your work, also require 1 approval. Working solo, leave the approval count at 0, because GitHub won't let you approve your own pull request.
- [ ] Make sure the rule applies to you too. Your agent works with your account, and you own the repository, so an exception for admins is an exception for the agent. In a classic branch rule, tick "Do not allow bypassing the above settings." In a ruleset, leave the bypass list empty.
- [ ] Save

**Availability note:** branch protection is free for public repositories. For private repositories it needs a paid plan such as GitHub Pro. On the free plan you can still set the rule, but GitHub won't enforce it, so the test below is how you find out.

**Test it:** ask your agent to push a trivial change directly to main. It should fail. That failure is the guardrail working.

---

## Guardrail 2: Keep secrets out

A secret that lands in history stays in history even after you delete it from the code. Two layers work together.

### 2a. Create a .gitignore before anything else

**Why:** a .gitignore prevents entire files from ever being staged, including credentials that no scanner would recognize.

- [ ] In your project root, create a file named exactly `.gitignore`
- [ ] Add at minimum these lines:

```
# Credentials and configuration
.env
.env.*
*.pem
*.key

# Dependencies and build output
node_modules/
dist/
build/

# Operating system noise
.DS_Store
```

- [ ] Commit the .gitignore file itself (it belongs in the repo; the files it lists do not)

**Test it:** create a dummy .env file with fake content, then ask your agent to run `git status`. The .env file should not appear in the list.

### 2b. Turn on secret push protection

**Why:** this is the second layer, for secrets that slip past your .gitignore. GitHub blocks pushes containing recognized credential patterns (API keys from major providers) before they ever reach the repository.

- [ ] In your repository, go to Settings, then find the Code security section
- [ ] Locate Secret scanning
- [ ] Enable Push protection

**Availability note:** this feature is free for public repositories. For private repositories, availability depends on your GitHub plan. Check your repository's Code security settings to confirm what your plan includes.

---

## Guardrail 3: Give your agent ask-first rules

**Why:** the agent reads an instruction file at the start of every session. Rules there decide what it does on its own, what it asks you about first and what it never does.

- [ ] Open [CLAUDE-git-rules.md](CLAUDE-git-rules.md) in this repo
- [ ] Follow its "How to use this file" steps to add the rules to your project's CLAUDE.md (or AGENTS.md for other agents)
- [ ] Commit the file so the rules travel with the project

**Test it:** ask your agent to merge a branch. It should stop and ask you first.

---

## Every time: the habits that make these matter

Settings keep working once configured. Habits only work when you repeat them:

- [ ] Before every agent session: make a checkpoint (commit your current state), even with a plain message like "checkpoint before session"
- [ ] During the session: one change per commit
- [ ] Before you merge: read the diff and check the agent touched only what you asked

---

## If a secret already got committed

1. Rotate the credential immediately (generate a new key at the provider and revoke the old one). This is the step that actually protects you.
2. Remove it from the current code and commit.
3. Understand that the old commit still contains it. Cleaning history is possible with specialized tools but rotation is the real fix. If the repo is public, treat the key as compromised from the moment it was pushed.
