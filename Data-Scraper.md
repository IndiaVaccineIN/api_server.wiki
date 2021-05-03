Scraper code is present in the top-level `scraper` directory.

[![Data Scraper](https://www.planttext.com/api/plantuml/svg/VP7BJiCm44Nt_efHzwooomArD5AL1OyI0KiqViYrS3pHs1RYxt6Dgf0IiPrxF3vNiuq9EUNH2v5SyWOs7IQ4GJ5EXZT2J2LsoaqOqbK6646Y-h1CEUWbkAUt_W5sJtsb57swi0JwuVcnPYuoBQC3aIqY1qEAj0ksOhOEtwqXeOk4n5XKXwPciVarkwTWgRkhWPP2p8PmS_jZqi8n6_w2FNeJD3ASQ_q7TXXFaf3r6dakS04z9b_-lo9cztPk1VhlAYqlYrx9vv2CuJKiDYrqUPIWypYjh7YPoYC3R1InZaA8RQbPJlmD)](https://www.planttext.com/?text=VP7BJiCm44Nt_efHzwooomArD5AL1OyI0KiqViYrS3pHs1RYxt6Dgf0IiPrxF3vNiuq9EUNH2v5SyWOs7IQ4GJ5EXZT2J2LsoaqOqbK6646Y-h1CEUWbkAUt_W5sJtsb57swi0JwuVcnPYuoBQC3aIqY1qEAj0ksOhOEtwqXeOk4n5XKXwPciVarkwTWgRkhWPP2p8PmS_jZqi8n6_w2FNeJD3ASQ_q7TXXFaf3r6dakS04z9b_-lo9cztPk1VhlAYqlYrx9vv2CuJKiDYrqUPIWypYjh7YPoYC3R1InZaA8RQbPJlmD)

1. Fetch District and State Mapping
2. For each state get public reports from the [CoWin Reports API](https://api.cowin.gov.in/api/v1/reports/v2/getPublicReports)
3. Extract and Aggregate CVC information from the reports.
4. For each district, get public reports from the same API.
5. Write both CSVs/JSONs for each state and district.