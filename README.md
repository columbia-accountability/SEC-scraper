# SEC Scraper (`Untitled0.ipynb`)

A Google Colab Jupyter Notebook for cross-referencing Columbia University and Barnard College trustees, institutional filings, and public contracting records against surveillance, defense, and ed-tech watchlists.

> **Note:** The pasted JSON of `Untitled0.ipynb` is truncated at the end inside `run_littlesis()`, and there is no download/export block at the bottom of the final all-in-one cell.

## What the Notebook Does

The notebook contains two workflows:

- **Modular trustee & watchlist cells (earlier cells):**
  - Loads **56** trustee name entries (**21** Columbia, **35** Barnard including `"Abigail Klem"` alias, with spelling corrections noted for `"Alan Fleischmann"` and `"Serge Przedborski"`).
  - Scans SEC **Forms 3 and 4** (up to `LIMIT = 100` filings per company/form) across `PUBLIC` (`CORE` + `BROAD` tickers/CIKs) for fuzzy first/last-name matches.
  - Includes a progress/results cell (`hits_df`, `trustee_leads.csv`) and LittleSis entity/connection checks.
- **All-in-one Columbia investigation cell (final cell):**
  - Runs connectivity checks against SEC EDGAR EFTS, ProPublica Nonprofits, USAspending, and LittleSis.
  - **13F-HR holdings:** Pulls Columbia University (`CIK 1420995`) `13F-HR` filings and flags watchlist/ticker matches.
  - **IRS Form 990 / 990-T XML:** Downloads XML returns for EIN `135598093` from ProPublica, extracts `IRS990ScheduleL`, `IRS990ScheduleR`, and `ContractorCompensationGrp` records, and checks keyword/trustee matches.
  - **SEC full-text search (EFTS):** Searches watchlist issuers for mentions of `"Columbia University"` or `"Trustees of Columbia"`.
  - **USAspending:** Queries DHS awards (`A`–`D` contracts and `02`–`05` grants from `2007-10-01` to present) and subawards for Columbia and watchlist terms.
  - **LittleSis:** Searches `"Columbia University"` connections (truncated mid-append in the provided JSON).

## Prerequisites & Required Email (`EDGAR_IDENTITY`)

- **Packages:** `edgartools`, `requests`, `pandas` (plus standard-library `re`, `time`, `os`, `traceback`, `xml.etree.ElementTree`).
- **SEC EDGAR identity (email required):** SEC EDGAR requires a `User-Agent` header containing a name/organization and contact email. The notebook reads `EDGAR_IDENTITY` from Colab `userdata` (with an `input()` fallback in the all-in-one cell) and passes it to `edgar.set_identity(...)` and `SEC_UA`.
- **Rate limits:** Keep EDGAR requests at or below 10/second; the notebook also sleeps between ProPublica, USAspending, and LittleSis calls.

## Setup & Usage

1. Open `Untitled0.ipynb` in Google Colab (or Jupyter).
2. In Colab, add a Secret named `EDGAR_IDENTITY` formatted as `OrganizationName contact@example.org`.
3. Run the cells in order—or run only the final all-in-one cell, which is written to be self-contained.

## Outputs

- **Modular workflow:** `trustee_leads.csv` (downloaded via `google.colab.files`).
- **All-in-one workflow (`save()`):**
  - `columbia_leads.csv`
  - `columbia_990_records.csv`
  - `columbia_13f_holdings.csv`
