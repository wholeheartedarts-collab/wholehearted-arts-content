# Content package review — Topic #061 "What the Body Remembers"

Covers both platform variants (LinkedIn + Instagram) together, per
CLAUDE.md's multi-platform convention. No Facebook variant produced
(Instagram cross-posts to the Facebook Page as of 2026-09-30).

| Check | Verdict | Notes |
|---|---|---|
| Topic/audience/takeaway/tone/goal clear and match brief | PASS | Art-collector audience, memory/healing emotional angle, soft collector CTA. Not forced onto the automation-business audience. |
| Every factual claim supported | PASS | Pulled from `fact-check.md` — no UNSUPPORTED claims; single-source catalog entry, no invented story. |
| Balanced treatment where topic has real risks/drawbacks | N/A | Not an argumentative/advice topic; no counterarguments applicable. |
| No fabricated facts, quotations, personal experiences, results | PASS | Confirmed in fact-check.md. |
| Client voice / avoid-list (no politics, no AI-slop) | PASS | Confirmed in both platform reviews. |
| Platform-native structure (LinkedIn) | PASS | Pulled from `linkedin-review.md` — full PASS. |
| Platform-native structure (Instagram) | PASS | Pulled from `instagram-review.md` — full PASS, 5/5 hashtag cap respected. |
| Hook strength and readability | PASS | 182 chars (LinkedIn) / 92 chars (Instagram), both measured and under their respective cutoffs. |
| Image relevant, original, consistent with style-guide.json, correctly sized | **NEEDS HUMAN DECISION** | See below — image not cropped or visually verified; raw catalog URL passed to Buffer uncropped. |
| Alt text accurate and matches final image/post | **NEEDS HUMAN DECISION** | Alt text is based on the catalog's written description only, not on direct visual inspection — flagged as such in both alt-text files. |
| Tags/mentions appropriate, minimal, no unwanted third-party tagging | PASS | LinkedIn: none used (rationale given). Instagram: 5/5, relevant mix, no third parties tagged. |
| Compliance constraints from client profile respected | PASS | No medical/psychological claim made despite the theme's adjacency to that territory — explicitly avoided per research.md's risk note. |
| No secrets/API keys/private info in output | PASS | Reviewed; none present. |

## NEEDS HUMAN DECISION items (do not bury — surfaced here, in the Step 13 email, and in the final run summary)

1. **Atelier Collection has now been exhausted for 24 consecutive runs
   (posts 039–061).** Every run since 039 has hit the same wall: all but
   one of Atelier's "unused" catalog entries are stale (already have post
   folders under matching titles), and the one genuinely unused entry is
   politically-adjacent and excluded every time. The 50/50
   balancing rule can currently only ever resolve to "use Studio" in
   practice. **This has never been put to Agata as an explicit choice.**
   Recommend she either (a) have the catalog regenerated from the live
   Squarespace MCP server so Atelier's used/unused lists reflect reality,
   or (b) explicitly retire/adjust the 50/50 balancing rule if Atelier
   genuinely has no more eligible untouched pieces. This is the most
   urgent open item from this run and from the prior several runs.
2. **No image was downloaded, cropped, or visually verified for this
   post.** Sandbox egress to `images.squarespace-cdn.com` returned a 403
   on a single, non-retried attempt (per the run's own instructions not
   to retry). The painting's raw `primary_image_url` was passed straight
   to Buffer uncropped for both platforms; Buffer's own servers will fetch
   it independently. Alt text (both platforms) is based on the catalog's
   written description only, not on direct visual inspection — flagged
   plainly in both `alt-text/*.md` files.
3. **No mockup image exists for this painting.** The catalog entry for
   "What the Body Remembers" has no `chosen_images` field at all (only two
   plain product photos — a full view and a detail/texture crop, neither
   tagged as a styled room mockup). Per the run instructions, this is
   flagged explicitly rather than guessed at: a human who can actually
   view the product photos should decide whether a mockup should be
   added to this entry for future use. This run used the flat/full
   product photo (`primary_image_url`, catalog image index 0) for both
   platforms, as instructed when no `chosen_images` exists.

## Hard-rule check

No FAIL items. All three items above are NEEDS HUMAN DECISION, not FAIL —
the package is otherwise complete and internally consistent, and is
being presented as `review-ready`, not blocked.
