# Package review — 065 "Peace is Her Power" (LinkedIn + Instagram)

| Check | Verdict | Notes |
|---|---|---|
| Topic/audience/takeaway/tone/goal clear | PASS | Art/faith pillar, art-collector audience; takeaway is choosing peace + godly wisdom to build rather than tear down. |
| Every factual claim supported | PASS | See `fact-check.md` — no UNSUPPORTED claims on either platform. |
| Balanced treatment of real risks/drawbacks | PASS | Not a claims-heavy topic; the one real constraint (piece is sold out) is handled directly in both posts — no implication it's purchasable. |
| No fabricated facts/quotations/personal experience | PASS | All quotes are the artist's real listing text or verified scripture; no invented anecdote. |
| Client voice / avoid-list (no politics, no AI-slop) | PASS | Checked in `linkedin-review.md` / `instagram-review.md`. Title "Peace is Her Power" could, out of context, read as geopolitical commentary — both drafts explicitly keep the framing personal/relational per the artist's own description, with no named conflicts, groups, or policy stances. |
| Platform-native structure (LinkedIn) | PASS | See `linkedin-review.md` — full PASS, no revision needed. |
| Platform-native structure (Instagram) | PASS | See `instagram-review.md` — full PASS, no revision needed, hashtags at exactly 5. |
| Hook strength/readability | PASS | Both hooks grounded in real, specific detail (the quoted contrast; the canvas-back detail), not generic. |
| Image relevant, original, on-style, correctly sized | **NEEDS HUMAN DECISION** | No `chosen_images`/room mockup exists for this catalog entry — used `primary_image_url` (flat product/studio photo) for both platforms per this run's fallback rule, rather than a styled room mockup Agata has said she prefers. Also: sandbox egress to the image CDN is blocked (confirmed this run), so no local Pillow crop to `style-guide.json` dimensions (LinkedIn 1200x627, Instagram 1080x1350) was produced — the raw URL is passed to Buffer uncropped. Neither issue is a content error, but both are open items a human should know about. |
| Alt text accurate, matches final image/post | **NEEDS HUMAN DECISION** | Alt text is based on the catalog's written description/medium/size, not direct visual inspection (image could not be viewed in this sandbox) — explicitly flagged as not visually verified in both `alt-text/linkedin.md` and `alt-text/instagram.md`. Should be confirmed or corrected by a human who can see the actual photo. |
| Tags/mentions appropriate, minimal, no unwanted third-party tagging | PASS | LinkedIn: none, justified. Instagram: 5 relevant tags, no third-party tags. |
| Compliance constraints respected | PASS | No professional/medical/legal claims; AI-automation pillar not invoked here. |
| No secrets/API keys/private info in output | PASS | Checked all files in this topic folder — none present. |

## Summary

**Three NEEDS HUMAN DECISION items:**

0. **(Top priority, blocks Step 11 entirely.)** `mcp__buffer__upload_asset`
   failed with "This connector requires additional permissions. The user
   needs to reconnect it from connector settings with the appropriate
   access." — the identical error seen in posts 063 and 064, now three
   consecutive runs unresolved. Instagram's `create_post` hard-requires
   an image asset, so no Instagram draft could be created at all.
   LinkedIn could technically post text-only, but doing so would
   silently ship a package missing the image this run was built around —
   judged worse than not staging it, consistent with posts 063/064's
   call. **No Buffer draft exists for this topic on either platform.**
   A human needs to reconnect the Buffer connector with media-upload
   permission via claude.ai connector settings before Step 11 can be
   retried.
1. No styled room mockup exists for "Peace is Her Power" — flat product
   photo used instead. If this painting is used again, a human should
   view its product photos and set a `chosen_images.mockup_url` (there
   isn't one to choose from currently — only plain studio shots).
2. The image could not be downloaded or visually verified in this
   sandbox (egress to the CDN is blocked, confirmed by a single test this
   run) — alt text and any visual claims are based on the catalog's
   written description only, not actual inspection.

**Also carried forward as a standing, non-package-specific item:** the
Atelier collection's catalog "unused" list has had zero viable
candidates for 27 consecutive runs (039–065) — it needs to be
regenerated from the live Squarespace feed. This doesn't block this
package but should be acted on before the next run repeats the same
elimination.

Both platform drafts PASS on their own platform review and on factual
verification with no revisions needed. No FAIL items. Package is ready
to present, with the above items surfaced explicitly — not buried.
