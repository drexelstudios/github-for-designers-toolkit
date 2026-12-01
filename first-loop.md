# Your first loop

Run the habit loop once, start to finish, on a practice project where nothing can break. About twenty minutes.

From the IxDF Master Class "GitHub for Designers" by Rafael Hernandez.

**pull → branch → let the agent work → commit each change → push → open PR → read the diff → merge**

You type plain-English prompts. The agent runs the Git commands. Your job is to read what it is about to run before you approve it.

> GitHub's interface changes over time, so button labels may differ slightly from what's written here.

---

## Before you start

- [ ] On github.com, create a new repository named `first-loop`. Tick "Add a README file" so it has something in it.
- [ ] Protect its main branch with Guardrail 1 from the [guardrail setup checklist](guardrail-setup-checklist.md). Leave the approval count at 0 for this exercise.
- [ ] Open a terminal in a folder where you keep projects and start your agent (for example, type `claude` for Claude Code).
- [ ] Ask it: *"Clone my GitHub repository first-loop into this folder and open it."* If it asks you to sign in to GitHub, follow its steps.

---

## The loop

### 1. Pull
> "Make sure I'm on main and have the latest version from GitHub."

Starting from the latest shared version makes merge conflicts rarer.

### 2. Branch
> "Start a new branch called add-about-line."

Your save slot for this change. Main stays untouched.

### 3. Let the agent work
> "Add one line under the title in the README: This is my practice repo for the habit loop."

### 4. Commit
> "Show me what changed, then make a checkpoint with a message about the new line."

Check the summary. One file, one line.

### 5. Push
> "Push this branch to GitHub."

Your checkpoint now lives in the third place: GitHub.

### 6. Open a pull request
On your repository page, click **Compare & pull request**, then **Create pull request**. You can also ask the agent: *"Open a pull request for this branch."*

### 7. Read the diff
Open the **Files changed** tab. Ask one question: did the agent touch only what I asked for? You should see a single added line in README.md.

### 8. Merge
Click **Merge pull request**, then **Confirm merge**. Your change is now part of main.

### Back to 1
> "Switch back to main and pull the latest."

The loop is closed, and you're ready for the next change.

---

## Run it again, with a twist

Repeat the loop, and in step 3 ask for something a little vaguer:

> "Make the README feel more welcoming."

Then in step 7, read the diff slowly. Count how many lines changed. Did the agent change anything you didn't expect? Noticing scope is the whole skill. If something surprises you, ask the agent to undo that part before you merge.

---

## Practice reading a real diff

Want to see what an unrequested change looks like before it happens to you? Open [Checkpoint Café](https://github.com/drexelstudios/checkpoint-cafe), the demo repository from the class, and go to pull request #1, "Change menu button to green." Read the **Files changed** tab and find the change nobody asked for. It's left open on purpose, so you can look but not merge.

---

## If something goes wrong

- **"Push rejected" or "protected branch":** the agent tried to push to main. That's Guardrail 1 working. Ask it to push to a branch instead.
- **"Merge conflict":** two changes touched the same lines. Nothing is lost. Ask the agent to show you both versions and pick one.
- **"I committed but it's not on GitHub":** the checkpoint reached local history and was never pushed. Go back to step 5.
