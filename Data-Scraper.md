Scraper code is present in the top-level `scraper` directory.

1. Fetch District and State Mapping
2. For each state get public reports from the [CoWin Reports API](https://api.cowin.gov.in/api/v1/reports/v2/getPublicReports)
3. Extract and Aggregate CVC information from the reports.
4. For each district, get public reports from the same API.
5. Write both CSVs/JSONs for each state and district.