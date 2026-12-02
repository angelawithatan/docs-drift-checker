# Docs drift report: Recurring Templates (Taskloop v4.2)

> *Taskloop is a made-up product. This report shows what the skill produces.*

Checked against `help.taskloop.example/llms.txt`. 6 pages read: Templates, Create a project, Plans and pricing, Getting started, Settings overview, Automations.

**Summary:** 2 must-fix, 2 should-fix, 1 nice-to-have.

## Facts from the launch
1. New feature: Recurring Templates, which recreate a project weekly, monthly or quarterly.
2. Templates moved from Settings → Projects to a new **Templates** tab in the sidebar.
3. Recurring Templates need the Team plan or above.
4. The "Duplicate project" button is renamed **"Save as template"**.

## Findings
| # | Page | Type | Priority | What's wrong |
|---|---|---|---|---|
| 1 | Templates | Wrong | P1 | Step 1 says "Go to Settings → Projects → Templates." That path no longer exists. |
| 2 | Create a project | Wrong | P1 | Tells users to click "Duplicate project", a button that is now called "Save as template". |
| 3 | Plans and pricing | Missing | P2 | The feature comparison table has no row for Recurring Templates, so Starter users can't tell why they don't have it. |
| 4 | Automations | Silent | P2 | Explains scheduled tasks but doesn't mention that whole projects can now repeat. Customers looking for this will land here first. |
| 5 | Getting started | Orphaned | P3 | No link to Templates. New users won't discover the feature during onboarding. |

## Drafted edits

### Finding 1: Templates, step 1
**Current:** "Go to **Settings → Projects → Templates**."
**Proposed:** "Click **Templates** in the left sidebar."

### Finding 2: Create a project, "Copy an existing project"
**Current:** "Open the project and click **Duplicate project**."
**Proposed:** "Open the project and click **Save as template**. To make it repeat on a schedule, turn on **Recurring** and pick weekly, monthly or quarterly (Team plan and above)."

### Finding 3: Plans and pricing table
**Proposed:** add a row.

| Feature | Starter | Team | Business |
|---|---|---|---|
| Recurring Templates | – | ✓ | ✓ |

### Finding 4: Automations
**Proposed:** add a tip box at the top.
> **Need a whole project to repeat?** Use [Recurring Templates](#) instead of individual scheduled tasks. They recreate every task, assignee and due date on a schedule.

## What's new lesson

**Stop rebuilding the same project every month**

*Scene.* It's the first Monday of the month and you're building your month-end close checklist. Again.

*Struggle.* Until now you duplicated last month's project, then fixed every due date by hand.

*Shift.* Recurring Templates do it for you:
1. Open a project you run on repeat.
2. Click **Save as template**.
3. Turn on **Recurring** and choose monthly.
4. Pick the day it should appear.
5. Find it any time in the new **Templates** tab.

*So what.* The project shows up on time with fresh dates, and you get that hour back every month.

**Checkpoint:** turn one repeating project into a Recurring Template today.

## Open questions
- Do existing duplicated projects convert automatically? Ask Product.
- Does the Templates tab show for Starter users (locked) or stay hidden? It changes the wording of Finding 3.
