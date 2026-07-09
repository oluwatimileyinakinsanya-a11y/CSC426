# IRO — Issues Reporting Outlet

Mini web interface for CSC426 Weekend 3. Lets AAUA students and host-community
indigenes (Akungba, Iwaro, Etioro, Ayegunle) file and track community issues.

## Run it
Open `index.html` in any browser — no build step, no server required.

## What it does
- Submit a report: reporter type, community, category, title, description
- Reports appear on a live board, filterable by community
- Each report gets a reference code and a status (Open / In progress / Resolved)
  that can be updated inline

## Scope
This is a client-only prototype — reports live in memory for the browser
session and clear on refresh, in line with the "avoid complexity" brief for
this submission. A production version would add a backend (e.g. a small
Node/Express + database API) so reports persist and are visible across users.

## Files
- `index.html` — the full app (HTML/CSS/JS, no dependencies beyond Google Fonts)
