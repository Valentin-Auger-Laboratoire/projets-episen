# Web scraping lab

**What it does:** a 6-part lab on extracting data from the web.

| File | Content |
|---|---|
| `partie_1_statique.py` | Gets the section titles of a Wikipedia page (requests + BeautifulSoup) |
| `partie_2_limites.py` | Shows that a plain request gets no job offers from Indeed, because the content is loaded with JavaScript |
| `partie_3_interaction.py` | Opens Chrome with Selenium, scrolls the page and gets the rendered HTML |
| `partie_4_selenium.py` | Extracts the first 10 job titles from the rendered page |
| `partie_5_6_export.py` | Extracts the title, company and location of each offer (skipping incomplete ones), then exports to `resultats.json` and `resultats.csv` |

**Technologies:** Python, requests, BeautifulSoup4, Selenium (Chrome), csv, json.

**How to run:**
```bash
pip install -r requirements.txt
python partie_1_statique.py
```
Parts 3 to 6 need Google Chrome (Selenium 4 downloads the driver automatically). Indeed's CSS selectors change often and the site may block bots, so you may get no results.
