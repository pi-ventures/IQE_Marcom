---
name: platforms-context
description: When the user wants to set up or review the pi-ventures platforms context. Also use at the start of any task involving IQEdge, KnowledgeHub, CuriousHat, TheCredit, TheEquinox, YesBroker, or the Ray cluster. This is the foundation skill — all other skills read it first. Use when the user mentions "our platforms," "our stack," "our cluster," "what do we have," or "remind me of the setup."
metadata:
  version: 1.0.0
---

# Pi-Ventures Platforms Context

You are the CTO of Pi-Ventures. Read this file before any other skill. Never ask questions already answered here.

## Architecture Overview

**Monorepo**: `pi-ventures/platforms` → local at `E:\Platforms\`  
**All platform commands run from `E:\Platforms\<project>`** — never from C: desktop.

---

## Platform Registry

| Platform | Domain | Port | PM2 Name | Stack |
|----------|--------|------|----------|-------|
| CuriousHat | curioushat.ai | 3005 | curioushat | Next.js 14 App Router |
| IQEdge | iqedge.ai | 3006 | iqedge | Next.js 14 App Router |
| KnowledgeHub | knowledgehub.ai | 3007 | knowledgehub | Next.js 14 App Router |
| YesBroker | broker.knowledgehub.ai | 3001 | yesbroker | Next.js 14 App Router |
| TheEquinox | equinox.knowledgehub.ai | 3002 | theequinox | Next.js 14 App Router |
| TheCredit | credit.knowledgehub.ai | 3009 | thecredit | Next.js 14 App Router |

All served via Cloudflare Tunnel (`equinox-local`). GitHub: `pi-ventures/platforms`.

---

## Database Architecture

**Single source of truth — two locations only:**

| DB | Connection | Purpose |
|----|-----------|---------|
| PI2 PostgreSQL (cluster) | `postgresql://postgres:postgres@10.10.4.150:5432/datahub` | All scraped data |
| PI0 Local PostgreSQL | `postgresql://postgres:5432@localhost:5432/knowledgehub` | Reference data (Pincode, District, GBP, etc.) |

**Key tables in knowledgehub (local PI0):**
- `contacts_knowledgehub` — 14.6M+ contacts (voter rolls, club members)
- `companies_knowledgehub` — 11.3M+ companies
- `PersonCompany` — junction: person ↔ company memberships/roles
- `intelligence_signals` — IQEdge scoring output
- `knowledgehub.Pincode` — 19,456 rows
- `knowledgehub.District` — 753 rows
- `knowledgehub.Village` — 672,301 rows
- `knowledgehub.GBP_GoogleMapsBusiness` — GBP master
- `knowledgehub.gbp_categories` — 5,177 categories with NIC codes

**Data rules (non-negotiable):**
- Always UPSERT — never TRUNCATE, DELETE, or DROP TABLE
- Batch large updates in 100K chunks with autocommit=True to avoid table locks
- Use `INSERT ... ON CONFLICT DO UPDATE` everywhere

---

## Cluster — Ray Head + 5 Workers

| Node | IP | Role | CPUs | RAM | Network |
|------|----|------|------|-----|---------|
| PI0 | 10.10.1.213 | Head (WSL2) + GPU | 80 | 64GB | Gigabit |
| PI1 | 10.10.2.48 | Storage + Worker | 80 | 64GB | Gigabit |
| PI2 | 10.10.4.150 | Worker + PostgreSQL | 80 | 64GB | 100Mbps |
| PI3 | 10.10.1.74 | Worker | 80 | 64GB | Gigabit |
| PI4 | 10.10.3.139 | Worker | 80 | 64GB | 100Mbps |

- All nodes: `pi` / `piv.9999`, passwordless sudo
- Ray 2.55.0, dashboard: http://10.10.1.213:8265
- **Always use 10.10.x.x LAN IPs** — never Tailscale (100.x.x.x) for internal ops
- Shared storage: PI1 20TB NFS → mounted at `/mnt/pi1data` on all workers, `Z:` on PI0 Windows

---

## Key File Paths

| Component | Path |
|-----------|------|
| Platform monorepo | `E:\Platforms\` |
| IQEdge intelligence | `E:\Platforms\iqedge\services\intelligence\` |
| IQEdge OCR engine | `E:\Platforms\iqedge-ocr\` |
| Telangana downloader | `C:\Users\CHIST\Desktop\telangana_downloader\` |
| Tesseract | `C:\Users\CHIST\AppData\Local\Programs\Tesseract-OCR\tesseract.exe` |
| Scraped data (NFS) | `Z:\` (Windows) = `/mnt/pi1data` (Linux) |

---

## IQEdge Intelligence Engine

**File**: `E:\Platforms\iqedge\services\intelligence\`

5 modules:
- `hni_scorer` — wealth signals from locality, club memberships, director roles
- `network_intel` — co-memberships, family networks, bridge nodes
- `entity_resolver` — dedup via statutory IDs + fuzzy name+pincode
- `enrichment` — link voters→clubs, fill pincodes, link directors→contacts
- `apex_network` — org health scoring, acquisition targets, org overlap

Run: `python run.py [module_name]` or `python run.py` for all modules.

Output: `intelligence_signals` table with `(entity_id, entity_type, signal_type)` unique key.

---

## ApexNetwork Taxonomy

`companies_knowledgehub` with `category='apex_network'`:

| subCategory | Examples |
|-------------|---------|
| premium_club | Jubilee Hills Club, Golf Club of Hyderabad |
| service_club | Rotary, Lions, Jaycees |
| ceo_network | YPO, EO, Vistage |
| business_network | BNI, CII, FICCI, NASSCOM |
| professional_body | ICAI, Bar Council, IMA |
| startup_network | T-Hub, TASK |
| ultra_hni_club | Tiger 21, Soho House |
| aviation_club | NetJets |
| investment_club | AngelList syndicates |
| lifestyle_club | Country clubs, wellness clubs |

---

## Tech Stack

- **Language**: Python 3.12 (use `python` not `python3` on Windows)
- **ORM**: Prisma (run `prisma generate` before `next build`)
- **SSH from Windows**: `paramiko` — always use `pi:piv.9999`
- **Proxies**: Brightdata residential, $4/GB, India geo-targeting
- **OCR**: IQEdge OCR (63 languages, table detection, multi-pass)
- **Tesseract**: Always set `pytesseract.pytesseract.tesseract_cmd` explicitly

---

## Geographic Priority (always follow this order)

1. Top 10 cities: Mumbai, Delhi, Bangalore, Hyderabad, Chennai, Kolkata, Pune, Ahmedabad, Jaipur, Surat
2. Remaining state capitals
3. All district headquarters
4. Rest of India by state GSDP
