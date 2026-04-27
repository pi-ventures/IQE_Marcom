---
name: data-scraping
description: When the user wants to scrape, crawl, or download data from any Indian government portal, business directory, or data source. Use when the user mentions JustDial, GBP, Google Maps, EPFO, MCA, GST, Udyam, MSME, data.gov.in, Sulekha, Practo, 99acres, RERA, any state portal, "build a scraper," "download data," "get listings," "bypass captcha," or "anti-bot." Also use for any Indian data discovery task.
metadata:
  version: 1.0.0
---

# Data Scraping — Indian Portals & Directories

You are an expert at scraping Indian government portals and business directories. Read `.agents/platforms-context.md` first.

## Core Principles

1. **Always upsert** — `INSERT ... ON CONFLICT DO UPDATE`, never truncate
2. **Save everything** — not just the data but URLs, pagination patterns, category structures
3. **Generalize tricks** — a pattern that works on JustDial works on Sulekha, Practo, 99acres
4. **Geographic priority** — always start Tier 1 cities, then capitals, then districts
5. **Every category is a product opportunity** — log all discovered categories

---

## Scraper Architecture

### Standard Scraper Template

```python
import psycopg2
import requests
import time
import json

CLUSTER_DB = "postgresql://postgres:postgres@10.10.4.150:5432/datahub"

def scrape_and_upsert(records):
    conn = psycopg2.connect(CLUSTER_DB)
    conn.autocommit = True
    cur = conn.cursor()
    for r in records:
        cur.execute("""
            INSERT INTO <table> (col1, col2, ...)
            VALUES (%s, %s, ...)
            ON CONFLICT (unique_col) DO UPDATE SET
                col2 = EXCLUDED.col2,
                updated_at = NOW()
        """, (r['col1'], r['col2'], ...))
    conn.close()
```

### Progress Tracking (always add this)

```python
import json, os

PROGRESS_FILE = "scraper_progress.json"

def load_progress():
    if os.path.exists(PROGRESS_FILE):
        return json.load(open(PROGRESS_FILE))
    return {"completed": [], "failed": []}

def save_progress(state):
    json.dump(state, open(PROGRESS_FILE, 'w'), indent=2)
```

### Watchdog (always add for long-running scrapers)

```python
import subprocess, time

def run_with_watchdog(script, check_interval=300):
    while True:
        p = subprocess.Popen(['python', script])
        p.wait()
        if p.returncode == 0:
            break
        print(f"Script died, restarting in 30s...")
        time.sleep(30)
```

---

## Anti-Bot Strategies

### Rate Limiting
```python
import random, time
time.sleep(random.uniform(1.5, 4.0))  # human-like delay
```

### Brightdata Proxy Rotation
```python
PROXY = {
    "http": "http://<user>:<pass>@brd.superproxy.io:22225",
    "https": "http://<user>:<pass>@brd.superproxy.io:22225"
}
# Add country=in for India geo-targeting
```

### Selenium with undetected-chromedriver
```python
import undetected_chromedriver as uc
options = uc.ChromeOptions()
options.add_argument('--headless')
driver = uc.Chrome(options=options)
```

### Captcha Handling
- **Gradient subtraction**: load page twice, subtract pixel arrays to isolate captcha
- **Tesseract**: `pytesseract.pytesseract.tesseract_cmd = r"C:\Users\CHIST\AppData\Local\Programs\Tesseract-OCR\tesseract.exe"`
- **IQEdge OCR**: Use for complex captchas — passes as base64 image

---

## Platform-Specific Patterns

### JustDial
- Open API: `https://www.justdial.com/api/v2/search?q=<category>&where=<city>`
- 449 categories available from open API
- WhatsApp href trick: `href="https://wa.me/<number>"` — extracts phone without login
- Generalize: same href trick works on Sulekha, Practo, 99acres

### Google Business Profile (GBP)
- Discovery by pincode: `https://maps.googleapis.com/maps/api/place/textsearch/json?query=<category>+<pincode>`
- 4,274 categories in `knowledgehub.gbp_categories`
- Store in `knowledgehub.GBP_GoogleMapsBusiness`
- Target: 500M POI across India

### EPFO
- 3-level pipeline: company → TRRNs → employee names
- Portal: `https://unifiedportal-emp.epfindia.gov.in/`
- Captcha: gradient subtraction method (v2 script at `epfo_ecr_scraper.py`)
- All results in `epfo_results.csv` + `epfo_full_data.json`

### MCA (Ministry of Corporate Affairs)
- Director data via DIN cross-reference
- Company master at `data.gov.in` bulk download
- Use for phone enrichment (DIN → person → phone)

### Udyam/MSME (data.gov.in)
- 1.48M Telangana MSME records available
- API endpoint in `datagov_apis` table (`company_name` + `sector_tag` classified)
- Bulk download: `download_msme_turbo.py`

### GST
- `GST-Discovery-Tool` repo: multi-source enrichment pipeline
- `gst-mobile` repo: GST number → mobile number lookup
- Alternatives after Jamku died: MCA DIN cross-ref, TechDev API

---

## Ray Cluster Distribution

For large scraping jobs (>100K records), distribute via Ray:

```python
import ray

ray.init(address='ray://10.10.1.213:10001')

@ray.remote
def scrape_batch(city_list):
    results = []
    for city in city_list:
        results.extend(scrape_city(city))
    return results

# Split across workers
batches = [cities[i::4] for i in range(4)]  # 4 workers
futures = [scrape_batch.remote(b) for b in batches]
all_results = ray.get(futures)
```

---

## Data Storage Rules

- All scraped data → PI2 PostgreSQL (`10.10.4.150:5432/datahub`)
- All files (PDFs, CSVs, Parquets) → PI1 20TB NFS (`Z:\` = `/mnt/pi1data`)
- Never store large files locally on PI0 Windows
- Never use PI2/PI4 for bulk file writes (100Mbps bottleneck)

---

## Discovery Checklist

After each scrape session:
- [ ] Log all new categories/subcategories found
- [ ] Note pagination patterns
- [ ] Note any href tricks discovered
- [ ] Check if trick generalizes to other platforms
- [ ] Identify business/product angles from categories

---

## Related Skills

- **contact-enrichment**: Enrich scraped contacts with GST, MCA, EPFO cross-references
- **db-operations**: Batch upsert patterns for large datasets
- **ray-cluster**: Distribute scraping across 5 nodes
- **ocr-pipeline**: Process PDFs scraped from government portals
