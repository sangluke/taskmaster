# taskmaster

Home management software that tracks projects, repairs, and general tasks.

The first tool here is **Home Checks**: a simple app for tracking home appliances and utilities (vents, toilets, sinks, water heaters, smoke detectors…), how often each one should be inspected, and what needs checking now.

**Use it:** https://sangluke.github.io/taskmaster/

## What it does

- Add as many **properties** as you like, then **rooms**, then the **appliances and utilities** in each room.
- Give each item a check interval (weekly, monthly, every 3 months, yearly, or any number of days), the date it was last checked, and notes.
- Every item gets a colour:
  - 🔴 **Check now**: overdue, due today, or never checked
  - 🟠 **Soon**: in the last 15% of its interval (at most 30 days before it's due)
  - 🟢 **Good**
- Counts roll up, so a property shows how many items need attention, and each room shows its share. Whatever needs attention sorts to the top.
- Tap **Checked today** on any item to reset its clock.

## Sharing with your family through iCloud

All the data lives in one CSV file, so everyone can use the same list.

1. Put `home-checks.csv` in a shared iCloud Drive folder. Start from [`template-home-checks.csv`](template-home-checks.csv), or create one from inside the app.
2. Open the app:
   - **Chrome or Edge on a computer:** click **Open CSV** and pick the shared file. The app links to it: every change saves straight to the file, and changes other people make show up within a few seconds. After a restart, the browser may ask you to reconnect (More → Reconnect).
   - **Safari, iPhone and iPad:** click **Open CSV** to load the file from iCloud Drive. After making changes, click **Save CSV** and save it back to the same folder, replacing the old copy. On iPhone this opens the share sheet: choose **Save to Files**.
3. Optional: add the app to your home screen. On iPhone, use Share → Add to Home Screen; in Chrome, use the install icon in the address bar. It also works offline.

> Only one person should edit from Safari or iPhone at a time, because saving there replaces the whole file. A linked file in Chrome or Edge merges changes made by other people.

## CSV format

You can also open and edit the file in Numbers or Excel. There is one row per property, room or item:

| Column | Meaning |
|---|---|
| ID | Unique id. Leave blank on rows you add by hand; the app fills it in. |
| Type | `Property`, `Room` or `Item` |
| Property | Property name |
| Room | Room name (blank on property rows) |
| Item | Appliance or utility name (items only) |
| Category | e.g. Plumbing, Ventilation, Appliance |
| Check every (days) | Days between checks |
| Last checked | `YYYY-MM-DD` (blank means never checked) |
| Next due | Written by the app for reference; ignored when reading |
| Status | Written by the app for reference (Check now / Soon / Good); ignored when reading |
| Notes | Free text |
| Updated | When the row last changed, used when merging edits |

## Run it yourself

It is a single static page with no build step. Download the repo (**Code → Download ZIP**) and open `index.html` in a browser, or host the folder anywhere that serves static files. Linking a file and offline mode need the page to be served over `https://` (or `localhost`).

## License

[MIT](LICENSE): free to use, copy, change and share, as long as the copyright notice stays with it.
