# Schedule Builder

A single-page web app for building course schedules for an academy. Enter the course dates, class days, holidays and bank holidays, and it produces a clean, printable schedule divided into content blocks, with assessment notices, fun lessons, exams and flexible lessons filled in automatically.

There is nothing to install or build: the whole app is one file, `index.html`. It sends no data anywhere.

## Features

- One tab per group or level. Holidays, bank holidays and terms are shared by all groups, so they are entered once a year.
- Group types (Infants, CH1–CH4, CH5, CH6, Y) that load the number of blocks, lessons per block and rules.
- 1-hour groups (two lessons a week) and 2-hour groups (one lesson a week), with each hour shown on its own line.
- Welcome sessions, blocks, optional exceptions to the block length (for example `9=4`), and notices after each block (homework, continuous assessment, or assessment with open and close dates).
- Christmas Fun and Easter Fun placed automatically, with a selector for which fun lessons to include and an option to replace them with regular lessons when the blocks do not fit.
- Term 1 exam placed in the second or third week of January once the required blocks are finished, and an editable end-of-course sequence (revision, exams, summer fun).
- Extra sessions by date or after a given block, and flexible lessons on fixed dates that shift the rest of the schedule.
- Click any lesson title to rewrite it by hand.
- Print / save as PDF, and copy the schedule for pasting into Excel.

## Run it locally

Download `index.html` and open it in any modern browser.

## Publish it with GitHub Pages

1. Create a new repository on GitHub and upload `index.html` and `README.md` to the main branch.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then click **Save**.
4. After a minute or two the app is available at `https://<your-username>.github.io/<repository-name>/`.

If the repository is private, GitHub Pages needs a paid GitHub plan. Otherwise make the repository public.

## Where the data is stored

Settings are saved in the browser's local storage, on the device and browser you use. They are not shared between people or devices, and clearing the browser data removes them. To share a finished schedule, use **Print / save PDF** or **Copy for Excel**.

## Updating each year

Open the app and change the dates under **Terms**, **Holiday periods** and **Bank holidays**, then check each group's first class and end date. Set the holiday types (Christmas, Fallas, Easter) correctly, because the fun lessons and the January exam depend on them.

## Changing the rules

All of the logic lives in the `<script>` section of `index.html`:

- `TPL` holds the settings for each group type.
- `build()` generates the schedule.
- `render()` draws it.

## Licence

Add a licence file if you want others to reuse the code. If the repository is only for internal use, you can leave it out.
