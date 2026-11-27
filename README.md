# 🧭 Celestial Navigation & Compass Observation Book
### *Modern Web-Based Navigator Light & Automated Logbook System for Deck Officers*

[![GitHub](https://img.shields.io/badge/GitHub-yigitalpsari-blue?logo=github)](https://github.com/yigitalpsari)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Pure Vanilla JS](https://img.shields.io/badge/Vanilla_JS-100%25_Offline-orange.svg)]()
[![Platform: Web](https://img.shields.io/badge/Platform-All_Browsers-lightgrey.svg)]()

---

### 🌟 Overview
**Celestial Navigation & Compass Observation Book** is a standalone, single-file offline web application built specifically for bridge watchkeeping officers and navigators. It serves two essential purposes:
1. Replaces the legacy shipboard software **Navigator Light (Celestial Navigation)** with an accurate, modern astronomical calculation engine.
2. Eliminates manual math by automatically calculating and populating the exact two-page **Compass Observation Book** ledger with instant live updates and native `.xlsx` Excel export.

It runs **100% offline** with zero external dependencies (no frameworks, no CDNs, no external npm packages) — ensuring full operational capability in the middle of any ocean.

---

### ✨ Key Features

- 🛰️ **High-Precision Ephemeris Engine (Jean Meeus Algorithms):**
  - Instant calculations for **Sun**, **Moon**, and **Polaris**.
  - Outputs: **GHA, Declination (Dec), LHA, Right Ascension (RA), Semi-Diameter, Calculated Altitude ($Hc$), and Azimuth ($Az.calc / Z_n$)**.
  - Accurate solar events: **Sunrise, Meridian Passage (Transit GMT), Sunset, Morning & Evening Civil Twilights**.
  
- 📖 **Exact Physical Logbook Replica:**
  - Mirrors the physical two-page Compass Observation Book ledger format used in merchant vessels worldwide.
  - Two-tier column layout: `DATE`, `G.M.T. / LOCAL`, `SHIP'S POSITION` (LAT/LONG), `SHIP'S HEAD` (GYRO/STD/STEER), `BEARING` (TRUE/GYRO/STD), `OBJECT`, `ERROR` (GYRO/STD/STEER), `VARIATION`, `DEVIATION` (STD/STEER), `HEEL`, `REMARKS`, `OBSERVER`.

- 🧠 **Smart Maritime Math & Auto-Fill:**
  - $\text{True Bearing} = Az.calc$
  - $\text{Gyro Bearing} = Az.calc - \text{Gyro Error}$
  - $\text{Compass Error} = \text{Variation} + \text{Deviation (Standard)}$
  - $\text{Standard Bearing} = Az.calc - \text{Compass Error}$
  - $\text{Ship's Head Standard} = \text{Ship's Head Gyro} + \text{Gyro Error} - \text{Compass Error}$
  - **Auto Celestial Object Selection:** Automatically selects `SUN` (04:00–16:00) and `MOON` (16:00–04:00) based on watch time.
  - **Auto Remarks Detection:** Calculates relative bearing between Ship's Head Gyro and $Az.calc$ to automatically assign `STBD RPT` (Starboard) or `PORT RPT` (Port).
  - **Auto Observer Assignment:** Automatically selects the on-duty watch officer based on the custom watch schedule.

- ⚙️ **Dynamic Watch Schedule & Settings Modal (⚙️):**
  - Add, edit, or delete officers and multiple custom shift intervals (e.g. Master, Chief Officer 04-08/16-20, 2nd Officer 00-04/12-16, 3rd Officer 08-12/20-24).
  - Toggle table 2nd column time display between **G.M.T.** and **LOCAL (Watch Time)**.

- 📊 **Pure Client-Side Native OpenXML Excel Export (.xlsx):**
  - Generates genuine Microsoft OpenXML (`.xlsx`) files directly in client-side JavaScript using uncompressed ZIP streams.
  - Zero format mismatch errors, explicit column widths, text formatting (no Excel `####` date overflow bug), and merged dual-level header rows.

- 🖨️ **Print & PDF Optimized (Landscape A4):**
  - One-click print stylesheet that strips away forms and controls, printing solely the clean logbook ledger across landscape A4 paper.

- 🌓 **Dual Themes:**
  - **Night Mode (Gece Modu):** High-contrast dark theme designed for bridge night watches without blinding night vision.
  - **Day Mode (Gündüz Modu):** Classic Windows/Navigator Light aesthetic.

- 🌐 **Full Bilingual UI Support (EN / TR):**
  - Instant toggle with national flags (`🇬🇧 English` / `🇹🇷 Türkçe`).

- 💾 **Permanent Local Storage:**
  - All log entries, custom officer schedules, theme, and language preferences persist across reloads and browser sessions.

---

### 🚀 Getting Started

No installation, Node.js, or server required!

1. Clone or download this repository:
   ```bash
   git clone https://github.com/yigitalpsari/compass-observation.git
   ```
2. Double-click `COMPASS_OBSERVATION.html` to open it in any web browser (Chrome, Edge, Firefox, Safari, Opera).
3. (Optional) Save it to a USB flash drive or ship's desktop for completely offline use at sea.

---

### 👨‍💻 Developer
- **Yiğit Alp Sarı** - [GitHub Profile](https://github.com/yigitalpsari)

---

### 📄 License
This project is open-source and available under the [MIT License](LICENSE).
