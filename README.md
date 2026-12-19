# Endoscopy & Colonoscopy Kit Tracker

> [Leia em português](README.pt-BR.md)

A web application created to bring traceability to the daily assembly, sealing, medication consumption, restocking and shift handoff of **25 standardized kits** used for upper gastrointestinal endoscopy (EGD, or *EDA* in Portuguese) and colonoscopy.

> **Public demo:** https://danielmoreira-dev.github.io/Endoscopy-Colonoscopy-Kit-Tracker-/
>
> ⚠️ **Use fictitious data only.** The public demo is a portfolio version. Never enter real patient, staff or institutional information.

## Project status

The application was built from a real hospital-pharmacy workflow and is **under evaluation for possible institutional implementation**. The public repository contains the portfolio/demo version, separated from any restricted operational environment and database.

## The operational problem

Before this project, there was no structured and dependable record showing, for each kit:

- who opened or checked it;
- when it was used;
- which medications and supplies were consumed;
- which yellow and red seals were removed and applied;
- what still needed to be restocked before the kit could be considered ready again.

That gap is especially sensitive when a kit contains controlled medications regulated in Brazil by **Ordinance 344/1998 (*Portaria 344/98*)**. Scattered notes across shifts and workstations make seal numbers, pending restocks and consumption history difficult to reconcile.

The tracker centralizes this routine in one workflow designed around the pharmacy team's real process.

## What the application does

- **25-kit dashboard:** status of kits `01`–`25` as **Ready** or **Pending Restock**, current and previous yellow/red seals, latest movement, filters and search.
- **Consumption recording:** controlled and general medications recorded against the standard quantity for each kit.
- **Restocking workflow:** consumed items remain visible as pending until restocking is confirmed.
- **Seal replacement and inspection mode:** records kits opened without medication consumption, such as expiry checks, accidental seal breaks and routine inspections, together with the reason and new closing seals.
- **Seal validation:** seals are numeric with variable length; removed seals are locked, active seals cannot be reused on another kit, a pending kit may remain open or record optional new seals, and a restocked kit can only close with both new yellow and red seals.
- **Shift history:** searchable movement log with date/time, responsible staff member, kit, movement type, seal transition and consumed items.
- **Local persistence and synchronization:** state is saved in the browser with `localStorage`. A configured deployment can synchronize records through Google Apps Script to a restricted Google Sheet, flag failed submissions as pending and retry them.
- **CSV export:** consumption history can be exported in an Excel-compatible CSV format.
- **A4 audit/restocking sheets:** printable sheets with Code 128 barcodes, including an option to print all 25 kits with their current seals.
- **Creator mode:** PIN-protected administrative controls for JSON backup/restore and double-confirmed clearing of local history.

## How it works

```text
Pharmacy workstation
        │
        ▼
Web application (HTML + Vanilla JavaScript)
        │
        ├── Local browser storage for resilience
        │
        └── Google Apps Script endpoint
                    │
                    ▼
          Restricted Google Sheet
          (operational history)
```

The public demo is not connected to an institutional database. In a configured deployment, the backing spreadsheet must remain restricted to authorized personnel, and users should not be able to edit the underlying records directly.

## Technology

- **Frontend:** HTML5, Vanilla JavaScript and Tailwind CSS
- **Barcodes:** JsBarcode (Code 128)
- **Synchronization:** Google Apps Script and Google Sheets
- **Hosting:** GitHub Pages

## Running locally

Clone the repository and open `index.html` in a browser, or serve the folder with any static-file server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

Synchronization requires a separately configured Google Apps Script endpoint. Do not use a production endpoint or real operational data for local testing.

## Testing

The main workflow has been tested with fictitious data in 20 automated scenarios, including:

- recording consumption of general and controlled medications;
- updating kit status and dashboard indicators;
- persisting data after reloading the page;
- searching and filtering kits and history;
- replacing seals;
- confirming restocking;
- exporting the history to CSV.

## Roadmap

- Strengthen synchronization confirmation, idempotency and conflict handling in configured deployments.
- Add a procedure field to the consumption record.
- Add screenshots and a short demonstration video.
- Continue accessibility and small-screen improvements.

## Data privacy and scope

This repository contains only the client-side application source code and portfolio documentation. It does **not** contain patient records, clinical data, operational logs or institutional database contents.

Anyone testing the public demo must use fictitious data only. A real deployment requires institutional authorization, access control, backup procedures and compliance with local health-data and medication-control requirements.

## Author

Built by **Daniel Jardim Moreira** — Hospital Pharmacist and Software Engineer.

- GitHub: https://github.com/DanielMoreira-dev
- LinkedIn: https://www.linkedin.com/in/moreira-97
