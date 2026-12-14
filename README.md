# taskmaster

Home management software that tracks projects, repairs, and general tasks.

The first tool here is **Home Checks**: a simple app for tracking home appliances and utilities (vents, toilets, sinks, water heaters, smoke detectors…), how often each one should be inspected, and what needs checking now.

**Use it:** https://sangluke.github.io/taskmaster/

## What it does

- Add as many **properties** as you like, then **rooms**, then the **appliances and utilities** (items) in each room.
- **Standard house template:** when adding a property, choose "Standard house", set how many bedrooms and bathrooms you have, and every room comes filled with its usual items and tasks (kitchen appliances, bathroom fixtures, a thermostat and smoke detector in each bedroom, water heater and furnace in the garage, gutters and outdoor faucets outside). Adding a single room works the same way: pick a room type and untick what you don't have. "Start the clock today" counts the new tasks as done today so they come due on schedule instead of all showing red.
- Each item holds **tasks**: a thermostat might have "Check batteries" every 6 months and "Change run times for the season" in March, June, September and December.
  - Repeat a task **every N days, weeks, months or years**, or **in certain months** (due on the 1st of each chosen month).
  - When you add an item, you can **copy the tasks from an item you already set up** elsewhere (for example, every thermostat gets the same two tasks).
- **Assign tasks** to family members or companies (a plumber, an HVAC service). Names you've used before are offered as you type, and **More → People & companies** holds everyone's contact details. Filter the "Needs attention" list by person.
- **Duplicate** a property or a room, with all its items and tasks, to use as a template, then delete what the new place doesn't have.
- Every task gets a colour:
  - 🔴 **Check now**: overdue, due today, or never done
  - 🟠 **Soon**: in the last 15% of its interval (at most 30 days before it's due), or within 14 days for month-based tasks
  - 🟢 **Good**
- Counts roll up, so a property shows how many tasks need attention, and each room shows its share. Whatever needs attention sorts to the top.
- Tap **Done** on any task to mark it done today.

## Sharing with your family through iCloud

All the data lives in one CSV file, so everyone can use the same list.

1. Put `home-checks.csv` in a shared iCloud Drive folder. Start from [`template-home-checks.csv`](template-home-checks.csv), or create one from inside the app.
2. Open the app:
   - **Chrome or Edge on a computer:** click **Open CSV** and pick the shared file. The app links to it: every change saves straight to the file, and changes other people make show up within a few seconds. After a restart, the browser may ask you to reconnect (More → Reconnect).
   - **Safari, iPhone and iPad:** click **Open CSV** to load the file from iCloud Drive. After making changes, click **Save CSV** and save it back to the same folder, replacing the old copy. On iPhone this opens the share sheet: choose **Save to Files**.
3. Optional: add the app to your home screen. On iPhone, use Share → Add to Home Screen; in Chrome, use the install icon in the address bar. It also works offline.

> Only one person should edit from Safari or iPhone at a time, because saving there replaces the whole file. A linked file in Chrome or Edge merges changes made by other people.

## CSV format

You can also open and edit the file in Numbers or Excel. There is one row per property, room, item, task or contact:

| Column | Meaning |
|---|---|
| ID | Unique id. Leave blank on rows you add by hand; the app fills it in. |
| Type | `Property`, `Room`, `Item`, `Task` or `Contact` |
| Property | Property name (blank on contact rows) |
| Room | Room name |
| Item | Appliance or utility name |
| Task | Task name (task rows only) |
| Category | e.g. Plumbing, HVAC (item rows) |
| Check every (days) | Days between repeats (tasks on an interval) |
| Months | Months a task is due, e.g. `Mar Jun Sep Dec` (tasks on a month schedule; leave the days column blank) |
| Last checked | When the task was last done, `YYYY-MM-DD` (blank means never) |
| Next due | Written by the app for reference; ignored when reading |
| Status | Written by the app for reference (Check now / Soon / Good); ignored when reading |
| Assigned to | Person or company (task rows), or the contact's name (contact rows) |
| Notes | Free text; on contact rows, phone or email |
| Updated | When the row last changed, used when merging edits |

Files from the earlier version, where the schedule sat on the item, are upgraded automatically: each scheduled item gets an "Inspect" task carrying its schedule.

## Run it yourself

It is a single static page with no build step. Download the repo (**Code → Download ZIP**) and open `index.html` in a browser, or host the folder anywhere that serves static files. Linking a file and offline mode need the page to be served over `https://` (or `localhost`).

## License

[MIT](LICENSE): free to use, copy, change and share, as long as the copyright notice stays with it.
