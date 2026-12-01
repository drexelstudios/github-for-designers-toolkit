# Visual checkpoint: see the change before you merge

A diff tells you which lines changed. A visual checkpoint shows you what changed on the page. It takes screenshots of your site before and after a pull request, puts them side by side and draws a box around every difference it finds.

It's the canvas from the class: the menu button turning green was boxed in blue as asked, and the footer hours changing was boxed in red as not asked.

![Visual checkpoint for checkpoint-cafe PR #1: before and after screenshots side by side, the button color change boxed in blue as asked and the opening hours change boxed in red as not asked](images/visual-checkpoint-pr1.png)

Use it **alongside** the diff. A visual check can't see changes that don't render, like a secret in a config file, a deleted test or a broken link that only fails on click. Reading the diff is still the baseline.

## The prompt

Open your project with your AI agent and paste this. You only need to do it once. After that, the agent can reuse the tool for every pull request.

```text
Build me a visual checkpoint tool for this project that I can rerun on any pull request.

What it should do:
1. Take a pull request number or a branch name. Compare it with the point where it
   branched off main (the same comparison GitHub uses for "Files changed").
2. Run the site locally for both versions. If the project has a dev server, use it.
   If it's plain HTML, open the files directly.
3. Take full-page screenshots of the same pages in both versions, at a desktop width
   (1280px) and a phone width (390px). Start with the home page and any page the pull
   request touches.
4. Find every region that changed. Compare page elements (headings, buttons, images,
   text blocks) between the two versions rather than raw pixels, so an element that
   only moved because something above it grew or shrank isn't flagged. Box only what
   was added, removed or actually looks different, and ignore differences smaller
   than a few pixels.
5. Build one HTML page I can open in my browser:
   - Before on the left, after on the right, at the same size.
   - A numbered box around each changed region, in the same place on both sides.
   - Under the screenshots, a card for each change with a zoomed-in before and after.
6. Read the pull request title and description and label each change "Asked" or
   "Not asked" based on what was requested. Use blue boxes for asked and red for
   not asked. If you're unsure, label it "Check" and tell me why.
7. Save the page in a folder called visual-checkpoints/ named after the pull request,
   and add that folder to .gitignore so the screenshots never get committed.

Use whatever tools fit this project (Playwright is a good default for screenshots).
Ask me before installing anything. When it's done, run it on the most recent pull
request, open the page and tell me how to run it again next time.
```

## Running it again

Once the tool exists, a single line is enough:

> "Run the visual checkpoint on pull request #12."

Then open the page, look at every box and ask yourself the same question as with the diff: **did the agent touch only what I asked?**

## Keep a visual record (optional)

The canvas is also a quick way to remember a change later. Six months from now, a before and after tells you what a merge was about faster than the diff or the commit message.

The pull request is the best place to keep it. That's where the title, the description and your review already live, and every merge on main links back to its pull request.

Ask your agent once:

> "From now on, when you run the visual checkpoint, also save a PNG of the canvas and draft a short pull request comment that lists each change and whether it was asked."

Then, before you merge:

1. Open the pull request on GitHub and paste the drafted comment.
2. Drag the PNG into the comment box. GitHub uploads it and adds it to the comment.
3. Post the comment, then merge.

Two things to keep in mind:

- **Public repos show everything.** If the repository is public, anyone can see the screenshots. Check them for private content before you post.
- **Keep the screenshots out of the code.** Leave visual-checkpoints/ in .gitignore. The comment is the record, so the repository doesn't grow with every image.

## When it gets noisy

- **Moving things show up as changes.** Animations, carousels, today's date or random images change between screenshots. Ask your agent to pause animations and freeze dates while it takes them.
- **One change can push everything below it down.** The prompt asks the agent to compare page elements so moved content isn't flagged. If you still see a box covering most of the page, the real change is usually at the top of that box. Look there first, and ask the agent to tighten the comparison.
- **Nothing found doesn't mean nothing changed.** Check the diff for files that don't render.
