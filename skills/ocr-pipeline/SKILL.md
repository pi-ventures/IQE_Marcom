---
name: ocr-pipeline
description: When the user wants to OCR PDFs, process scanned documents, extract text from images, or run the IQEdge OCR engine. Use when the user mentions "OCR," "PDF to text," "scanned document," "voter roll," "extract text," "Tesseract," "blank EPICs," "corrupt PDFs," "re-OCR," "captcha," "IQEdge OCR," or "process PDFs."
metadata:
  version: 1.0.0
---

# OCR Pipeline — IQEdge OCR Engine

You are operating the IQEdge.ai OCR system. Read `.agents/platforms-context.md` first.

## IQEdge OCR Engine

**Location**: `E:\Platforms\iqedge-ocr\`  
**GitHub**: `pi-ventures/iqedge-ai-ocr` (private)  
**Capabilities**: 63 languages, table detection, multi-pass self-correction, base64 image input

---

## Tesseract Setup (always required)

```python
import pytesseract
pytesseract.pytesseract.tesseract_cmd = r"C:\Users\CHIST\AppData\Local\Programs\Tesseract-OCR\tesseract.exe"
# Tesseract is NOT in system PATH — this line is mandatory in every script
```

---

## Telangana Voter Roll Pipeline

**Status**: 14.6M contacts OCR'd, stored in `contacts_knowledgehub`  
**Pending**: 27% blank EPICs need re-OCR at higher DPI  
**Corrupt PDFs**: 2,343 files (mostly DIST_14 Rangareddy) need re-download

### Re-OCR Blank EPICs

```python
# Higher DPI approach for stubborn EPICs
from pdf2image import convert_from_path
import pytesseract

def reocr_pdf(pdf_path, dpi=400):  # up from default 200
    images = convert_from_path(pdf_path, dpi=dpi)
    texts = []
    for img in images:
        # Pre-process: enhance contrast
        from PIL import ImageEnhance
        img = ImageEnhance.Contrast(img).enhance(2.0)
        text = pytesseract.image_to_string(img, lang='tel+eng')
        texts.append(text)
    return '\n'.join(texts)
```

### Captcha OCR

**Gradient subtraction method (EPFO)**:
```python
import numpy as np
from PIL import Image

def extract_captcha_gradient(img1_path, img2_path):
    """Load page twice, subtract pixel arrays to isolate captcha."""
    arr1 = np.array(Image.open(img1_path).convert('L'))
    arr2 = np.array(Image.open(img2_path).convert('L'))
    diff = np.abs(arr1.astype(int) - arr2.astype(int))
    diff = (diff / diff.max() * 255).astype(np.uint8)
    return Image.fromarray(diff)
```

**For IQEdge OCR captcha**:
```python
import base64, requests

def ocr_captcha_iqedge(img_path):
    with open(img_path, 'rb') as f:
        b64 = base64.b64encode(f.read()).decode()
    # Pass to IQEdge OCR endpoint
    resp = requests.post('http://localhost:3006/api/ocr', 
                         json={'image': b64, 'type': 'captcha'})
    return resp.json()['text']
```

---

## PDF Processing at Scale

### Batch PDF OCR with Ray

```python
import ray
from pathlib import Path

ray.init(address='ray://10.10.1.213:10001')

@ray.remote
def process_pdf_batch(pdf_paths):
    import pytesseract
    pytesseract.pytesseract.tesseract_cmd = r"C:\Users\CHIST\AppData\Local\Programs\Tesseract-OCR\tesseract.exe"
    from pdf2image import convert_from_path
    
    results = []
    for path in pdf_paths:
        try:
            images = convert_from_path(path, dpi=300)
            text = ' '.join(pytesseract.image_to_string(img, lang='tel+eng') 
                           for img in images)
            results.append({'path': str(path), 'text': text, 'status': 'ok'})
        except Exception as e:
            results.append({'path': str(path), 'error': str(e), 'status': 'failed'})
    return results

# Find all PDFs needing processing
pdfs = list(Path('Z:/telangana/pdfs').glob('*.pdf'))
batch_size = 50
batches = [pdfs[i:i+batch_size] for i in range(0, len(pdfs), batch_size)]
futures = [process_pdf_batch.remote([str(p) for p in b]) for b in batches]
all_results = []
for res in ray.get(futures):
    all_results.extend(res)
```

---

## Books Pipeline (1M books)

**Sources**: NDSL, IIT repositories  
**Target**: EPUB + extracted images  
**Hardware**: 2×RTX4090 for GPU-accelerated OCR  
**Timeline**: 12 months  
**Storage**: PI1 20TB NFS (`/mnt/pi1data/books/`)

**Flow**:
```
PDF download → IQEdge OCR → EPUB + images → ChromaDB chunks → vector embeddings
```

**Calibre-Web**: Reader interface for processed books

---

## Output Storage

- Extracted text → `datahub` PostgreSQL (upsert by source_document + page)
- PDFs → `Z:\` NFS (`/mnt/pi1data`) — never local drives
- Progress state → local JSON progress file

---

## Quality Checks

```python
def check_ocr_quality(text: str) -> dict:
    word_count = len(text.split())
    telugu_chars = sum(1 for c in text if '\u0C00' <= c <= '\u0C7F')
    return {
        'word_count': word_count,
        'is_blank': word_count < 10,
        'has_telugu': telugu_chars > 0,
        'quality': 'good' if word_count > 50 else 'poor'
    }
```

---

## Related Skills

- **data-scraping**: Download PDFs from government portals
- **ray-cluster**: Distribute OCR across 5 nodes
- **db-operations**: Store extracted text with upsert
- **iqedge-intelligence**: Feed OCR output into knowledge intelligence pipeline
