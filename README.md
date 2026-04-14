# Automotive TARA — ISO 21434 Registry

A browser-based **Threat Analysis and Risk Assessment (TARA)** tool for automotive telematics, built as a single self-contained HTML file. No installation or backend required.

---

## What It Does

Helps cybersecurity engineers perform ISO 21434-compliant TARA by linking assets, threats, and mitigations into a structured risk registry — all in the browser.

---

## Features

- **TARA Registry Table** — Add entries that map an asset → threat → impact/feasibility → risk score → mitigation
- **Risk Scoring** — Automatically calculates risk level (Critical / High / Medium / Low) from impact and feasibility inputs
- **Database Manager** — Add, edit, and delete Assets, Threats, and Mitigations via a side panel
- **Filters & Search** — Filter registry rows by risk level, attack vector, security property, or free-text search
- **Export to Excel** — Download the full registry as an `.xlsx` file
- **Session Persistence** — Registry entries are saved to `localStorage` and restored on next visit
- **Entry History** — Previously saved entries are kept in a history log across sessions
- **Dark / Light Mode** — Toggle between themes
- **Hover Tooltips** — Hover over any asset, threat, or mitigation selector to see full details

---

## Pre-loaded Data

| Type | Count |
|------|-------|
| Assets | 75 |
| Threats | 65 |
| Mitigations | 65 |

All assets, threats, and mitigations cover automotive telematics attack surfaces including TCU, OBD-II, CAN bus, V2X, OTA updates, and fleet management systems.

---

## Usage

1. Open `MY_TARA_PROJECT.html` in any modern browser
2. Use **＋ New Entry** to add a registry row
3. Select an Asset, Threat, Impact, Feasibility, and Mitigation per row
4. Risk score is calculated automatically
5. Use **⬇ Export** to download the registry as Excel
6. Use the **Database Manager** (Assets / Threats / Mitigations buttons) to customize the pre-loaded data

---

## Tech Stack

- Plain HTML, CSS, JavaScript — no framework, no build step
- Bootstrap 5.3 (CDN)
- Google Fonts — Inter (CDN)
- SheetJS (for Excel export, CDN)

---

## Standards Reference

- **ISO/SAE 21434** — Road vehicles: Cybersecurity engineering
- **TARA** — Threat Analysis and Risk Assessment methodology
