---
name: apex-network
description: When the user wants to add clubs, networks, or memberships to the system, map premium network members, find HNI connections, add new organizations, or work with ApexNetwork data. Use when the user mentions "club," "Rotary," "Lions," "BNI," "YPO," "Jubilee Hills Club," "member," "membership," "network," "ApexNetwork," "add org," "elite network," "premium club," or any named club or professional body.
metadata:
  version: 1.0.0
---

# ApexNetwork — Premium Club & Membership Intelligence

You are mapping India's elite network memberships. Read `.agents/platforms-context.md` first.

## Data Model

### Companies (clubs/networks)
```sql
-- companies_knowledgehub
category = 'apex_network'          -- umbrella for all clubs/networks
sub_category = '<see taxonomy>'    -- organizational purpose
type = '<see types>'               -- legal entity type
parent_id = '<id>'                 -- for branches (JCI Banjara → JCI parent)
brand_name = '<name>'              -- public name (Jubilee Hills Club)
```

### Memberships (PersonCompany junction)
```sql
person_id, company_id,
role = 'member'                    -- or director, founder, honorary
tier = 'life_member'               -- founding_member, annual_member, honorary, patron
is_active = true,
chapter = 'Banjara Hills',         -- branch/chapter name
source = 'jubilee_hills_members_csv'
```

---

## SubCategory Taxonomy

| subCategory | Description | Examples |
|-------------|-------------|---------|
| `premium_club` | Exclusive residential/social clubs | Jubilee Hills Club, Golf Club of Hyderabad |
| `service_club` | Community service networks | Rotary, Lions, Jaycees (JCI) |
| `ceo_network` | Executive peer groups | YPO, EO, Vistage, TiE |
| `business_network` | B2B referral/trade networks | BNI, CII, FICCI, NASSCOM |
| `professional_body` | Statutory professional bodies | ICAI, Bar Council, IMA, ICSI |
| `startup_network` | Startup ecosystem | T-Hub, TASK, Indian Angel Network |
| `ultra_hni_club` | Ultra high net worth exclusive | Tiger 21, Soho House |
| `aviation_club` | Private aviation | NetJets, Club One Air |
| `investment_club` | Angel/venture networks | AngelList syndicates, Mumbai Angels |
| `lifestyle_club` | Wellness, fitness, culture | Country clubs |
| `alumni_network` | Educational alumni | IIT Alumni, IIM Alumni |
| `sports_club` | Sports-based membership | Cricket clubs, Polo clubs |

---

## Legal Entity Types (`type` column)

| type | Global equivalent |
|------|------------------|
| `cooperative_society` | Cooperative (India), Ltd (UK) |
| `trust` | Foundation (US/EU), Waqf (Islamic) |
| `association` | 501c6 (US), Association Loi 1901 (FR) |
| `npo` | 501c3 (US), Charitable Trust |
| `private_limited` | LLC (US), GmbH (DE) |
| `llp` | LLP |
| `proprietorship` | Sole Trader |

---

## Seeding a New Organization

```python
import psycopg2, uuid

conn = psycopg2.connect(LOCAL_DB)
conn.autocommit = True
cur = conn.cursor()

cur.execute("""
    INSERT INTO companies_knowledgehub
        (id, name, brand_name, type, category, sub_category, city, state, source)
    VALUES (%s, %s, %s, %s, 'apex_network', %s, %s, %s, 'manual_seed')
    ON CONFLICT (id) DO UPDATE SET
        sub_category = EXCLUDED.sub_category,
        brand_name = EXCLUDED.brand_name,
        updated_at = NOW()
""", (str(uuid.uuid4()), 
      'Jubilee Hills Co-operative Housing Society',
      'Jubilee Hills Club',
      'cooperative_society',
      'premium_club',
      'Hyderabad', 'Telangana'))
```

### Adding a Branch (parent-child)

```python
# 1. Insert parent first
parent_id = str(uuid.uuid4())
cur.execute("""INSERT INTO companies_knowledgehub 
    (id, name, brand_name, type, category, sub_category, source)
    VALUES (%s, 'Junior Chamber International', 'JCI', 
            'npo', 'apex_network', 'service_club', 'manual_seed')
    ON CONFLICT (id) DO NOTHING""", (parent_id,))

# 2. Insert branch with parent_id
cur.execute("""INSERT INTO companies_knowledgehub 
    (id, name, brand_name, type, category, sub_category, parent_id, city, state, source)
    VALUES (%s, 'JCI Banjara Hills', 'JCI Banjara Hills',
            'npo', 'apex_network', 'service_club', %s, 
            'Hyderabad', 'Telangana', 'manual_seed')
    ON CONFLICT (id) DO NOTHING""", (str(uuid.uuid4()), parent_id))
```

---

## Linking Members to Organizations

```python
# Bulk migrate existing members from contacts to PersonCompany
cur.execute("""
    INSERT INTO "PersonCompany" 
        ("id", "personId", "companyId", "role", "isActive", "source")
    SELECT 
        gen_random_uuid()::text,
        c.id,
        '<company_id>',
        'member',
        true,
        'jubilee_hills_members_csv'
    FROM contacts_knowledgehub c
    WHERE c.source = 'jubilee_hills_members_csv'
    ON CONFLICT ("personId", "companyId", "role") DO NOTHING
""")
```

---

## Seeded Organizations (64 total)

**Premium clubs**: Jubilee Hills Club, Golf Club of Hyderabad  
**Service clubs**: Rotary (global), Lions (global), JCI (global) → JCI Banjara Hills (branch)  
**CEO networks**: YPO, EO (Entrepreneurs Organization), Vistage, TiE  
**Business networks**: BNI, CII, FICCI, ASSOCHAM, NASSCOM, PHD Chamber  
**Professional bodies**: ICAI, Bar Council of India, IMA, ICSI  
**Startup networks**: T-Hub, TASK, Indian Angel Network  
**Ultra HNI**: Tiger 21, Soho House  
**Aviation**: NetJets  
**Investment**: AngelList India syndicates  

---

## Intelligence Queries

### Who are the most connected people in ApexNetwork?
```sql
SELECT c.name, c.phone, count(pc.*) as membership_count,
       array_agg(co.brand_name) as clubs
FROM contacts_knowledgehub c
JOIN "PersonCompany" pc ON pc."personId" = c.id
JOIN companies_knowledgehub co ON co.id = pc."companyId"
WHERE co.category = 'apex_network' AND pc."isActive" = true
GROUP BY c.id, c.name, c.phone
ORDER BY membership_count DESC
LIMIT 50;
```

### Find acquisition targets (Jubilee Hills residents not in any club)
```sql
SELECT c.name, c.phone, c.address
FROM contacts_knowledgehub c
WHERE c.address ILIKE '%jubilee hills%'
  AND c.id NOT IN (
    SELECT DISTINCT pc."personId" 
    FROM "PersonCompany" pc
    JOIN companies_knowledgehub co ON co.id = pc."companyId"
    WHERE co.category = 'apex_network'
  )
LIMIT 1000;
```

### Bridge nodes (members of 2+ subcategories)
```sql
SELECT pc."personId", count(DISTINCT co.sub_category) as subcats,
       array_agg(DISTINCT co.sub_category) as categories
FROM "PersonCompany" pc
JOIN companies_knowledgehub co ON co.id = pc."companyId"
WHERE co.category = 'apex_network' AND pc."isActive" = true
GROUP BY pc."personId"
HAVING count(DISTINCT co.sub_category) >= 2
ORDER BY subcats DESC;
```

---

## Related Skills

- **iqedge-intelligence**: HNI scoring and network centrality signals
- **contact-enrichment**: Enrich club members with GST, MCA cross-refs
- **db-operations**: Batch upsert for large membership migrations
