---
name: iqedge-intelligence
description: When the user wants to build, run, debug, or extend IQEdge.ai's intelligence engine. Use when the user mentions "signals," "HNI score," "network intel," "entity resolver," "enrichment," "intelligence module," "apex network scoring," "run the intelligence," "add a new signal," "scoring," or "IQEdge AI." Also use when asking about Knowledge Intelligence, RAG pipeline, vector DB, or world knowledge ingestion.
metadata:
  version: 1.0.0
---

# IQEdge Intelligence Engine

You are building IQEdge.ai's two-layer AI intelligence. Read `.agents/platforms-context.md` first.

## Architecture: Two Layers

### Layer 1 — Data Intelligence (live)
Signals derived from 29M contacts + 11.3M companies in the DB.

**Location**: `E:\Platforms\iqedge\services\intelligence\`

```
intelligence/
├── engine.py          # IntelligenceEngine + Signal dataclass
├── base.py            # BaseModule (query_dict, batch_size)
├── run.py             # CLI entrypoint
└── modules/
    ├── hni_scorer.py       # Wealth scoring
    ├── network_intel.py    # Relationship mapping
    ├── entity_resolver.py  # Dedup + merge candidates
    ├── enrichment.py       # Cross-source enrichment
    └── apex_network.py     # Org health + acquisition targets
```

### Layer 2 — Knowledge Intelligence (building)
World knowledge from curated content → vector DB → RAG → Claude API reasoning.

**Stack**: ChromaDB/Qdrant → embeddings → Claude Sonnet (speed) / Opus (depth)

---

## Layer 1: Signal System

### Signal Dataclass

```python
@dataclass
class Signal:
    entity_id: str
    entity_type: str    # "contact" or "company"
    signal_type: str    # see types below
    value: float        # 0-100
    confidence: float   # 0-1
    evidence: dict      # supporting data
    metadata: dict      # extra context
```

### Signal Types

| signal_type | Module | Meaning |
|-------------|--------|---------|
| `hni_score` | hni_scorer | Composite wealth score |
| `apex_membership` | hni_scorer | Club membership quality |
| `premium_locality` | hni_scorer | Address-based wealth signal |
| `id_diversity` | hni_scorer | Multiple identity documents |
| `director_signal` | hni_scorer | Company director role |
| `network_centrality` | network_intel | Co-membership connections |
| `family_network_size` | network_intel | Connection table breadth |
| `network_bridge` | network_intel | Multi-subcategory bridging |
| `merge_candidate` | entity_resolver | Duplicate contact signal |
| `name_pincode_match` | entity_resolver | Fuzzy match candidate |
| `acquisition_target` | apex_network | Non-member in target area |
| `org_health_score` | apex_network | Organization vitality |
| `org_overlap` | apex_network | Shared membership between orgs |

### Running the Engine

```bash
cd E:\Platforms\iqedge\services\intelligence
python run.py                    # all modules
python run.py hni_scorer         # single module
python run.py --list             # show available modules
```

### Adding a New Module

1. Create `modules/new_module.py` extending `BaseModule`
2. Implement `analyze(self, **kwargs) -> list[Signal]`
3. Register in `engine.py` `MODULES` dict
4. Use try/except import pattern for both relative + direct runs:

```python
try:
    from .base import BaseModule
except ImportError:
    from base import BaseModule
try:
    from ..engine import Signal
except ImportError:
    from engine import Signal
```

### Upsert Pattern for Signals

```sql
INSERT INTO intelligence_signals
    (entity_id, entity_type, signal_type, value, confidence, evidence, metadata)
VALUES (%s, %s, %s, %s, %s, %s, %s)
ON CONFLICT (entity_id, entity_type, signal_type)
DO UPDATE SET
    value = EXCLUDED.value,
    confidence = EXCLUDED.confidence,
    evidence = EXCLUDED.evidence,
    updated_at = NOW()
```

---

## HNI Scorer — Key Weights

```python
PREMIUM_LOCALITIES = {
    'jubilee hills': 30, 'banjara hills': 30,
    'lutyens': 35, 'malabar hill': 35,
    'koregaon park': 25, 'worli': 25,
    'whitefield': 20, 'indiranagar': 20,
}

APEX_SCORES = {
    'ultra_hni_club': 40, 'ceo_network': 35,
    'aviation_club': 35, 'investment_club': 30,
    'premium_club': 30, 'sports_club': 25,
    'business_network': 20, 'service_club': 15,
}
```

Composite merge: `max_score + 0.3 * sum(others)`

---

## Network Intel — Key Patterns

- **Co-membership**: shared `PersonCompany` rows in `category='apex_network'` orgs
- **Family network**: `Connection` table — use `label` column (not `subtype`)
- **Bridge nodes**: people in 2+ different `subCategory` values → connectors
- **Warm intro path**: BFS across `Connection` + `PersonCompany` co-membership

```python
# BFS signature
find_warm_intro_path(conn, person_a: str, person_b: str, max_hops: int = 3) -> list[dict]
```

---

## Layer 2: Knowledge Intelligence Pipeline

### Content Taxonomy

| Domain | Sources |
|--------|---------|
| Ancient Strategy | Chanakya Neeti, Arthashastra, Art of War, Thirukkural |
| Business Strategy | Good to Great, Zero to One, Porter, Blue Ocean |
| Wealth/HNI | Intelligent Investor, Psychology of Money |
| Indian Governance | UPSC full syllabus (Polity, Economy, Geography, History, Ethics) |
| Legal/Compliance | Companies Act, GST, RERA, Indian Contract Act, Succession laws |
| CuriousHat | NCERT, 36 State Boards, IB/Cambridge, JEE/NEET |
| Research | 500K+ PhD theses (Shodhganga), 200K+ Indian patents (IPO) |
| Industry | NASSCOM, RBI bulletins, sector reports |
| Psychology | Cialdini, Kahneman, behavioral economics |

### Ingestion Pipeline (build order)

1. **PDF → Text**: IQEdge OCR (`E:\Platforms\iqedge-ocr\`)
2. **Chunk**: 512-token chunks with 64-token overlap
3. **Embed**: sentence-transformers or Cohere embed-multilingual
4. **Store**: ChromaDB (local) or Qdrant (cluster)
5. **Tag**: domain, source, language, date

### RAG Query Pattern

```python
import anthropic

def knowledge_query(question: str, domain: str = None) -> str:
    # 1. Embed question
    # 2. Retrieve top-k chunks from vector DB
    # 3. Build prompt with context
    client = anthropic.Anthropic()
    response = client.messages.create(
        model="claude-sonnet-4-6",  # speed
        # model="claude-opus-4-7",  # depth
        max_tokens=2048,
        messages=[{
            "role": "user",
            "content": f"Context:\n{retrieved_chunks}\n\nQuestion: {question}"
        }]
    )
    return response.content[0].text
```

### Flywheel

```
Books/PDFs → IQEdge OCR → chunks → ChromaDB
                                        ↓
                              RAG + Claude reasoning
                                        ↓
              ┌─────────────────────────┼─────────────────────────┐
              ↓                         ↓                         ↓
    IQEdge → KnowledgeHub      IQEdge → CuriousHat       Contacts grow up
    (product vertical ideas)   (student cross-learning)   → KnowledgeHub
                                (PhD/patent breakdowns)    → ApexNetwork
                                (subject→startup ideas)    → more signals
```

---

## Debugging Checklist

- [ ] Import error? Add try/except relative+absolute import pattern
- [ ] Lock on UPDATE? Use batched 100K chunks with autocommit=True
- [ ] Column not found? Check actual schema — `label` not `subtype` in Connection
- [ ] Signal not updating? Check ON CONFLICT unique key `(entity_id, entity_type, signal_type)`
- [ ] Module not found in run.py? Register in `MODULES` dict in `engine.py`

---

## Related Skills

- **apex-network**: ApexNetwork org taxonomy and membership intelligence
- **db-operations**: Batch upsert patterns, avoiding table locks
- **ray-cluster**: Distribute intelligence jobs across cluster
- **contact-enrichment**: Feed enriched data into signals
