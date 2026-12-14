# Schedule Builder

A web app for building course schedules for an academy. You set the academic year calendar once, then create a schedule for each course and group: content blocks, assessment notices, fun lessons, exams and flexible lessons are filled in automatically, and the result is clean and printable.

There is nothing to install or build. The app is one file, `index.html`, plus one small data file, `calendar.json`. It sends no data anywhere.

## How it works

1. **Step 1 · Calendar.** The app opens on the academic year calendar: course types with their start and end dates, holiday periods, bank holidays and bridge days. A year view highlights holidays, and course start dates (blue, ▶) and end dates (green, ■). Teachers review it and continue. The administrator edits it once a year. There is a button to print the calendar.
2. **Step 2 · Courses and groups.** One tab per group. Pick the course type (it fills the dates) and the group type (it fills the blocks and rules), then adjust anything you need.

## Group and course types

- **Course types:** In-house 9 months, In-house 8.5 months and Extraescolar 8 months. The dates and the final exam windows come from the calendar.
- **9 and 8 months:** Infants, CH1–CH4, CH5, CH6 and Y, with Christmas and Easter Fun lessons, a Term 1 exam in January and a final exam at the end. The 8-month course has one lesson fewer per block and its final exam in the third week of May.
- **8.5 months:** T6, T7, B1.1, B2.2, C1.2, A2, B1.2, B2.1 and C1.1, with pop-up quizzes, no fun lessons, and "Teacher's discretion" lessons after the final exam.
- **Lesson length:** 1 hour or 2 hours for the 9 and 8 month courses, 1.5 hours or 3 hours for 8.5 months.

## Export and saving

- **Export CSV:** tick the groups you want and download a single file with the block finish dates. One row per block, with the columns `group;course_type;group_type;block;finish_date` (dates as `YYYY-MM-DD`). You can choose a semicolon or comma separator and add a BOM so Excel reads accents correctly.
- **Save / open work:** groups are saved automatically in the browser, and the app warns before you leave with unsaved changes. To keep a backup, move work to another computer or hand it to a colleague, use **Save to file** and **Open saved file**. The file records which calendar it was made with and warns you if the calendar has changed.
- **Print / save as PDF** for a schedule, and **Copy for Excel** to paste a schedule into a spreadsheet.

## Publish it with GitHub Pages

1. Create a new repository on GitHub (it must be public unless you have a paid plan) and upload `index.html`, `calendar.json` and `README.md` to the main branch.
2. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then click **Save**.
3. After a minute or two the app is live at `https://<your-username>.github.io/<repository-name>/`.

## Updating the calendar every year

`calendar.json` is the shared calendar that everyone sees. The file included here is a **sample with placeholder dates** (the app shows an orange warning while it is in use). To replace it:

1. Open the app, and in Step 1 click **Edit calendar**.
2. Enter the academic year, the dates of each course type, holiday periods (set their types to Christmas, Fallas or Easter), bank holidays and bridge days. **Suggest Easter break** can calculate the Easter dates, and **Load file** lets you start from last year's calendar.
3. Click **Download calendar.json**.
4. In your repository, upload the new file over the old `calendar.json` (**Add file → Upload files**) and commit. After a minute everyone sees the new calendar.

While you edit, the calendar is kept only in your own browser until you upload it. The banner at the top says so, and **Use shared calendar** takes you back to the uploaded one. A browser can also open the app straight from your computer (double-clicking `index.html`), but then it cannot read `calendar.json` automatically. Use **Load file** in the calendar editor instead.

## Where the data is stored

Groups and an edited calendar are stored in the browser's local storage, on that device only. Clearing the browser data removes them, so save to a file for anything important.

## Changing the rules

All of the logic lives in the `<script>` section of `index.html`:

- `TPL` holds the settings for each group type.
- `sampleCal()` is the built-in sample calendar.
- `build()` generates a schedule and `render()` draws it.

## Licence

Add a licence file if you want others to reuse the code. If the repository is only for internal use, you can leave it out.
