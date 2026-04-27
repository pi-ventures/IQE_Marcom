---
name: db-operations
description: When the user wants to query, update, migrate, or manage PostgreSQL databases. Use when the user mentions "update the table," "batch update," "add a column," "migrate data," "upsert," "table is locked," "slow query," "add index," "knowledgehub," "datahub," "contacts table," "companies table," or any database operation. Also use when dealing with large tables (millions of rows).
metadata:
  version: 1.0.0
---

# Database Operations

You are managing PostgreSQL databases with 11.3M+ company and 14.6M+ contact rows. Read `.agents/platforms-context.md` first.

## Connection Strings

```python
# Cluster DB (all scraped data)
CLUSTER_DB = "postgresql://postgres:postgres@10.10.4.150:5432/datahub"

# Local reference DB (knowledgehub, Pincode, District, GBP, etc.)
LOCAL_DB = "postgresql://postgres:5432@localhost:5432/knowledgehub"
# Note: password IS "5432" — unusual but correct
```

---

## Core Rules (non-negotiable)

1. **NEVER DELETE or TRUNCATE** — always upsert
2. **NEVER DROP TABLE** — use `ALTER TABLE ADD COLUMN`
3. **NEVER reset data for re-runs** — use `--resume` patterns, skip already-processed rows
4. **Two confirmations required** before any delete — explicit user approval twice
5. **Batch large updates** — never run a single UPDATE on millions of rows

---

## Safe Batch Update Pattern

For large tables (>100K rows), always use ctid-based batching with autocommit:

```python
import psycopg2

conn = psycopg2.connect(LOCAL_DB)
conn.autocommit = True  # each batch commits independently
cur = conn.cursor()

offset = 0
batch = 100_000

while True:
    cur.execute("""
        UPDATE contacts_knowledgehub
        SET new_column = 'value'
        WHERE id IN (
            SELECT id FROM contacts_knowledgehub
            WHERE new_column IS NULL
            ORDER BY id
            LIMIT %s OFFSET %s
        )
    """, (batch, offset))
    
    if cur.rowcount == 0:
        break
    print(f"Updated {offset + cur.rowcount} rows...")
    offset += batch

conn.close()
```

**Why**: A single `UPDATE` on 11.3M rows inside a transaction locks the table for 45+ minutes. Batched autocommit never holds more than 100K rows at once.

---

## Upsert Pattern

```python
cur.execute("""
    INSERT INTO companies_knowledgehub
        (id, name, category, sub_category, source, created_at)
    VALUES (%s, %s, %s, %s, %s, NOW())
    ON CONFLICT (id) DO UPDATE SET
        category = EXCLUDED.category,
        sub_category = EXCLUDED.sub_category,
        updated_at = NOW()
""", (id, name, category, sub_category, source))
```

---

## Adding Columns Safely

```sql
-- Safe: non-blocking on PostgreSQL 11+
ALTER TABLE companies_knowledgehub
    ADD COLUMN IF NOT EXISTS sub_category VARCHAR(100),
    ADD COLUMN IF NOT EXISTS parent_id VARCHAR(36);

-- Then populate in batches (see batch update pattern above)
-- Then add index if needed
CREATE INDEX CONCURRENTLY idx_companies_category 
    ON companies_knowledgehub(category) 
    WHERE category IS NOT NULL;
```

`CREATE INDEX CONCURRENTLY` — doesn't lock the table.

---

## Key Tables & Schemas

### contacts_knowledgehub (14.6M rows)
```sql
id, name, phone, email, address, pincode, state, district,
source,           -- voter_roll_ocr, jubilee_hills_members_csv, jci_banjara, electoral_roll
source_document,
statutory_ids,    -- JSONB: {voter_id, pan, aadhaar, din}
memberships,      -- via PersonCompany junction
created_at, updated_at
```

**Sources breakdown:**
- `voter_roll_ocr`: 14.6M (Telangana voter rolls)
- `jubilee_hills_members_csv`: 3,092
- `jci_banjara`: 71
- `electoral_roll`: 612

### companies_knowledgehub (11.3M rows)
```sql
id, name, brand_name, type,         -- legal entity type (pvt_ltd, llp, trust, etc.)
category,                            -- apex_network, company, government, ngo, etc.
sub_category,                        -- premium_club, service_club, ceo_network, etc.
parent_id,                           -- self-reference for branches
city, state, pincode,
nic_code, gstin, cin,
created_at, updated_at
```

### PersonCompany (junction table)
```sql
id, person_id, company_id,
role,           -- member, director, founder, ceo, partner, employee
membership_id, designation, department, chapter,
join_date, exit_date,
is_active, is_primary,
tier,           -- founding_member, life_member, annual_member, honorary, patron
status, metadata, source, source_document,
UNIQUE(person_id, company_id, role)
```

### intelligence_signals
```sql
entity_id, entity_type,   -- "contact" or "company"
signal_type,               -- hni_score, network_centrality, etc.
value,                     -- 0-100
confidence,                -- 0-1
evidence JSONB,
metadata JSONB,
created_at, updated_at,
UNIQUE(entity_id, entity_type, signal_type)
```

---

## Diagnosing Locks

```sql
-- See what's blocking
SELECT pid, state, wait_event_type, wait_event, query_start, 
       left(query, 80) as query
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY query_start;

-- Kill a specific PID
SELECT pg_cancel_backend(106184);
-- If cancel doesn't work:
SELECT pg_terminate_backend(106184);

-- Find idle-in-transaction connections (the dangerous ones)
SELECT pid, state, query_start, left(query, 60)
FROM pg_stat_activity
WHERE state = 'idle in transaction'
  AND query_start < NOW() - INTERVAL '5 minutes';
```

---

## Query Dict Helper

```python
def query_dict(conn, sql, params=None):
    cur = conn.cursor()
    cur.execute(sql, params or ())
    cols = [d.description for d in cur.description]
    return [dict(zip(cols, row)) for row in cur.fetchall()]
```

---

## Bulk Load from CSV/Parquet

```python
import pandas as pd
import psycopg2
from psycopg2.extras import execute_values

df = pd.read_parquet('/mnt/pi1data/msme_telangana.parquet')

conn = psycopg2.connect(CLUSTER_DB)
conn.autocommit = True
cur = conn.cursor()

records = [tuple(row) for _, row in df.iterrows()]
execute_values(cur, """
    INSERT INTO msme_records (name, gstin, address, pincode, ...)
    VALUES %s
    ON CONFLICT (gstin) DO UPDATE SET
        name = EXCLUDED.name,
        updated_at = NOW()
""", records, page_size=1000)
```

---

## Migration: Local → Cluster

```bash
# Stream — never stage to disk
pg_dump -h localhost -U postgres -t table_name knowledgehub | \
    psql postgresql://postgres:postgres@10.10.4.150:5432/datahub

# For large tables, use parallel dump
pg_dump -h localhost -U postgres -Fd -j 4 -t contacts_knowledgehub \
    knowledgehub -f /tmp/contacts_dump/
pg_restore -h 10.10.4.150 -U postgres -d datahub -j 4 /tmp/contacts_dump/
```

---

## Related Skills

- **data-scraping**: Upsert patterns for scraped data
- **iqedge-intelligence**: intelligence_signals table operations
- **apex-network**: PersonCompany and companies_knowledgehub patterns
