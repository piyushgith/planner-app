# Planner 2027–2030

A personal planner for tracking daily habits and goals from 2027 to 2030, with day, week and month views. The whole application is one file, `index.html`: no build step, no server, no dependencies.

## Run locally

Double-click `index.html`, or open it from any modern browser (Chrome, Edge, Firefox or Safari).

## Deploy to GitHub Pages

1. **Create a repository.** On GitHub, choose **New repository**, name it (for example `planner`), set it to **Public**, and create it. Private repositories need a paid GitHub plan to use Pages.
2. **Upload the files.** On the repository page, choose **Add file > Upload files**, drop in `index.html` and `README.md`, and commit to the `main` branch.
   Or from a terminal, in the folder that holds both files:
   ```bash
   git init -b main
   git add index.html README.md
   git commit -m "Add planner"
   git remote add origin https://github.com/<username>/planner.git
   git push -u origin main
   ```
3. **Enable Pages.** Go to **Settings > Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. **Open the planner.** After a minute or two it is live at `https://<username>.github.io/planner/`. The Pages settings screen shows the exact address.

## Your data

- Data is saved in the browser's LocalStorage. It is never uploaded, so everyone who opens the published page gets their own empty planner.
- Data does not sync between browsers or devices, or between the local file and the published page. Use **Backup & Data > Export Data** and **Import Data** to move it.
- Clearing browser data erases the planner. Export a backup regularly; the planner reminds you when one is due.

- Backups from the earlier 2027-only version import without changes.

## How counting works

Completion percentage = completed checkboxes / applicable checkboxes x 100.

| Case | Behaviour |
| --- | --- |
| Which items count on a day | Those within their start and end (or target) dates that are not disabled or deleted on that day |
| Day with no items | Shows zero counts and "Nothing scheduled" rather than an error |
| Week, month and year totals | Sum of every day in the period, including days still to come. "Up to today" shows progress so far |
| Changing year | The four years are one continuous planner. The year selector jumps to the same day in that year, and items without an end date carry on |
| First and last weeks | Days before 1 January 2027 or after 31 December 2030 are shown but cannot be checked or counted |
| Renaming or editing an item | Keeps its history, because records use a permanent ID |
| Disabling or deleting an item | Takes effect from today. Earlier days keep the item and their percentages. Before 2027 begins, it applies to the whole planner |
| Restoring a deleted item | Brings back the item and its history. Days while it was deleted are not counted |

## Code structure

The script in `index.html` is split into numbered sections: constants, dates, state and persistence, business rules, views, rendering, dialogs, actions, events. Only source records are stored, and one function, `getStats`, calculates every count, so the views cannot disagree.
