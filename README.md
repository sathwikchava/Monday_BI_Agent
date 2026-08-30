# Skylark Drones - Business Intelligence Agent

An executive decision-support system featuring conversational AI reasoning, interactive charting, and dynamic Monday.com data synchronisation. Built to help founders and leadership teams query pipelines, operational trackers, and collections instantly.

---

## 🛸 Live Production Dashboard
* **Production Prototype URL:** **[https://skylark-monday-bi-agent.netlify.app](https://skylark-monday-bi-agent.netlify.app)**
* **Unique Build URL:** [https://6a942b50f71f4fad2e7d592b--skylark-monday-bi-agent.netlify.app](https://6a942b50f71f4fad2e7d592b--skylark-monday-bi-agent.netlify.app)

---

## 🎨 Visual Interface & Theme
The application features a bespoke **Cyberpunk / Dark Neon / Tech Dashboard** theme designed to present high-density business metrics in a modern executive format:
* **Glowing KPI Cards**: High-contrast, glowing borders representing key operational health factors (Pipeline Value, Active Work Orders, Billed Revenue, and Completion Rate).
* **Two-Column Chat Grid**: Arranges prompt chips vertically on the left side of the dashboard, keeping the right side clean for chat bubbles and dynamic charts.
* **Modern Chat Bubbles**: Features crisp indigo styling for user questions and subtle amber border offsets for agent responses, optimized for dark-mode readability.

---

## ⚡ Core Capabilities

1. **Monday.com GraphQL Sync**: Connects directly to Monday.com APIs in real-time to fetch, compile, and analyze board items.
2. **Offline Spreadsheet Fallback**: Allows immediate trial evaluation by uploading Excel files (`.xlsx`) directly in the browser—parsing and normalizing them client-side in the same format.
3. **Conversational AI Agent**: Ask natural language business questions about sector revenues, BD personnel performance, collections, and AR prioritization.
4. **Interactive Charting**: Agent outputs render as live visual charts (Bar, Doughnut, Line, Pie) with single-click PNG download capabilities.
5. **Print-Ready C-Suite Reports**: A dedicated tab compiles metrics into an executive briefing layout, styled specifically for PDF export via the browser.

---

## 🛡️ Data Resilience & Normalization Rules
Real-world operational data is often inconsistent. The app implements automated data cleansing on the fly:
* **Date Normalization**: Automatically converts numeric Excel date serials into standard ISO format strings, and formats string-based months.
* **Currency/Numeric Scrubbing**: Strips symbols (e.g. ₹, $, commas, and spaces) from currency values to ensure math operations don't fail.
* **Data Quality Index**: Audits missing cells, logging data warning caveats in the Data Resilience tab to communicate data quality issues.

---

## 🔒 Security & Privacy
This application is **100% serverless and local-first**:
* **Direct Client Queries**: All credentials (API tokens, board IDs, and model keys) are stored in the client's browser (`localStorage`) and never sent to a backend database or intermediate server.
* **Model Communication**: Queries are sent directly to the model endpoint, protecting commercial secrets and ensuring maximum data privacy.

---

## ⚙️ Monday.com Board Configuration

To link your own Monday.com boards:
1. Create a **Deals Board** (for sales pipeline tracking) and a **Work Orders Board** (for project execution tracking).
2. Import the respective Deal and Work Order tracker datasets.
3. Map columns correctly (Numbers for values, Dates for dates, Status columns for execution stages).
4. Get your Personal Access Token from **Developer -> My Access Tokens** in your profile settings.
5. Copy the board IDs from the URL of your Monday.com board view.
6. Open the app, expand the Settings panel, input the credentials, and hit **Sync API**.
