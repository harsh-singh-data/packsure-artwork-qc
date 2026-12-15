# PackSure – computer-vision QC for packaging artwork

> Case study. PackSure is the QC team's desktop app at Sundrop Brands; the code and artworks belong to the company, so this repo covers the design and the results.

**Role:** owner, shipping v1.2.2 – v1.2.5 · **Stack:** Python, OpenCV, OCR, zxing

## The problem
Every printed pack (labels, cartons, shipper cases) must match the approved master artwork. One wrong character in an ingredient list, a wrong barcode or a missing vendor code means a recall or a scrapped print run. Checking by eye is slow and misses small changes.

## How it works
```mermaid
flowchart LR
  M[Approved master] --> AL[Align + match<br/>resolution]
  P[Vendor proof<br/>PDF / image] --> AL
  AL --> Z[Zone detection]
  Z --> CH[Change detection<br/>per zone]
  Z --> OCR[Per-character<br/>print matching]
  Z --> BC[Barcode decode<br/>5-scale vote]
  BC --> EAN[(EAN master check)]
  CH & OCR & EAN --> R[Report:<br/>changes highlighted]
```

<!--AUTO-->
## All results
- Owned **PackSure**, the QC team's **artwork-vs-proof** desktop app (OCR, barcode, zoning), shipping **v1.2.2-1.2.5**
- Cut barcode misreads **174/180 to 180/180** by **voting across 5 scales** on each scan
- Caught **95% of erased** and **92% of swapped** characters by **per-character print matching**
- Checked **408 packaging codes** against the Oracle EAN master, flagging **10 mismatches**, by decoding artworks
- Guarded every release with a **185-test suite** and a **mutation-test harness** on real Oracle artworks
- Cut false change areas on half-resolution vendor proofs **164 to 0** across **6 artworks** by softening the master to the proof's detail before comparing
- Shipped vendor-code and proof-only text detection, catching **11 of 12 planted changes** on a real label (12th flagged low), and cut large-CFC check memory **14+ GB to 7.7 GB** by keeping zone masks to their own box
- Price-checked **27,700 promo photos** from **888 Reliance Smart stores** with a **9-stage OCR funnel**
- Lifted auto-passes **9,080 to 9,620** (**95%** agree with old pipeline) via **3x price-tag zoom**
- Built a **₹0 vision-AI reader** for promo shelf photos that falls back across **5 free models on 3 providers** (Gemini, Groq, OpenRouter; **8 Gemini keys**) and waits for each quota reset, scored against a **200-photo answer key**
<!--/AUTO-->

## Engineering choices
- **Test with planted defects.** The mutation harness edits real artworks (erase, swap, shift) and fails the build if PackSure misses them.
- **Match detail before comparing.** Vendor proofs are often lower resolution; comparing raw pixels flags noise, so the master is degraded to the proof's level first.
- **Memory per zone.** Masks are kept to each zone's bounding box so very large shipper cases fit on an ordinary laptop.
