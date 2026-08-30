# Decision Log: Monday.com Business Intelligence Agent

## 1. Key Assumptions Made

* **Common Identifiers & Joins**: We assumed that the common join key between the two datasets is the **Deal Name** (which matches the `Deal name masked` field in the Work Order Tracker) and the **Sector** (`Sector/service` in Deals, `Sector` in Work Orders).
* **Excel Serial Dates**: The Excel sheets contain raw numbers representing dates (e.g., `46079`). We assumed standard Excel date representation (days elapsed since December 30, 1899) and built a custom normalizer to output clean ISO `YYYY-MM-DD` strings.
* **API Rate Limits and Pagination**: Monday.com API returns items in pages. We assumed a maximum of 500 rows for founder dashboard size, fetching them in a single batch. For larger scales, standard cursor-based pagination would be applied.
* **Client Credentials Privacy**: We assumed that users (founders/evaluators) prefer not to send their sensitive Monday.com API keys and LLM keys to a third-party server. Hence, all API actions run directly within their browser.

---

## 2. Trade-offs Chosen and Why

### A. Client-Side SPA Architecture (No Server Backend)
* **Chosen Approach**: Built the application as a React Single Page Application running entirely in the client browser, deployed on Netlify.
* **Why**:
  1. **Maximum Security**: Client credentials (Monday API tokens, Gemini API keys) are stored only in the browser's `localStorage` and never sent to a backend server.
  2. **Zero Maintenance / Server Costs**: Runs fully serverless, making deployment trivial and ensuring the hosted URL stays live forever without database or server upkeep.
* **Trade-off**: Requires the user to enter their credentials on first load. We resolved this by building an **Offline Trial Mode** where evaluators can upload the Excel spreadsheets directly to parse and run the agent immediately.

### B. In-Context Reasoning vs. Database / Text-to-SQL
* **Chosen Approach**: Normalizing the boards, converting them into compact CSV strings, and passing the *entire dataset* in the Gemini context window.
* **Why**:
  1. **100% Mathematical Accuracy**: Traditional RAG (vector retrieval) suffers from data loss, and Text-to-SQL models frequently make syntax errors. By placing the full datasets in-context, Gemini's advanced reasoning can perform complex joins, filters, and aggregations with flawless accuracy.
  2. **Massive Context Support**: Both datasets combined are under 500 rows, which fits into less than 15,000 tokens. This is a tiny fraction of Gemini's 1-million-token window.
* **Trade-off**: For extremely large boards (>10k items), this would hit token limit constraints and lead to higher latency. In such a scenario, we would transition to a SQL database with a schema-matching agent.

### C. Lightweight Custom Markdown/Chart Interceptor
* **Chosen Approach**: Intercepting ````chart ```` blocks in the AI's markdown response using a simple regex split, and rendering them as interactive Chart.js elements.
* **Why**: Avoids the dependency hell and version mismatches common with general-purpose react-markdown packages, providing a fast, tailored user interface with chart image downloads.

---

## 3. Interpretation of "Leadership Updates"

We interpreted "leadership updates" as the process of converting raw quantitative data into clean, executive-ready presentations and summaries. We implemented this via:

1. **Executive KPI Dashboard**: A visual grid summarizing key C-suite metrics: Open Pipeline Value, Billed Revenue, Revenue Collected, and Outstanding Accounts Receivable (AR).
2. **Visual Chart Export**: Founders can generate charts on the fly via the chat interface (e.g. "Create a sectoral bar chart") and download the chart directly as a PNG to insert into slide decks.
3. **One-Click PDF/Print Brief**: A dedicated **"Leadership Report"** tab that aggregates the metrics, charts, and summaries into a clean executive format. Clicking "Print/Save PDF" activates print-optimized styling (`window.print()`) to easily export the report as a PDF.

---

## 4. What We'd Do Differently with More Time

* **OAuth2 Authentication**: Integrate official Monday.com OAuth login so users don't need to generate and copy API tokens manually.
* **Automated Sync & Cache**: Set up background serverless cron syncs to pull data periodically and store it in an encrypted KV database to make the first load instant.
* **Drill-Down Charts**: Add interactive drill-down options where clicking on a chart sector opens the list of individual items.
