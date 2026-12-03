# GitHub for Designers: The One-Page Cheat Sheet

From the IxDF Master Class "GitHub for Designers" by Rafael Hernandez.

---

## The mental model: three places your work lives

![Three places your work lives: working files, local history and GitHub, connected by commit, push and pull](images/three-places.png)

Almost every confusing moment is a question about which of the three places something lives. "I committed but it's not on GitHub" means it reached local history and was never pushed.

---

## The vocabulary, translated

| Git word | What it actually is |
|---|---|
| Repository | The project folder Git watches. Everything for one project lives here, including its checkpoint history. |
| Commit | A named checkpoint. Like final_v6 except Git keeps every version and you keep one file. |
| Branch | A separate save slot to experiment safely, like a side quest. The original stays untouched. |
| Pull request | Asking for feedback before your changes land. |
| Merge | Accepting changes into the main version. |

---

## A typical workflow

Practice it once with [Your first loop](first-loop.md).

One sequence, every time, whether you type it or the agent runs it:

**pull → branch → let the agent work → commit each change → push → open PR → read the diff → merge**

Pull first so you start from the latest shared version. In plain language, pull means "get the latest shared version and blend it into mine." Pulling before you push also makes merge conflicts rarer.

One more normal thing that looks alarming: switching branches changes which files are visible in your folder. Work on other branches isn't lost. Git shows one version at a time.

A merge conflict means two changes touched the same lines and Git is asking a person to pick. It's normal and nothing is lost.

---

## The five commands

The agent usually runs these for you. You supervise better when you can read them.

| Command | Plain language |
|---|---|
| `git status` | What changed since my last checkpoint? |
| `git add` | Choose which changes go into the next checkpoint. This choosing step is called staging. When tutorials say a file is "staged," they mean chosen for the next checkpoint. |
| `git commit -m "message"` | Create the checkpoint with a name. |
| `git push` | Send my checkpoints to GitHub. |
| `git checkout -b branch-name` | Start a safe duplicate space to experiment in. |

---

## Stay safe: set once, every time

| Set once | Every time |
|---|---|
| **Protect main.** Branch protection makes every change arrive as a pull request you approve. | **Checkpoint before an agent session.** No checkpoint before the damage means no recovery after it. |
| **Keep secrets out.** A .gitignore for credential files plus GitHub push protection. A secret committed to history stays there even after you delete it from the code. | **One change per commit.** Small checkpoints make rollback precise and review easy. |
| **Give your agent ask-first rules.** A CLAUDE.md or AGENTS.md file with what it always does, asks first and never does. | **Read the diff before you merge.** Did the agent touch only what you asked? |

The [guardrail setup checklist](guardrail-setup-checklist.md) in this repo walks through the set-once column in about fifteen minutes.

---

## When to slow down and look

Let the agent handle Git silently for routine work. Slow down and read the diff when a change heads for your main branch, before any large or risky session and whenever credentials or configuration files are involved.

Reading a diff is a design review of your own product. You don't need every line. You need to notice scope.

## Ask the agent in outcomes

You don't need to memorize commands. Describe what you want:

- "Make a checkpoint of this with a message about the header change."
- "Start a new branch for the pricing layout experiment."
- "What changed since my last commit?"

## When something breaks: three sentences to say

1. "Show me what changed since my last checkpoint." Look before you undo anything.
2. "Discard everything since my last checkpoint." This one is destructive, so your ask-first rules make the agent confirm first.
3. "Take me back to yesterday's checkpoint, on a new branch." You revisit an older save without losing today's work.
