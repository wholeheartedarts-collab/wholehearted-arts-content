# Sources: "Quiet Company" (post 073)

1. **Painting facts (title, medium, size, price, stock, SKU, description)**
   Source: `clients/wholehearted-arts/painting-catalog.json`, Studio
   Collection entry "Quiet Company," SKU SQ7818379.
   Generated from the live Squarespace Commerce API. Snapshot
   `modified_on`: 2026-08-29T08:45:27.159Z.

2. **Psalm 23:1-3 (ESV wording)**
   Verified via WebSearch result snippets summarizing:
   - esv.org — https://www.esv.org/verses/Psalm+23:1–3/
   - Blue Letter Bible (ESV) — https://www.blueletterbible.org/esv/psa/23
   - Bible.com (ESV) — https://bible.com/am/bible/59/PSA.23.1-3.ESV
   - BibleHub (ESV) — https://biblehub.com/esv2/psalms/23.htm
   Direct fetch of esv.org / biblegateway.com / biblehub.com is blocked by
   this sandbox's egress policy; WebSearch snippets were used instead per
   run instructions, and the wording was cross-checked across all four
   sources above before use.

3. **Egress test**
   One WebFetch attempt at the painting's live product page
   (wholeheartedarts.com) — failed with DNS resolution error (ENOTFOUND),
   consistent with every run since post 063. Not retried. No product-page
   content beyond the catalog JSON was available for this run.
