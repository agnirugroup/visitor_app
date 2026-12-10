# Visitor app — rules for anyone (human or Claude) changing this project

Front-desk visitor check-in app. One static file (`index.html`) served by GitHub Pages at
https://agnirugroup.github.io/visitor_app/. No backend: data lives in the browser's
localStorage on the device that opened the page.

## What the app must do (agreed with the front desk)

1. **Scan the ID card** and read **only the machine-readable name line** — the last line on
   the back of an ID card (first MRZ line on a passport):
   `NOMDEFAMILLE<<PRENOM<PRENOM<<<<`
   - `<<` separates the last name from the first names; a single `<` separates words.
   - Keep **only the first first name** (`DUPONT<<JEAN<MARC` → `DUPONT` / `JEAN`).
   - Compound last name: `DE<LA<CRUZ<<MARIA` → `DE LA CRUZ` / `MARIA`.
   - **Never add, correct or guess letters** after the scan. Keep characters exactly as read.
   - Read nothing else from the card. Never store the ID photo.
   - Driving licence or unreadable line → manual entry (last name + first name only).
2. As soon as both names are read, the visit is **saved automatically** with the **arrival
   date and time** (time of the scan), with no confirmation step.
3. The app then shows a **record page**: last name, first name, date, arrival time — and a
   main action, the **Check-out** button (green). Below it, two small links — **Modifier**
   (fix a misread name by hand) and **Supprimer** (delete the visit, with confirmation).
   Tapping a visitor in any list reopens this record page. No signature, host, company or badge.
4. **Check-out** records the departure time. A visitor not checked out by the end of the day
   (default 18:00, adjustable on the home page) is shown **in red**.

## Screens

- **Cette semaine** (home): only this week's visits (Monday → today), grouped by day.
  Older visits never checked out stay in a red "Check-out manquant" block.
- **Par mois**: every visit grouped by month, foldable, with count and Excel (CSV) copy.

## Conventions

- The whole interface is **in French**; dates and times in `fr-CH` format (24 h).
- When changing `index.html`, bump `APP_VERSION`: open pages compare it with the live file
  and reload themselves, so phones don't keep an old cached version.
- `?test=1` at the end of the URL turns on test mode: the raw name line read by the scanner
  is shown, to diagnose bad scans.
- Work on a branch and open a pull request; merging to `main` publishes the live site.
- Don't use visitors' ID photos for testing — use your own card or an official specimen.
