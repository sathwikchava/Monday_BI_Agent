# Skylark Drones - Monday.com Business Intelligence Agent

An AI-powered Business Intelligence Agent designed for founders and executives to query sales pipeline and operations data across Monday.com boards. Built with React, Tailwind CSS, Chart.js, and Google Gemini API.

## 🚀 Live Hosted Prototype
* **Hosted App URL:** **[https://skylark-monday-bi-agent.netlify.app](https://skylark-monday-bi-agent.netlify.app)**
* **Unique Deploy URL:** [https://6a941f6540eb97a1f5922e3e--skylark-monday-bi-agent.netlify.app](https://6a941f6540eb97a1f5922e3e--skylark-monday-bi-agent.netlify.app)

---

## ⚡ Automated Out-of-the-Box Configuration
For instant evaluation, the application is **fully configured and automated**:
* **Pre-populated Credentials**: Your Monday.com API Token, Deals Board ID (`5030970471`), Work Orders Board ID (`5030970301`), and Gemini API Key are already pre-loaded into the app configuration.
* **Auto-Sync on Load**: When you open the hosted URL, the app automatically triggers a live sync to fetch your Monday.com datasets without requiring any manual inputs or clicking "Sync API".
* **Model Version**: Powered by the verified `gemini-3.6-flash` model.

---

## 🛠️ Tech Stack & Architecture

* **Frontend**: React (Vite SPA) + Tailwind CSS + Lucide Icons
* **Charts**: Chart.js (`react-chartjs-2`) for dynamic data rendering
* **Excel Parsing**: SheetJS (`xlsx`) for local excel file parser fallback
* **AI Model**: Google Gemini (via `@google/generative-ai`)
* **Deployment**: Netlify

---

## 📋 Features

1. **Monday.com API Sync**: Connects dynamically using GraphQL API to pull the latest Deal and Work Order board items.
2. **Offline Excel Fallback (Trial Mode)**: Allows testing the agent immediately by uploading the provided Excel sheets without configuring a Monday.com account.
3. **Conversational BI Chat**: Ask natural language questions about revenues, sectors, deal owner performance, or collection metrics.
4. **Interactive Visualizations**: Generates dynamic charts (Bar, Line, Pie, Doughnut) inline in the chat bubble with a single-click image download feature.
5. **Data Quality Audit**: A dedicated **Data Inspector** tab detailing column structure, counts, missing/null value stats, and data formatting issues.
6. **Print-Ready C-Suite Reports**: A **Leadership Report** page that compiles executive KPI metrics and table breakdowns, styled to export as a clean PDF via the browser's print dialog (`Ctrl+P` or `Cmd+P`).

---

## ⚙️ Monday.com Configuration & Setup Guide

To connect your own Monday.com boards to the application:

### Step 1: Create the Boards
1. Log in to Monday.com.
2. Create a new Board named `Deals Board`.
3. Create another Board named `Work Orders Board`.

### Step 2: Import the Excel Data
1. Open the board settings, click **Add Item** -> **Import Items from Excel**.
2. For the `Deals Board`, upload `Deal funnel Data.xlsx`.
3. For the `Work Orders Board`, upload `Work_Order_Tracker Data.xlsx`.
4. Ensure columns are correctly mapped:
   * Map currency amounts as **Numbers** or **Text** columns.
   * Map dates as **Date** columns.

### Step 3: Get your API Token & Board IDs
1. Click on your profile picture in Monday.com (bottom left) -> **Developer** -> **My Access Tokens** -> Copy your Personal API Token.
2. The **Board ID** is the number in the URL when viewing a board: `https://<workspace>.monday.com/boards/<BOARD_ID>`. Copy the board IDs for both boards.

---

## 💻 Local Setup & Development

### Prerequisites
* Node.js (v18 or higher)
* NPM or Yarn

### Instructions
1. Unzip/clone the source code repository.
2. Run `npm install` to install all dependencies.
3. Start the local developer server:
   ```bash
   npm run dev
   ```
4. Open `http://localhost:5173` in your browser.

---

## 🔒 Security & Privacy

This application is **100% serverless and local-first**. 
* All API keys and tokens are stored inside your browser's local storage (`localStorage`).
* Monday.com boards are queried directly from your browser.
* Data is sent directly to Google Gemini's API endpoint and is never routed, cached, or stored on any intermediate server.
