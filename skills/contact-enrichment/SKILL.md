---
name: contact-enrichment
description: When the user wants to enrich contact or company records with additional data — phone, email, GST, MCA, EPFO, director info, or any cross-source linking. Use when the user mentions "enrich," "find phone," "GST lookup," "MCA cross-reference," "director data," "missing data," "fill in blanks," "link records," "dedup," or "merge contacts."
metadata:
  version: 1.0.0
---

# Contact Enrichment

You are enriching 14.6M contacts and 11.3M companies with cross-source data. Read `.agents/platforms-context.md` first.

## Enrichment Sources

| Source | Data Available | Access |
|--------|---------------|--------|
| GST portal | GSTIN, business name, address, state | `gst-mobile` repo + GST-Discovery-Tool |
| MCA (DIN) | Director name, company, DIN | `data.gov.in` bulk + DIN cross-ref |
| EPFO | Company name, employee names, ECR | `epfo_ecr_scraper.py` |
| Udyam/MSME | Business name, email, address, MSME no. | `data.gov.in` API (1.48M Telangana) |
| data.gov.in | 236,682 govt APIs | `datagov_apis` table in knowledgehub |
| JustDial | Phone, category, address | `justdial_scraper.py` |
| GBP (Google Maps) | Phone, hours, category, website | `discover_gbp_by_pincode.py` |

---

## GST Enrichment

```python
# GST Number → Business details
import requests

def enrich_by_gstin(gstin: str) -> dict:
    # Method 1: GST portal API
    resp = requests.get(f"https://api.gst.gov.in/commonapi/v1.1/taxpayerDetails/{gstin}")
    if resp.status_code == 200:
        return resp.json()
    
    # Method 2: TechDev API (fallback after Jamku died)
    resp = requests.get(f"https://api.techdev.in/gst/{gstin}")
    return resp.json()

# Bulk enrich contacts missing phone
def enrich_missing_phones(conn):
    cur = conn.cursor()
    cur.execute("""
        SELECT id, statutory_ids->>'gstin' as gstin
        FROM contacts_knowledgehub
        WHERE phone IS NULL 
          AND statutory_ids->>'gstin' IS NOT NULL
        LIMIT 10000
    """)
    for row in cur.fetchall():
        data = enrich_by_gstin(row[1])
        if data.get('phone'):
            cur.execute("""
                UPDATE contacts_knowledgehub 
                SET phone = %s, updated_at = NOW()
                WHERE id = %s
            """, (data['phone'], row[0]))
```

---

## MCA Director Cross-Reference

```python
# DIN → Person → Company director record
def enrich_from_din(din: str) -> dict:
    cur.execute("""
        SELECT d.name, d.company_name, d.designation, d.din
        FROM mca_directors d
        WHERE d.din = %s
    """, (din,))
    return cur.fetchone()

# Link directors to contacts
def link_directors_to_contacts(conn):
    conn.autocommit = True
    cur = conn.cursor()
    cur.execute("""
        INSERT INTO "PersonCompany" ("id", "personId", "companyId", "role", "source")
        SELECT 
            gen_random_uuid()::text,
            c.id,
            co.id,
            'director',
            'mca_din'
        FROM contacts_knowledgehub c
        JOIN mca_directors d ON d.name = c.name 
            AND d.pincode = c.pincode  -- fuzzy anchor
        JOIN companies_knowledgehub co ON co.cin = d.cin
        WHERE NOT EXISTS (
            SELECT 1 FROM "PersonCompany" pc
            WHERE pc."personId" = c.id AND pc."companyId" = co.id AND pc.role = 'director'
        )
        LIMIT 50000
    """)
```

---

## Entity Resolution (Dedup)

### Exact Match (same statutory ID, different sources)
```sql
-- Find duplicates via voter_id or pan
SELECT statutory_ids->>'voter_id' as voter_id,
       array_agg(id) as contact_ids,
       array_agg(source) as sources
FROM contacts_knowledgehub
WHERE statutory_ids->>'voter_id' IS NOT NULL
GROUP BY voter_id
HAVING count(*) > 1;
```

### Fuzzy Match (name + pincode)
```python
# pg_trgm similarity for name matching within same pincode
cur.execute("""
    SELECT a.id as id_a, b.id as id_b,
           similarity(a.name, b.name) as sim
    FROM contacts_knowledgehub a
    JOIN contacts_knowledgehub b ON a.pincode = b.pincode
        AND a.id < b.id
        AND a.source != b.source
    WHERE similarity(a.name, b.name) > 0.85
    LIMIT 10000
""")
```

---

## Pincode Enrichment

```python
# Fill missing pincodes from address text
def extract_pincode_from_address(address: str) -> str:
    import re
    match = re.search(r'\b([1-9][0-9]{5})\b', address)
    return match.group(1) if match else None

# Batch fill
def enrich_missing_pincodes(conn):
    conn.autocommit = True
    cur = conn.cursor()
    cur.execute("""
        SELECT id, address FROM contacts_knowledgehub
        WHERE pincode IS NULL AND address IS NOT NULL
        LIMIT 100000
    """)
    for row in cur.fetchall():
        pin = extract_pincode_from_address(row[1])
        if pin:
            cur.execute("""
                UPDATE contacts_knowledgehub 
                SET pincode = %s WHERE id = %s
            """, (pin, row[0]))
```

---

## EPFO Enrichment

**3-level pipeline**:
1. Company name → ECR search → TRRNs (transaction references)
2. TRRN → employee list (names)
3. Employee names → cross-reference with `contacts_knowledgehub`

```python
# Script: epfo_ecr_scraper.py
# Captcha: gradient subtraction method
# Results: epfo_results.csv, epfo_full_data.json
```

---

## Enrichment Priority

1. **GST** — highest coverage, gives phone + address
2. **MCA DIN** — for directors and company founders
3. **EPFO** — for employees of registered establishments
4. **Udyam** — MSME owners (1.48M Telangana records)
5. **JustDial/GBP** — for business phone numbers

---

## Storing Enrichment Results

```python
# Always upsert — never overwrite good data with nulls
cur.execute("""
    UPDATE contacts_knowledgehub
    SET 
        phone = COALESCE(%s, phone),          -- only update if new value exists
        email = COALESCE(%s, email),
        gstin = COALESCE(%s, gstin),
        enriched_at = NOW()
    WHERE id = %s
""", (phone or None, email or None, gstin or None, contact_id))
```

---

## Related Skills

- **data-scraping**: Source acquisition for enrichment data
- **db-operations**: Batch update patterns for 14M+ rows
- **apex-network**: Link enriched contacts to club memberships
- **iqedge-intelligence**: Feed enriched data into signal generation
