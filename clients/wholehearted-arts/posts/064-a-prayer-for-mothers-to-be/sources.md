# Sources: "Mother" (Studio Collection)

1. **clients/wholehearted-arts/painting-catalog.json** — "Mother" entry,
   `collections.studio.unused`.
   Generated from the live Squarespace Commerce API.
   Used for: medium (mixed media — fabric and acrylic), size (10"/8"),
   frame (none), collection (Studio), price ($75.00 USD), SKU
   (SQ0742612), stock (1 in stock), description ("Psalm 139 as a prayer
   for all mothers to be"), primary_image_url.

2. **WebSearch** — query: `Psalm 139:13-16 "knit me together" "mother's
   womb" verse text NIV`, run 2026-12-11.
   Used for: corroborating Psalm 139:13-14 wording across NIV/ESV-style
   phrasing — "you knit me together in my mother's womb" (v.13) and "I
   praise you, for I am fearfully and wonderfully made" (v.14). Direct
   fetch of biblegateway.com, biblehub.com, and esv.org is blocked by
   this sandbox's egress proxy; WebSearch result snippets were used
   instead, consistent with this run's instructions. The verse is
   framed in both drafts as the writer's own reflection tying the
   painting's title to the psalm — not claimed as a quoted artist
   statement from Agata.

3. **clients/wholehearted-arts/posts/010-prayerful-mother-psalm-139/
   research.md** — referenced only to verify this post's angle (mother's
   own formation) does not duplicate post 010's angle (pregnancy/waiting
   for a child). No text from 010 is reused.

## Not used / not available this run

- Direct fetch of the live product page
  (wholeheartedarts.com/studio-collection-agata-christian-art/p/
  tpmvm36z51tzkpij0co79tn0hx9ogv) — tested once via WebFetch, 2026-12-11,
  failed with `ENOTFOUND` (sandbox egress block). Not retried, per this
  run's instructions. All product facts above come from the catalog
  snapshot instead.
