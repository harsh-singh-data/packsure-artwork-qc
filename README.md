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
- Lifted auto-passes **9,080 to 9,702** (**95.5%** agree with old pipeline, 4,780 of 5,003) via **3x price-tag zoom** and yellow-tag colour detection; scaled to **~6,000 photos/day** batches (OCR settles ~40%, rest queued to free vision AI)
- Built a **₹0 vision-AI reader** for promo shelf photos that falls back across **5 free models on 3 providers** (Gemini, Groq, OpenRouter; **8 Gemini keys**) and waits for each quota reset; on a **200-photo answer key** it read the shelf price right on **142 of 145** tags and got **97%** of price verdicts right; added a per-person **morning report** (906 photos/day in **14 s**) that also flags blank-frame uploads and re-used photos
- Flagged **354 likely non-compliant shelf tags** across **2 SKUs** by matching OCR prices to the promo offer list
- Traced unreadable tags to the field app saving every photo at **750x1000** (no hi-res copy exists), pointing to the fix: a **tag close-up photo** in the form
- Benchmarked **9 readers** (OCR, Gemini Flash/Flash-Lite, Muse Ember, Qwen2.5-VL 3B/7B, Qwen3-VL 8B, Gemma 3, Dheer's pipeline) on one **200-photo answer key**: Gemini **97%**, best open model **88%**, OCR **64%**, old pipeline **42%**; ran open models on a **30 h/week free Kaggle GPU** with per-model runs, time caps and a speed guard
- Automated the daily feed from **Bizom report 8915** for **9 MT chains**: **1,610 photos / 204 forms** pulled in **3 min** with no failures; designed a **cost-aware waterfall** (OCR -> Gemini -> free backup -> self-hosted open model) that sends the hardest photos to the best reader and keeps GPU use to the leftover only
<!--/AUTO-->

## Second project: promo shelf-price OCR (in progress)
**Problem.** Merchandisers photograph promo shelf tags in modern-trade stores to prove the offer price is live. 27,700 photos a month were too many to check by hand, and the earlier OCR pipeline could only decide about 22% of them.

```mermaid
flowchart LR
  F[Field photos<br/>750x1000] --> O[OCR pass]
  O --> G{9-stage funnel<br/>brand, SKU, tag, price}
  G -- unreadable tag --> Z[Find tag + 3x zoom<br/>re-OCR]
  Z --> G
  G -- still unsure --> V[Vision AI reader<br/>5 free models, fallback]
  G & V --> R[Pass / non-compliant / undecided<br/>per store and SKU]
  R --> K[(200-photo hand-labelled<br/>answer key)]
```

**Status.** Zoom and vision-AI passes are running. Auto-passes are at 9,620 so far, and 354 tags look non-compliant. A 200-photo hand-labelled answer key will give the true accuracy. The biggest remaining limit is the input itself: the field app saves photos at 750x1000, so the fix is a close-up photo of the tag.

**Choices.** Funnel stages stop at the first failure, so every rejected photo has one clear reason. Cached OCR lets each change be re-scored in minutes. Free model quotas rotate across keys and wait for each reset, so it runs at Rs 0.

## Engineering choices (PackSure)
- **Test with planted defects.** The mutation harness edits real artworks (erase, swap, shift) and fails the build if PackSure misses them.
- **Match detail before comparing.** Vendor proofs are often lower resolution; comparing raw pixels flags noise, so the master is degraded to the proof's level first.
- **Memory per zone.** Masks are kept to each zone's bounding box so very large shipper cases fit on an ordinary laptop.
