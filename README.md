# Universal Web Scraper & Analytics Dashboard

A Python scraper for pages with repeating product listings. The CLI detects record blocks, extracts title, price and availability, writes results to PostgreSQL, and exports CSV. The Streamlit dashboard visualizes the checked-in sample CSV.

[Streamlit deployment](https://universal-web-scraper-kd3bu6vkhxqqjzmcuqg2sz.streamlit.app/)

## Run locally

From the repository root, create and activate a virtual environment. On macOS or Linux, use `source .venv/bin/activate`.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run dashboard/app.py
```

## Try it

The dashboard starts with sample data and needs no database. Use search and filters to explore the dataset or export filtered rows.

To run the CLI, create a local PostgreSQL database and set `DATABASE_URL` to a Psycopg connection URI. Enter a URL you are authorized to scrape when prompted.

```powershell
$env:DATABASE_URL = "postgresql://postgres:local_password@localhost:5432/scraper_db"
python universal_v2.py
```

The separate Scrapy example targets Books to Scrape and follows catalog pagination. Run `scrapy crawl books -O books.csv` from `universal_scraper/`.

![Dashboard overview](screenshots/dashboard_overview.png)

## Repository layout

```text
universal_v2.py       Interactive scraper entry point
scraper/             Fetching, record detection, field parsing, storage, export
universal_scraper/   Scrapy project with a pagination example
dashboard/app.py     Streamlit analytics interface
data/products.csv    Sample dashboard dataset
screenshots/         Example results
```

## Scope and limitations

The CLI uses Requests and BeautifulSoup and depends on repeating markup in the returned HTML. Sites that render listings in JavaScript may require another ingestion path. Use a dedicated development database and obey website terms and robots directives.

Built by [Ayush Sankhyan](https://github.com/ayushsankhyan).
