# Docs Drift Checker

**A Claude skill that tells you which help docs a product launch just made stale, and drafts the fix.**

AI products ship every week. Help docs don't. Each launch leaves a trail of pages that are now wrong, incomplete or silent about the new thing, and customers find those gaps before the education team does.

Give this skill a launch post and your docs index. It gives you back:

- **a ranked list of stale pages** (must-fix, should-fix, nice-to-have)
- **drafted edits** in each page's own format
- **a 2-minute "what's new" lesson** customers can read the day the feature ships

So the education team reviews and approves instead of hunting.

## Example

Here it is on a sample launch: a made-up project-management app ships **Recurring Templates**, moves templates to a new sidebar tab and renames a button.

**It found 5 gaps,** including 2 must-fix pages that would send customers to a menu that no longer exists.

👉 [Read the full report](examples/fictional-taskloop-recurring-templates/report.md), with drafted edits and the micro-lesson. Input: [launch-note.md](examples/fictional-taskloop-recurring-templates/launch-note.md).

I've also run it on real public docs. It works best on any docs site that publishes an `llms.txt`.

## Why I built this

I'm Angela. I run Almost Peaceful, a relationship education organisation in Singapore and San Francisco, where I design and teach workshops and programmes. The hardest part of education was never writing the first version. It's keeping it true as things change.

In customer education, that problem shows up every time a product ships. This skill is my take on making doc upkeep a system instead of a scramble.

## How to use it

**In Claude (claude.ai or the desktop app)**
1. Download this repo as a ZIP (green **Code** button → **Download ZIP**), unzip it, then zip just the `docs-drift-checker` folder.
2. In Claude, go to **Settings → Capabilities → Skills** and upload that zip.
3. Start a chat: *"Check our docs for this launch: [paste post]. Docs: [your-docs-site]/llms.txt"*

**In Claude Code**
Copy the `docs-drift-checker` folder into `~/.claude/skills/`, then ask the same question.

## How it works

1. **Breaks the launch into facts:** new features, renamed items, changed steps, plan limits.
2. **Finds every page each fact touches:** catalogue tables, setup guides, related features, onboarding.
3. **Classifies each gap:** *Wrong* (says something untrue), *Missing* (left out of a list it belongs in), *Silent* (doesn't mention the new connection), *Orphaned* (nothing links to it).
4. **Drafts the edits,** marking anything inferred as `[confirm]` so nothing unverified ships.
5. **Writes the lesson** using Scene → Struggle → Shift → So what, a storytelling structure I use in workshops.


## What's next
- [ ] Run it automatically on every new release note (GitHub Action)
- [ ] Check video transcripts and in-product tooltips, not just docs
- [ ] A weekly "docs freshness" score per section

## Files
```
docs-drift-checker/SKILL.md     ← the skill
examples/fictional-taskloop-recurring-templates/
  launch-note.md                ← input
  report.md                     ← output
```

MIT licensed. Feedback and PRs welcome!
