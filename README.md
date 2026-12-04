# Endoscopy & Colonoscopy Kit Tracker (Caixas EDA)

> [Leia em português](README.pt-BR.md)

Web application developed to support daily kit assembly, tamper-evident seal tracking, medication consumption/restocking workflows, and shift handoffs across **25 standardized procedure kits (01 to 25)** for Upper Gastrointestinal Endoscopy (EGD / *EDA*) and Colonoscopy.

> **Live Demo:** [https://danielmoreira-dev.github.io/Endoscopy-Colonoscopy-Kit-Tracker-/](https://danielmoreira-dev.github.io/Endoscopy-Colonoscopy-Kit-Tracker-/)

---

## 🎯 Origin & Operational Problem

This project was born directly from a day-to-day operational need faced by me and fellow pharmacists during our regular work routine. As part of our daily responsibilities, we prepare and manage these kits and needed a reliable way to keep track of what happened with each box—previously, we lacked clear, structured traceability and a dependable history of seal changes, medication usage, and pending restocks.

In workflows involving controlled medications (regulated under Brazilian Ordinance 344 / *Portaria 344*) and general medications across shifts and workstations, relying on scattered or manual notes makes it easy to lose track of seal numbers or pending replenishment. This tool centralizes that routine into a clear workflow that enforces seal and restocking checks before saving, preserves a searchable shift history, and generates standardized A4 debit/audit sheets with barcodes.

---

## ⚙️ Key Features

* **25-Kit Status Dashboard (`01`–`25`):** Quick status overview for each kit (**Ready** / *Pronta* or **Pending Restock** / *Com Pendências*), previous and current yellow/red seal numbers, last recorded entry, status filters, and instant search.
* **Consumption & Restocking Workflow:** Tracks controlled medications (Portaria 344) and general medications against standard kit quantities, summarizes used items, and prevents marking a kit as **Ready** until restocking is confirmed.
* **Seal Replacement / Monthly Audit Mode:** Dedicated mode for kits opened without medication consumption (such as expiration checks, accidental seal breaks, or routine inspections), recording the reason and updated closing seals.
* **Mandatory Closing Seal Validation:** Requires new yellow and red closing seal numbers before saving a record.
* **Shift Handoff & Movement History:** Filterable log by date range, kit number, movement type, and keyword search, displaying timestamps, responsible staff, seal transitions, and used medications.
* **Offline Resilience & Cloud Sync:** Saves state locally in the browser (`localStorage`), syncs with Google Sheets via Google Apps Script, flags unsent records as **Pending sync** (*Pendente de envio*) when a network or sync issue occurs, and provides one-click retry for pending syncs.
* **CSV Export & A4 Sheet Printing:** Exports consumption history to **CSV** (Excel-compatible) and generates printable **A4 Debit Sheets** (blank sheets for sealed kits or conference copies with Code 128 barcodes).
* **Creator Mode:** PIN-protected administrative controls for JSON backup/restore and double-confirmed local history clearing.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, Vanilla JavaScript, Tailwind CSS
* **Barcodes:** JsBarcode (Code 128)
* **Backend / Sync:** Google Apps Script & Google Sheets
* **Hosting:** GitHub Pages

---

## 🔒 Data Privacy & Scope

This repository contains **only the client-side web application source code**. No patient records, clinical data, institution names, or operational logs are stored in GitHub. Remote synchronization connects to a configured Google Apps Script endpoint, and any backing spreadsheet should remain restricted to authorized personnel.

---

## 👤 Author

Built by **Daniel Jardim Moreira** — Hospital Pharmacist & Software Engineer.
