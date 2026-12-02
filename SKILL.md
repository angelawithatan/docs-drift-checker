---
name: docs-drift-checker
description: Check a product's help docs against a new launch or release note. Lists which pages, lessons and videos the change makes stale, drafts the edits, and writes a short "what's new" lesson. Use when a feature ships, when asked "what docs does this launch break?", or for a regular docs freshness audit.
---

# Docs Drift Checker

Product teams ship faster than help docs can keep up. Every launch leaves some pages wrong, some incomplete and some silent about the new thing. This skill finds those pages and drafts the fix, so a customer education team spends its time reviewing, not hunting.

## Inputs

Ask for whatever is missing, then start.

1. **The change.** A launch post, release note, changelog entry, LinkedIn announcement or Slack message. A link or pasted text both work.
2. **The docs.** In order of preference:
   - an `llms.txt` file (most docs platforms publish one at `/llms.txt`), or a sitemap
   - a list of help-centre URLs
   - pasted page text
3. **Optional: other education content.** Course outlines, video titles and transcripts, onboarding emails, in-product tooltips. Treat them like doc pages.

If you can fetch pages, read them yourself. If you can't, ask the user to paste the pages the index suggests are most relevant.

## Steps

### 1. Break the change into facts
List every concrete claim in the launch: new features, renamed items, changed steps, new plan limits, removed options, new UI labels. Each one is a fact the docs should now reflect. Mark any fact the launch states vaguely as `[confirm]`.

### 2. Find the pages each fact touches
Scan the docs index for page titles and descriptions related to each fact. Then read the candidates. A page is in scope if it:
- **lists** things the new item belongs to (a catalogue page, a feature table, a plan comparison)
- **describes a workflow** the change alters (setup steps, onboarding guides, "getting started")
- **covers the related feature** but doesn't mention the new connection to it
- **should now link** to the new thing and doesn't

### 3. Classify each finding
| Type | Meaning | Example |
|---|---|---|
| **Wrong** | Says something no longer true | Old button label, old limit |
| **Missing** | A list or table the new item belongs in leaves it out | Feature catalogue without the new feature |
| **Silent** | Covers the related feature but not the new link to it | Feature page that doesn't mention the new way to use it |
| **Orphaned** | New content exists but nothing points to it | No link from onboarding or related pages |

Give each a priority:
- **P1:** a customer following the page would fail or miss the feature entirely (wrong steps, missing from the main catalogue)
- **P2:** the page is incomplete but not misleading
- **P3:** nice-to-have cross-links

### 4. Draft the edits
For every P1 and P2 finding, write the replacement text, matching the page's existing format (table row, numbered step, short paragraph). Match the docs' tone, and keep product terms exactly as the product writes them. Mark anything you inferred rather than read as `[confirm]`.

### 5. Write the "what's new" lesson
A 150 to 250 word micro-lesson a customer could read in two minutes, built with this structure:
- **Scene:** the real moment a customer needs this ("You're kicking off a role and your team knows people...")
- **Struggle:** what was hard before
- **Shift:** what the new feature does, in 3 to 5 steps
- **So what:** the outcome, and the one thing to try today

End with a one-line checkpoint the customer can do to prove they've used it.

### 6. Report
Use the template below. Lead with the count of findings by priority, so a reviewer knows in five seconds how bad it is.

## Report template

```markdown
# Docs drift report: <change name>
Checked <date> against <docs source>. <N> pages read.

**Summary:** <P1 count> must-fix, <P2 count> should-fix, <P3 count> nice-to-have.

## Facts from the launch
1. ...

## Findings
| # | Page | Type | Priority | What's wrong |
|---|---|---|---|---|

## Drafted edits
### Finding 1: <page>
**Current:** <quote or describe>
**Proposed:** <replacement text>

## What's new lesson
...

## Open questions
- Facts marked [confirm] and who could answer them
```

## Rules
- Quote the current docs accurately. Never invent what a page says. If you couldn't read a page, say so.
- Separate what you read from what you inferred. Inferred details get `[confirm]`.
- Don't rewrite pages that aren't affected. This is a precise edit list, not a docs overhaul.
- Date every report. Docs change, and a report is only true for the day it was run.
