# Content Package Review — Post 066 ("All the Love We Need")

Covers both platform variants (LinkedIn + Instagram) produced for this
topic. Facebook is not produced per CLAUDE.md's current-scope update
(Instagram cross-posts to the Facebook Page).

| Check | Verdict | Notes |
|---|---|---|
| Topic/audience/takeaway/tone/goal clear, matches brief | PASS | Art-collectors audience, faith/love pillar, clearly reflected in both drafts. |
| Every factual claim supported | PASS | Pulled from fact-check.md — no UNSUPPORTED claims in either draft. |
| Balanced treatment where topic has real risks | N/A | Not a topic with risks/drawbacks to weigh (art/faith reflection, not an AI-automation claim). |
| No fabricated facts, quotes, personal experiences, results | PASS | One earlier draft risk (unconfirmed personal anecdote) was caught and revised during drafting; see fact-check.md. |
| Client voice / avoid-list followed | PASS | No politics; no AI-slop phrasing in either draft; matches brand-voice.md's "Prefer" register. |
| Platform-native structure (LinkedIn) | PASS | Pulled from linkedin-review.md — all PASS. |
| Platform-native structure (Instagram) | PASS | Pulled from instagram-review.md — all PASS, hashtags at exactly 5 (cap). |
| Hook strength and readability | PASS | Both hooks stand alone and are grounded in research, not generic. |
| Image relevant, original, style-consistent, correctly sized | **NEEDS HUMAN DECISION** | No `chosen_images` mockup exists for "All the Love We Need" in the catalog — unlike many other recent posts, there is no human-selected room-mockup photo to use. Falling back to `primary_image_url` (a plain product photo of the canvas) for BOTH platforms, per this routine's Step 7-9 instructions. This is a flat product shot, not the room-mockup style Agata said she prefers for social — a human should confirm this is acceptable or supply/select a better image before either draft goes further than a draft. Additionally, sandbox egress to images.squarespace-cdn.com failed (tested once, not retried), so the image could not be downloaded or cropped to platform dimensions (LinkedIn 1200x627 / Instagram 1080x1350) in this sandbox — the raw CDN URL is passed directly to Buffer uncropped, which will fetch it independently. Not a run failure per instructions, but the image will not be letterboxed/cropped to spec until a human (or a future run with working egress) fixes that. |
| Alt text accurate, matches final image and post | **NEEDS HUMAN DECISION** (flows from the image item above) | Alt text was written from the catalog's own description/medium/size fields, not from a direct look at the image (egress blocked) — explicitly flagged as NOT VISUALLY VERIFIED in both `alt-text/linkedin.md` and `alt-text/instagram.md`. Should be re-verified by a human (or a session with working egress) against the actual photo. |
| Tags/mentions appropriate, minimal, no unwanted third-party tagging | PASS | LinkedIn: none (justified). Instagram: 5 relevant tags, no third-party tags. |
| Compliance constraints respected | PASS | No professional/medical/legal claims; no politics. |
| No secrets/API keys/private info in output | PASS | Checked — none present. |

## NEEDS HUMAN DECISION items (summary, do not bury)

0. **Buffer staging is blocked — FOUR consecutive runs now (063, 064,
   065, 066).** `mcp__buffer__upload_asset` fails with: "This connector
   requires additional permissions. The user needs to reconnect it from
   connector settings with the appropriate access." This is a missing
   OAuth scope on the Buffer connector (media read/write), not a bad URL
   and not sandbox egress — Buffer's own servers were never reached.
   Instagram's `create_post` hard-requires an image asset, so no
   Instagram draft could be created this run. LinkedIn could post
   text-only, but shipping a package missing the image it was built
   around was judged worse than not staging it at all, consistent with
   the prior three runs' call — so no draft exists on either platform
   for this topic. **A human needs to reconnect the Buffer connector
   with media-upload permission (via claude.ai connector settings)
   before Step 11 can be retried.**
1. **No room mockup for this painting.** "All the Love We Need" has no
   `chosen_images` entry in the catalog, so a flat product photo
   (`primary_image_url`) is used for both LinkedIn and Instagram instead
   of the room-mockup style Agata said she prefers. A human should
   either approve the flat product shot for this post or supply/select
   a different image before this goes further than review-ready.
2. **Image not downloaded/cropped.** Sandbox egress to
   images.squarespace-cdn.com failed; the image was not resized to
   LinkedIn's 1200x627 or Instagram's 1080x1350 spec. The raw URL was
   passed to Buffer as-is (Buffer fetches independently of this
   sandbox); a human should confirm it renders acceptably once staged.
3. **Alt text not visually verified.** Written from catalog text fields
   only, not a direct look at the image, for the reason above.
4. **Standing item carried from prior runs:** the catalog's Atelier
   `unused` list is stale (10 of 11 entries already have post folders;
   the 11th is excluded for other reasons) — this is the 28th
   consecutive run with zero viable Atelier candidates. A human should
   regenerate the catalog from the live Squarespace feed so future runs
   don't have to re-derive this by hand every time.

## Status

Both LinkedIn and Instagram set to `review-ready` in status.json (not
past review-ready — only a human moves it further). See status.json for
the full history entry.
