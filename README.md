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

## Results
- Cut barcode misreads **174/180 → 180/180** by **voting across 5 scales** on each scan
- Caught **95% of erased** and **92% of swapped** characters with per-character print matching
- Checked **408 packaging codes** against the ERP's EAN master, flagging **10 mismatches**
- Cut false change areas on half-resolution vendor proofs **164 → 0** across 6 artworks by softening the master to the proof's level of detail before comparing
- v1.2.5: vendor-code and proof-only text detection caught **11 of 12 planted changes** on a real label (the 12th flagged as low), and large-carton check memory dropped **14+ GB → 7.7 GB**
- Every release is guarded by a **185-test suite** and a **mutation-test harness** on real artworks

## Engineering choices
- **Test with planted defects.** The mutation harness edits real artworks (erase, swap, shift) and fails the build if PackSure misses them.
- **Match detail before comparing.** Vendor proofs are often lower resolution; comparing raw pixels flags noise, so the master is degraded to the proof's level first.
- **Memory per zone.** Masks are kept to each zone's bounding box so very large shipper cases fit on an ordinary laptop.
