# Library Manager (PWA)

A full library management app for daily use — catalog, members, circulation
(issue/return/renew), fines, and printable reports. Works offline once
installed, and stores all data only on the device it's used on.

## What it does

- **Dashboard** — books/copies/members counts, active issues, overdue count,
  today's activity, outstanding fines, quick-action buttons.
- **Catalog** — add/edit/delete titles, accession numbers, rack location,
  copies in stock, academic year added, bulk **import from Excel/CSV**, CSV
  export.
- **Members** — register students/staff, member ID, **stream** (B.A., B.Sc.,
  B.Com., B.B.A., M.A., or any custom value), class/semester, academic
  year/batch, contact, bulk **import from Excel/CSV**, CSV export.
- **Circulation** — issue a book (type-ahead search by accession no/title and
  member ID/name, auto due date), return with automatic fine calculation,
  renew (if not overdue, capped by your renewal limit).
- **Fines** — register of every fine charged, paid/unpaid status, totals.
- **Reports** — circulation register for any single date or date range,
  overdue list (with contact info), **stock report** (totals, category-wise
  breakdown, full listing — filterable by academic year), member-wise
  borrowing history. Each can be printed or exported to CSV.
- **Settings** — college name, current academic year, fine rate, loan period,
  max books per member, renewal limit, accession number prefix, and full JSON
  backup/restore.

## Importing your existing catalog

Catalog → **Import from Excel/CSV** accepts `.xlsx`, `.xls`, or `.csv` files.

- The first row of your sheet should be column headers. Common variations are
  recognised automatically and in any order: *Accession No, Title, Author,
  Publisher, Year, Category, ISBN, Location, Copies, Academic Year*.
- Only **Title** is required — everything else is optional; accession numbers
  are auto-generated for rows that don't have one, and copies default to 1.
- Click "Download template (.csv)" inside the import dialog for a ready-made
  starting file with the right headers.
- You'll see a preview of what will be imported before anything is added —
  nothing is written to your catalog until you confirm.
- This needs an internet connection the first time it's used (to load the
  spreadsheet-reading library); the rest of the app works fully offline.

## Importing members (all streams in one file)

Members → **Import from Excel/CSV** works the same way. Recognised headers:
*Member ID, Name, Type, Stream, Class/Semester, Contact, Academic Year*.

- Only **Name** is required. Member IDs are auto-generated if left blank.
- Put students from every stream — B.A., B.Sc., B.Com., B.B.A., M.A., or
  staff — in a single file; just give each row its own Stream value, and the
  app will sort them out. The preview shows a per-stream count before you
  confirm the import.
- "Type" defaults to Student unless the cell contains "Staff".
- Once imported, use the Stream filter on the Members page to view or export
  any one stream on its own.



## Academic year

Set your current academic year once in Settings (e.g. `2025-26`) — it's used
to pre-fill new books and members, and shown in the sidebar. Each book and
member record keeps its own academic year too, so you can still tag historical
entries differently, and filter the catalog or the Stock register report by
year — handy for NAAC/NBA "books added year-wise" tables.

## Reports with date ranges

The Circulation register report takes a **From** and **To** date — leave them
the same for a single day's register, or widen the range for a week, a month,
or a full semester. There's a "Today" shortcut to jump back to the current
date.

## Getting a stock report

You don't need to dig through tabs for it — a **"Stock report"** button sits
on the Dashboard (Quick actions) and on the Catalog page header, both jumping
straight to Reports → Stock report. It includes overall totals (titles,
copies, available, currently issued), a category/subject-wise breakdown, and
the full title-by-title listing — filterable by academic year, and ready to
print or export to CSV.

## College & library heading (letterhead)

The college name and place from Settings appear as a heading banner at the
top of the app on every screen, with the library name underneath (defaults to
"LIBRARY", editable in Settings → "Library name" — e.g. "Central Library") —
and the same heading prints automatically at the top of every report
(Circulation register, Overdue, Stock report, Member history), so a printed
copy reads as an official document on its own, even without the sidebar.
Each report also keeps its own title and date visible in print (e.g.
"Overdue books report — as on 25 Jun 2026"). Just set the college name, place,
and library name once in Settings and it updates everywhere.

## Hosting it (same as your Work Diary app)

Just two files this time — no separate manifest or icons folder to keep
track of, exactly as simple as the Work Diary app:

1. Create a new GitHub repository (or a folder in an existing one), e.g.
   `Library_Manager`.
2. Upload these two files, side by side in the same folder:
   - `index.html`
   - `sw.js`
3. In the repo settings, enable **GitHub Pages** → deploy from the `main`
   branch, root folder.
4. Your app will be live at:
   `https://<your-username>.github.io/<repo-name>/`
5. Open that link on your phone or laptop and use the **"Install App"** button
   in the sidebar (bottom-left) — one click, and it behaves like a normal
   app icon and works fully offline, on both desktop and Android.

You can also just open `index.html` directly from a folder on your computer
without hosting it anywhere — except note that **installing as an app and
working offline both require the page to be served over `https://` (or from
`localhost`)** — opening the file directly by double-clicking it (a `file://`
address) will run the app fine, but the browser won't offer to install it or
cache it for offline use from that mode. Hosting it on GitHub Pages (step 3-4
above) is the easiest way to get a proper `https://` address.

## Save and Install App buttons

Two buttons sit at the bottom of the sidebar:

- **Save** — instantly downloads a full backup of your data (same as
  Settings → "Download backup"). Quick to use before closing for the day.
- **Install App** — installs the app itself, with no app store needed:
  - On **desktop Chrome/Edge** and **Android Chrome**, it triggers the
    browser's native one-click install prompt directly.
  - On browsers that don't support that (Firefox, Safari, or if the prompt
    hasn't appeared yet — this can take a moment on a first visit), it shows
    quick step-by-step instructions for desktop, Android, and iPhone/iPad
    instead — so there's always a way in.
  - Once installed, the button changes to "Installed" automatically.

The app icon and the install configuration are now built directly into
`index.html` itself (no `manifest.json` or `icons/` folder needed) — this
removes the most common cause of installation not working: a missing or
mismatched icon/manifest file when uploading to GitHub.

## Data & backups

All books, members, and transactions are stored in the browser's local
storage on that one device — nothing is sent anywhere. Because of that:

- **Back up often.** Settings → "Download backup (.json)" saves everything.
  Keep a copy in your Google Drive or email it to yourself before NAAC/NBA
  reporting periods or before clearing browser data.
- **Restore** with the matching button in Settings if you switch devices or
  need to recover from a backup file.
- If you want the same data to show up on more than one device (e.g. your
  desk computer and a circulation-counter laptop), back up on one and restore
  on the other — there's no automatic syncing between devices.

## Day-to-day use

- **Add the catalog once**: enter your existing titles via Catalog → "Add
  title" (or build them up gradually as books are first issued).
- **Issuing**: Circulation → Issue a book → start typing the accession number
  or title, and the member's ID or name — both have autocomplete.
- **Returning**: Circulation → Return/renew → search, then Return. If it's
  late, the fine is calculated automatically from your configured per-day
  rate and shown before you confirm.
- **Circulation register for your records**: Reports → Circulation register,
  pick a date or a range, then Print or Export CSV.

## Defaults (change anytime in Settings)

- Loan period: 14 days
- Fine: ₹2/day late
- Max books per member: 3
- Max renewals per issue: 2
