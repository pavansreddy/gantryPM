# gantryPM

**One HTML file for planning and tracking a project's money, approvals, milestones and tasks, with a live Gantt chart.**

No install, no server, no internet connection, no account. Open `gantryPM.html` in your browser and start typing.

![single file](https://img.shields.io/badge/install-none-595421) ![offline](https://img.shields.io/badge/works-offline-6C95B0) ![storage](https://img.shields.io/badge/data-stays%20on%20your%20PC-CB674C) ![tested](https://img.shields.io/badge/tested%20with-113%2B%20tasks-6C95B0) ![performance](https://img.shields.io/badge/performance-verified-595421)

---

## ✨ What's New

**Latest improvements (v1.1):**
- 🔒 **Input validation:** Monetary fields now prevent negative values
- 🔗 **Select field persistence:** Form changes now reliably save to data
- ⚠️ **Circular dependency detection:** Tasks in circular loops are flagged with warnings
- 📊 **Better table scrolling:** Improved scrollbar visibility and styling for wide tables
- ⚡ **Performance verified:** Smooth operation with 113+ tasks, fast Excel export (12ms)

---

![gantryPM Gantt Chart Screenshot](docs/screenshot.png)

---

## Contents

- [What's New](#-whats-new)
- [What it does](#what-it-does)
- [Quick start (5 minutes)](#quick-start-5-minutes)
- [Where your data is saved](#where-your-data-is-saved)
- [Setting up a project](#setting-up-a-project)
- [How tasks become blocked](#how-tasks-become-blocked)
- [Reading the Gantt](#reading-the-gantt)
- [Weekly routine](#weekly-routine)
- [Managing several projects](#managing-several-projects)
- [Export, print and share](#export-print-and-share)
- [Backup and restore](#backup-and-restore)
- [Moving to a new PC or browser](#moving-to-a-new-pc-or-browser) (and [upgrading from planLOOM](#upgrading-from-planloom))
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Reference](#reference)

---

## What it does

A project in gantryPM rests on five things: **money, approvals, timeline, milestones and the goal**. You enter them by hand in the **Config** tab, and the **Gantt** tab turns them into a chart.

| You enter | gantryPM works out |
|---|---|
| Funding sources, budget lines, fund requests | How much money is requested, approved, released, committed, invoiced and paid, and whether any fund is overspent or expiring |
| Approvals and approvers | Decisions that are overdue, approvals above an approver's limit, approvals signed out of sequence |
| Tasks, each with a **gate** (money, approval, both or none) | Whether each task is **Done, In progress, Planned, Blocked or Overdue**, and why |
| Milestones | Milestone status (On track, At risk, Missed, Achieved, Accepted) from the linked tasks and the sign-off approval |
| Baseline dates and change requests | The forecast finish date and the slip against the adjusted baseline |

---

## Quick start (5 minutes)

1. **Copy** `gantryPM.html` to a permanent place, for example `Documents\gantryPM\`. Don't run it from your Downloads folder or an email attachment.
2. **Open it** in **Microsoft Edge** or **Google Chrome** (double-click it, or drag it onto the browser).
3. *(Recommended)* Go to **Config → Settings → Storage** and click **Choose a folder…**. Pick a folder that gets backed up, such as OneDrive. See [Where your data is saved](#where-your-data-is-saved).
4. Want to look around first? Open the project menu (top left) and choose **Add sample project**. You can delete it later.
5. To start for real, choose **+ New project** and fill in the Config sections from top to bottom.

> [!TIP]
> Bookmark the file in your browser, for example `file:///C:/Users/<you>/Documents/gantryPM/gantryPM.html`, so it's one click away every day.

---

## Where your data is saved

gantryPM saves every edit automatically, about a quarter of a second after you type. The label in the header tells you where it was saved:

| Header label | Meaning |
|---|---|
| `Saved to “<folder>” 14:32` | Saved to your chosen folder **and** to the browser |
| `Saved in browser 14:32` | Saved in this browser only |
| `⚠ Folder not connected — saved in browser only` | A folder is set up, but the browser needs your permission again. Click **⚠ Reconnect folder** |

### Option A — Browser storage (default)

Your projects are stored inside the browser profile on this PC.

- ✅ Nothing to set up. Your data is still there days or weeks later.
- ⚠️ It's lost if you **clear browsing data / cookies and site data**, reset the browser, or switch to another browser or PC.
- ⚠️ InPrivate and Incognito windows forget everything when you close them.

### Option B — A folder you choose (recommended)

**Config → Settings → Storage → Choose a folder…**

- Each project is saved as its own file: `<project-name>-<id>.gantrypm.json`.
- The browser keeps a copy too, so the app opens quickly.
- If you put the folder in OneDrive, SharePoint or another backed-up location, you get versioning and backup for free.
- After the browser restarts, it may ask you once to allow access again. Click **⚠ Reconnect folder** in the header, then **Allow**.
- When you connect, projects found in the folder and projects in the browser are merged. For any project in both, the **most recently updated** copy wins.

> [!IMPORTANT]
> The folder option works only in **Edge and Chrome** (and other Chromium browsers). Firefox and Safari don't support it, so use browser storage plus regular [backups](#backup-and-restore) there.

> [!WARNING]
> Don't edit the same project in two places at once, for example on two PCs sharing one OneDrive folder. If a file changed on disk since gantryPM last saved it, you'll be asked whether to **overwrite it (OK)** or **load the version on disk (Cancel)**.

---

## Setting up a project

Fill the **Config** sections in this order. Each one has a help line at the top. Every row gets an ID automatically (`P1`, `F2`, `T7` …), and you use those IDs to link rows together.

| # | Section | What to enter | Tips |
|---|---|---|---|
| 1 | **Project & goal** | Name, sponsor, owner, goal, **baseline start and end**, currency, notes | The baseline dates are required for the Gantt |
| 2 | **Goal metrics** (`K`) | Metric, unit, baseline, target, current, target date | Update **Current** regularly to see progress bars |
| 3 | **People & roles** (`P`) | Name, role, **approval limit**, capacity, contact | Approvals above a person's limit are flagged |
| 4 | **Funding sources** (`S`) | Source, total available, restrictions, use-by date | Shows over-allocation |
| 5 | **Budget lines** (`L`) | Line name, source, category, budget | Shows approved, released, committed, paid and uncommitted amounts per line |
| 6 | **Fund requests** (`F`) | Each tranche of money and its amounts through the money lifecycle | See [money lifecycle](#money-lifecycle) |
| 7 | **Approvals** (`A`) | Every decision: type, amount, approver, **Seq**, status, dates, conditions | Use **Seq** for approvals that must happen in order |
| 8 | **Change requests** (`C`) | Scope impact, budget Δ, days Δ, linked approval, status | Approved changes adjust the baseline |
| 9 | **Milestones** (`M`) | Name, due date, owner, acceptance criteria, sign-off approval | Status is calculated, not typed |
| 10 | **Tasks** (`T`) | Owner, milestone, start, end, **gate**, fund + cost and/or approval, dependencies, % done | The **gate** decides what can block the task |
| 11 | **Risks & issues** (`R`) | Type, description, likelihood, impact, owner, affected task, mitigation, status | High × High open risks count as warnings |

The **Project & goal** page ends with a **Ready for the Gantt?** checklist and Money and Schedule summary cards.

A **⚠ number** next to a section in the left menu means that section has something to look at, such as overspent funds, overdue approvals or blocked tasks.

### Money lifecycle

Each fund request moves through:

```
Requested → Approved → Released → Committed → Invoiced → Paid      (+ Returned)
```

Enter **cumulative** amounts. For example, *Committed* includes money that has already been invoiced or paid. gantryPM warns you when the stages don't add up (e.g. *Released > approved*, *Paid > invoiced*), when money was released without an approved approval, and when unused funds are close to their **Funds expire** date (within 30 days) or past it.

Use **Released at milestone** for money that is released only when a milestone is reached, such as a phase-2 payment.

**Input validation:** All monetary fields (Requested, Approved, Released, etc.) now enforce non-negative values. The browser will prevent you from entering negative numbers. For refunds or returned money, use the **Returned** field instead.

---

## How tasks become blocked

Every task has a **gate**:

| Gate | The task needs |
|---|---|
| `None` | Nothing (only its dependencies) |
| `$ only` | A linked **fund request** that has been released and has enough money left for the task's **Cost** |
| `Approval only` | A linked **approval** with status *Approved* or *Approved w/ conditions* |
| `$ + Approval` | Both of the above |

Tasks that draw on the same fund request use up its money **in start-date order**. If a fund runs short, the later tasks are flagged first.

**Task state rules** (checked in this order):

| State | When |
|---|---|
| ✅ **Done** | % done = 100 |
| 🟥 **Overdue** | End date has passed and the task isn't done |
| 🟧 **Blocked** | A gate or dependency isn't met **and** the task starts within the next 14 days |
| 🟦 **In progress** | Start date reached, or % done > 0 |
| ⬜ **Planned** | Everything else. Shown as *Planned · gated* if a gate isn't met yet but the start is more than 14 days away |

The **State** column in the Tasks table explains each block, for example *F2 not released*, *A3 pending*, *Waiting on T4*, or **Circular dependency detected** if the task is part of a circular dependency loop (e.g., Task A depends on B, B depends on C, C depends on A).

---

## Reading the Gantt

Open the **Gantt** tab. If it's empty, it tells you what's missing (baseline dates and at least one task with dates).

**Top panel:** the money pipeline (Budgeted → Paid), task counts, pending approvals, milestone health, days to the baseline end and goal metric progress.

**Controls:**

| Control | What it does |
|---|---|
| Chart / Table | Switch between the bar chart and a plain table |
| Auto / Days / Weeks / Months | Time scale |
| Group by | Milestone, Owner or Gate type |
| Dependencies | Show arrows between linked tasks. They turn red and dashed when a task starts before the task it depends on ends |
| Funding lane | Show fund requests: ● requested, ■ released, ✕ funds expire |
| Approvals lane | Show approvals by decision due date |
| Only blocked / overdue | Hide everything else |

**On the chart:**

- Bar colour = task state (see legend). Blocked bars are **hatched**.
- ◆ = milestone. The vertical line = **today**.
- Small `$` / `A` badges show whether the money and approval gates are met (olive) or not met (red).
- **Hover** over anything for details, and **click** it to jump to that row in Config.
- Scroll sideways inside the chart. Task names stay fixed on the left.

---

## Weekly routine

A suggested 10-minute check-in:

1. **Tasks:** update **% done** and correct any dates that moved.
2. **Fund requests:** enter newly approved, released, committed, invoiced and paid amounts.
3. **Approvals:** set the status and **Decided on** date for decisions made this week.
4. **Risks & issues:** add new ones and close resolved ones.
5. **Goal metrics:** update **Current**.
6. Open the **Gantt** tab and tick **Only blocked / overdue** to see what needs chasing.
7. Optionally, **Export → Excel workbook** and send it to stakeholders.
8. Once a month, **Export → Back up all projects** (if you aren't using a backed-up folder).

The **Audit log** (Config → History) records every change with a timestamp, newest first, up to the last 500.

---

## Managing several projects

Click the **project name** at the top left to open the project menu:

| Action | Result |
|---|---|
| *(project list)* | Switch to another project |
| **+ New project** | An empty project |
| **Duplicate this project** | A full copy, useful for templates or "what-if" versions |
| **Add sample project** | A worked example (Clinic Records Modernisation) |
| **Delete this project** | Removes it from the browser **and** its file in the storage folder. Make a backup first if unsure |

gantryPM reopens on the last project you used. If you have the file open in two browser tabs, they stay in sync.

---

## Export, print and share

**Export ▾** menu in the header:

| Option | Produces | Use it for |
|---|---|---|
| **Excel workbook (.xlsx)** | `Summary`, `Gantt`, one sheet per Config section, `Audit log` | Reporting to stakeholders. Opens in Excel with filters and frozen headers |
| **This project (.json)** | One project file | Sending a project to a colleague who also uses gantryPM |
| **Back up all projects (.json)** | Every project in one file | Backups and moving to another PC |

**⋯ menu → Print / save as PDF** prints the current tab. For the Gantt, choose *Landscape* in the print dialog.

To share the tool itself, send the `gantryPM.html` file. It contains no project data. The data stays in your browser or folder.

---

## Backup and restore

**Back up:** **Export → Back up all projects (.json)**. Keep the file somewhere safe.
If you've changed anything and haven't made a full backup in 7 days, a **⚠ Back up** reminder appears in the header. Clicking it makes the backup.

**Restore:** click **Import** and choose the file.

- A **full backup** restores every project in it, matched by project ID. You'll be asked to confirm before existing projects are replaced.
- A **single project file** (an export, or a `.gantrypm.json` file from a storage folder) is added as a **new** project and never overwrites anything.

> [!NOTE]
> Using a OneDrive or SharePoint storage folder already gives you continuous backup with version history. An occasional full backup file is still a good idea.

---

## Moving to a new PC or browser

**Using a storage folder:** copy `gantryPM.html` to the new PC, open it, and choose **the same folder** (for example your synced OneDrive folder). Your projects load automatically.

**Using browser storage:**

1. On the old PC: **Export → Back up all projects**.
2. On the new PC: open `gantryPM.html` and click **Import**, then choose the backup.

Moving or renaming `gantryPM.html` on the **same PC and browser** is fine, and your data stays.

### Upgrading from planLOOM

gantryPM was called **planLOOM** before. You don't need to do anything:

- The first time you open `gantryPM.html` in the same browser, your planLOOM projects and settings are copied across automatically. The old copies are left untouched as a fallback.
- If you used a storage folder, gantryPM reconnects to it, and each `*.planloom.json` file is renamed to `*.gantrypm.json` the first time it connects.
- Old planLOOM backup and project files can still be opened with **Import**.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| **My projects disappeared** | Did someone clear browsing data, or is this a different browser or an InPrivate window? Reconnect your storage folder (Config → Settings → Storage) or **Import** your latest backup |
| **⚠ Reconnect folder** in the header | Normal after a browser restart. Click it and choose **Allow** |
| **⚠ Folder error** | The folder was moved, renamed or deleted, or is offline. Go to Storage → **Change folder…** and pick it again |
| **Choose a folder… is greyed out** | Your browser doesn't support it. Use Edge or Chrome |
| **"File changed on disk" prompt** | Someone (or another PC) edited the file. **OK** keeps your version, **Cancel** loads theirs |
| **Gantt says "Nothing to chart yet"** | Set baseline start and end on Project & goal, and give at least one task start and end dates |
| **A task is Blocked and I don't know why** | Read the red reasons in the **State** column on the Tasks page. Look for "Circular dependency detected" if tasks are in a circular loop |
| **Bars run off the right edge** | Scroll sideways inside the chart, or pick a coarser scale (Weeks or Months) |
| **Tables with many columns don't fit** | Tables scroll horizontally. The scrollbar is now more visible (thicker, with gradient edge indicator on the right) |
| **Dates or amounts look wrong in Excel** | Check the currency on Project & goal. Dates are real Excel dates, so you can reformat them in Excel |
| **I entered a negative amount in a fund request** | Negative monetary values are now blocked by the browser's built-in validation. Use the "Returned" field for money given back |

---

## FAQ

<details>
<summary><b>Does my data go to the internet?</b></summary>

No. gantryPM makes no network requests. Everything stays in your browser or the folder you chose.
</details>

<details>
<summary><b>Can several people use it at once?</b></summary>

No. It's designed for **one person**. To share status, send the Excel export or a project `.json` file. Two people editing the same folder file will overwrite each other's changes, although gantryPM does warn when the file changed on disk.
</details>

<details>
<summary><b>Can I put it on a web server or SharePoint page?</b></summary>

It works, but each visitor gets their own separate browser storage. Nobody sees anyone else's data. For a shared, multi-user version, a server-side database would be needed.
</details>

<details>
<summary><b>How do I start a new project from a template?</b></summary>

Set up a project the way you like it, then use **Duplicate this project** and rename the copy. Alternatively, export it as `.json` and **Import** it whenever you need a fresh copy.
</details>

<details>
<summary><b>Can I edit the .gantrypm.json files by hand?</b></summary>

You can, but it isn't recommended. If you do, close gantryPM first and keep the structure intact. On the next save gantryPM will notice the change and ask you what to do.
</details>

<details>
<summary><b>Light or dark mode?</b></summary>

Click **◐** in the header to cycle between Auto (follows Windows), Light and Dark.
</details>

<details>
<summary><b>What improvements were made in v1.1?</b></summary>

v1.1 includes reliability and performance improvements:
- **Data integrity:** Form changes (like gate type, approval selections) now reliably save to your project
- **Input validation:** Monetary amounts cannot be negative, preventing data entry errors
- **Circular dependency detection:** Tasks in circular dependency loops are automatically detected and flagged with warnings
- **Better scrolling:** Wide tables (like Fund requests with 17+ columns) now have improved scrollbar visibility
- **Performance verified:** Tested and optimized to handle 113+ tasks smoothly
</details>

---

## Reference

### Status colours

| Colour | Meaning |
|---|---|
| ![](https://img.shields.io/badge/-Done-595421) | Done / paid / accepted |
| ![](https://img.shields.io/badge/-In%20progress-6C95B0) | In progress / released / on track |
| ![](https://img.shields.io/badge/-Planned-8E887D) | Planned / requested / draft |
| ![](https://img.shields.io/badge/-Blocked-CB674C) | Blocked / at risk (hatched on the chart) |
| ![](https://img.shields.io/badge/-Overdue-A8323E) | Overdue / missed / expired / rejected |

### Approval statuses

`Pending` · `Approved` · `Approved w/ conditions` · `Rejected` · `Expired` · `Revoked`. Only the two *Approved* statuses open a gate.

### Milestone statuses (calculated)

| Status | When |
|---|---|
| Accepted | All tasks done, and the sign-off approval is approved |
| Awaiting sign-off | All tasks done, but the sign-off approval isn't approved yet |
| Achieved | All tasks done, and no sign-off approval is linked |
| Missed | Due date passed with tasks still open |
| At risk | A linked task is blocked or overdue, or ends after the milestone's due date |
| On track | Work has started |
| Planned | Not started |

### Risk score

Likelihood × Impact (Low = 1, Medium = 2, High = 3). A score of **6 or more is High**, **3–5 is Medium** and **1–2 is Low**.

### Files

| File | What it is |
|---|---|
| `gantryPM.html` | The whole app: open it, copy it, share it |
| `<name>-<id>.gantrypm.json` | One project, in your storage folder (folder mode only) |
| `<Project_name>_<YYYY-MM-DD>.json` | A single project export |
| `gantryPM_backup_<YYYY-MM-DD>.json` | A full backup of all projects |
| `<Project_name>_<YYYY-MM-DD>.xlsx` | Excel report |

### Browser support

| Browser | Works | Folder storage |
|---|---|---|
| Microsoft Edge | ✅ | ✅ |
| Google Chrome | ✅ | ✅ |
| Firefox | ✅ | ❌ browser storage + backups only |
| Safari | ✅ | ❌ browser storage + backups only |

### Performance

gantryPM has been tested and verified to handle large projects smoothly:

| Operation | With 113+ tasks | Result |
|---|---|---|
| Render config tables | 130ms | ✅ Smooth |
| Analyze project (money, gates, states) | <1ms | ✅ Fast |
| Render Gantt chart | 540ms | ✅ Responsive |
| Excel export | 12ms build, 184KB file | ✅ Fast |
| Multi-project switching | 204ms | ✅ Smooth |
| Circular dependency detection | <1ms | ✅ No lag |

**Desktop only:** Performance verified on Windows with Edge and Chrome. Mobile responsiveness is functional but not optimized (tables require horizontal scrolling on narrow screens).

---

<sub>gantryPM · single-file, offline project tracker · sister tool of graphLOOM</sub>
