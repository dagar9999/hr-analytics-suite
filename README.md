# HR & Compensation Analytics Suite (SAP SuccessFactors Ready)

Bilingual (**English / Deutsch**) executive HR analytics dashboards built with **HTML, Tailwind CSS, Chart.js**, and **SAP SuccessFactors OData v2** connectivity. Designed around European & German C&B requirements (EU Pay Transparency Directive, Employer Social Security *Lohnnebenkosten*, and SAP `IT0008` exports).

## Included Dashboards

1. **`index.html` — PeopleMetrics: Attrition & Flight-Risk Engine**
   * Auto-computes tenure, Compa-Ratio, flight-risk score (0–100), primary exit driver, and replacement cost.
   * Supports SAP OData v2 (`d.results[]` + `/Date(...)/` parser), REST API, Google Sheets CSV, and UTF-8 CSV upload.

2. **`pay-transparency.html` — PayEquity EU: Gender Pay Gap Dashboard**
   * Tracks EU Pay Transparency Directive thresholds (`5%` gap flag) across departments, pay grades, and locations.
   * Bilingual EN/DE interface with GDPR-friendly anonymized employee IDs.

3. **`merit-simulator.html` — MeritPlan DE: Annual Merit & Payroll Budget Simulator**
   * Live sliders for Target Budget Pool, Performance Rating multipliers, and Equity Boost (`<0.85` Compa-Ratio).
   * Toggle for German Employer Social Security (*Lohnnebenkosten* `+20.5%`).
   * Direct **SAP `IT0008` LSMW/BDC upload-ready CSV export** (`PERNR, BEGDA, ENDDA, SUBTY, TRFAR, TRFGB, TRFGR, TRFST, LGART, BET01, WAERS`).

## Enterprise Architecture (`sap_proxy.py`)

Direct browser calls to SAP SuccessFactors OData APIs typically trigger CORS and credential-exposure risks. This repository includes a lightweight **FastAPI middleware (`sap_proxy.py`)** that:
* Joins multiple SAP entities (`EmpJob`, `EmpEmployment`, `EmpPayCompRecurring`, `User`) via OData `$expand`.
* Converts SAP `/Date(epoch)/` timestamps to ISO `YYYY-MM-DD`.
* Exposes a single clean JSON endpoint (`/api/employees`) for all three dashboards.

> **Production Note:** In an enterprise landscape, replace the standalone Python proxy with **SAP BTP Destination Service / Integration Suite** or an internal API gateway.

## Quick Start (Proxy)

```bash
pip install fastapi uvicorn httpx
export SF_BASE_URL="[https://api12.successfactors.eu/odata/v2](https://api12.successfactors.eu/odata/v2)"
export SF_ACCESS_TOKEN="your_oauth2_token"
uvicorn sap_proxy:app --reload --port 8000
