# Tajnid Directory

A phone-friendly directory app for Tarbiyyat / Tajnid work: keep a list of
members, log contact and activity, and prepare monthly reports and messages.

## Original source

- Live original: https://musical-starlight-77e58b.netlify.app/
- Downloaded 2026-12-06 from that Netlify site, unchanged, as the first
  commit in this repository. That is the rollback point: to go back to the
  original, check out the first commit.
- Local backup of the original download:
  `~/workspace/tajnid-directory/tajnid-directory-original-2026-12-06.tar.gz`
  (SHA-256 of index.html:
  `72d5ec4258d2ad3a85b161432cfa10c3db78a098db9bdfe78e73d41afc815a13`)

## Important: your people's data is NOT in this repo

The app stores all members, reports, templates and Tabligh contacts in the
phone/browser's local storage only (`localStorage` keys starting `tajnid`).
No member names or phone numbers are in these files.

To move your data to the GitHub Pages version, use the app's own Backup:
in the Netlify app, Menu > Backup > Save backup file, then in the new
version, Backup > Restore from file. Do that before deleting anything
from the old app.

## Files

- `index.html` — the whole app (single file, HTML + CSS + JS)
- `manifest.json` — installable web-app manifest
- `icon-180.png`, `icon-192.png`, `icon-512.png` — home-screen icons

## Running it

Open `index.html`, or publish with GitHub Pages (Settings > Pages,
deploy from the `main` branch, root folder).

## Features (as of the original)

- Member directory: search, filter by Halqa and Auxiliary (Khuddam, Lajna,
  Ansar, Atfal, Nasirat, Nau Mubai), member count
- New Member form: name, relation, mobile, home phone, address, Member ID,
  Halqa, Auxiliary, Amila member, Bai'at date, photo
- Member detail: call / WhatsApp, address (Apple Maps), log activity,
  ratings for Namaz, Chanda, communication/cooperation, finances and
  children, notes, Wasiyyat, "Watches This Week with Huzoor", children
  (linked family members)
- Import: Tajnid export, CSV with a Halqa column, PDF, or a plain pasted list
- Backup: save a backup file, restore from file, last-backup info,
  delete all members
- Analysis: totals, most active, longest since contact, never contacted,
  needs attention, people contacted per month, this month's activity
- Monthly report: per-month report, saved reports, printable/copyable text
- Atfal survey: survey with parents, summary
- Tabligh contacts: add contacts, log contact, contact type, where met
- Choose message / Message a group: WhatsApp templates, saved templates,
  group broadcast by Halqa/Auxiliary
- Install: Add to Home Screen (iOS Safari), works offline after first load,
  light/dark mode
