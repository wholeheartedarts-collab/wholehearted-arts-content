# Content Package Review — Post 062 "Leaving the Matrix"

Covers both platform variants (LinkedIn, Instagram) together. Facebook is
not produced for this topic — see run notes (Instagram cross-posts to
Agata's Facebook Page as of 2026-09-30; no separate Facebook draft/review
is created).

| Check | Verdict | Notes |
|---|---|---|
| Topic/audience/takeaway/tone/goal clear and match brief | PASS | Art-collector pillar; process/transformation story; matches research.md angles 1-3. |
| Every factual claim supported | PASS | Per fact-check.md — all claims SOURCED after the one fix (removed an invented claim about Agata's personal process while making the piece; reworded to the writer's own reflection on the finished piece). |
| Balanced treatment of real risks/drawbacks | PASS | research.md's "Risks" section (title's pop-culture connotation; stale stock snapshot) is addressed: both drafts open by grounding the title in process/texture before using the word "Matrix," and neither draft claims current availability. |
| No fabricated facts, quotations, personal experiences, or results | PASS | See fact-check.md fix. No invented statistics, third-party quotes, or results anywhere in either draft. |
| Client voice and avoid-list rules followed (no politics, no AI-slop) | PASS | No political content; title's loaded phrase is explicitly defused. No generic hype phrasing in either draft. |
| Platform-native structure (LinkedIn) | PASS | Per linkedin-review.md — hook 185 chars, short paragraphs, soft CTA, no forced hashtags. |
| Platform-native structure (Instagram) | PASS | Per instagram-review.md — hook 102 chars, 5 hashtags at the cap, no clickable-link expectation, soft CTA. |
| Hook strength and readability | PASS | Both hooks stand alone, are grounded in the sourced "first touchable work" fact, and are distinct from each other (not reused across platforms). |
| Image relevant, original, matches style-guide.json, correctly sized | **NEEDS HUMAN DECISION** | No `chosen_images` (room mockup) exists for this catalog entry — `primary_image_url` (the flat product photo) is used for both platforms instead, per this run's explicit fallback rule. Additionally, this sandbox's egress proxy blocks the image CDN, so the photo could not be downloaded and cropped to `style-guide.json`'s per-platform dimensions (LinkedIn 1200x627, Instagram 1080x1350) — it is passed to Buffer as an uncropped source URL instead (Buffer fetches it server-side, independent of this sandbox). Neither issue blocks the draft from being usable, but Agata should know: (1) no mockup was available to choose from for this painting — if one exists among her product photos that wasn't captured in the catalog, she can swap it in manually before publishing; (2) the image is uncropped/not resized to the platform-native dimensions in Buffer's draft. |
| Alt text accurate and matches final image/post | PASS, with the same caveat | Alt text (alt-text/linkedin.md, alt-text/instagram.md) is built from the catalog's own product description, not from direct visual inspection (image could not be downloaded) — explicitly flagged as not visually verified in both alt-text files, per this run's instructions. No room-scene claim is made anywhere. |
| Tags/mentions appropriate, minimal, no unwanted third-party tagging | PASS | LinkedIn: no tags (correct call, none forced). Instagram: 5 tags, relevant mix, no third-party tags. |
| Compliance constraints from client profile respected | PASS | None specified beyond avoid-list (politics, generic AI-hype) — both respected. |
| No secrets/API keys/private information in the output package | PASS | Checked both drafts and all supporting files — no keys, no private data. |

## Summary of NEEDS HUMAN DECISION items

1. **No room mockup for this painting.** Only flat product/detail photos
   exist in the catalog for "Leaving the Matrix" — no `chosen_images` was
   ever set for this entry. Used `primary_image_url` for both platforms.
   If Agata has (or can take) a styled room photo of this piece, she may
   want to swap it into both Buffer drafts before publishing, consistent
   with her stated preference for mockups over flat shots.
2. **Image not cropped/resized.** Egress to the image CDN is blocked from
   this sandbox, so the image could not be downloaded and cropped to
   LinkedIn's 1200x627 / Instagram's 1080x1350 per `style-guide.json`. The
   full, uncropped source photo is passed to Buffer by URL instead (Buffer
   fetches it independently). Not a blocking failure, but worth a quick
   visual check in Buffer before she publishes either draft.
3. **Stock snapshot is stale (dated 2026-08-27).** Catalog shows "1 in
   stock" at that time; neither draft claims current availability, but if
   Agata wants to use this post to drive a sale, she should verify stock
   herself first.

No other open decisions. All other checks PASS; nothing else requires her
judgment before these drafts could, if she approves, move to scheduled/
published.
