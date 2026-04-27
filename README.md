# IQE_Marcom — Pi-Ventures AI Agent Skills

Agent skills for IQEdge.ai, KnowledgeHub.ai, CuriousHat.ai, TheCredit, TheEquinox, and the data infrastructure stack.

Works with Claude Code, Cursor, Windsurf, and any agent supporting the Agent Skills spec.

## Skills

| Skill | Triggers |
|-------|---------|
| [platforms-context](skills/platforms-context/) | Foundation — read by all other skills. Platform ports, DB connections, cluster topology |
| [data-scraping](skills/data-scraping/) | JustDial, GBP, EPFO, MCA, GST, Udyam, any Indian portal scraper |
| [iqedge-intelligence](skills/iqedge-intelligence/) | HNI scoring, network intel, signals engine, Knowledge Intelligence RAG |
| [apex-network](skills/apex-network/) | Club memberships, premium networks, PersonCompany, HNI mapping |
| [ray-cluster](skills/ray-cluster/) | Ray cluster ops, SSH, node health, distributed job submission |
| [db-operations](skills/db-operations/) | PostgreSQL upserts, batch updates, schema migrations, lock diagnosis |
| [nextjs-platform](skills/nextjs-platform/) | Next.js App Router, Prisma, pm2 deploy, Cloudflare tunnel |
| [ocr-pipeline](skills/ocr-pipeline/) | IQEdge OCR, PDF processing, Tesseract, captcha handling, books pipeline |
| [contact-enrichment](skills/contact-enrichment/) | GST/MCA/EPFO cross-reference, dedup, pincode fill, entity resolution |

## How Skills Work Together

```
platforms-context (foundation — all skills read this first)
        │
        ├── data-scraping → db-operations → contact-enrichment
        │                                        │
        ├── ocr-pipeline ──────────────────────▶ iqedge-intelligence
        │                                        │
        ├── apex-network ──────────────────────▶ iqedge-intelligence
        │                                        │
        ├── ray-cluster (distributes all of the above)
        │
        └── nextjs-platform (surfaces intelligence on the web)
```

## Installation

```bash
npx skills install pi-ventures/IQE_Marcom
```

Or clone directly:
```bash
git clone https://github.com/pi-ventures/IQE_Marcom
```
