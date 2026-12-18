# Content Package Review — Post 067 ("Sisters")

Covers LinkedIn + Instagram together (no Facebook per current scope —
Instagram cross-posts to the Facebook Page).

| Check | Verdict | Notes |
|---|---|---|
| Topic, audience, takeaway, tone, goal clear and match brief | PASS | Art/faith/family pillar, art-collector audience, two distinct angles (being-known/Romans 12:15 for LinkedIn; composition/posture for Instagram). |
| Every factual claim supported | PASS | Per `fact-check.md` — one unsupported process-intent claim was caught and removed from the Instagram draft before finalizing; no `UNSUPPORTED` claims remain. |
| Balanced treatment where topic has real risks/drawbacks | N/A | Not a topic with a "drawbacks" dimension (not the AI-automation pillar). |
| No fabricated facts, quotations, personal experiences, results | PASS | No invented personal anecdote about Agata's own sister; the unattributed "sister" verse on the listing is not quoted as if sourced. |
| Client voice and avoid-list rules followed | PASS | No politics; no AI-slop phrasing; matches brand-voice.md's warm/personal register. |
| Platform-native structure (LinkedIn) | PASS | Per `linkedin-review.md`. |
| Platform-native structure (Instagram) | PASS | Per `instagram-review.md`, including the 5-hashtag cap. |
| Hook strength and readability | PASS | Both hooks are concrete, image-grounded, and distinct from each other. |
| Image relevant, original, consistent with style guide, correctly sized | **NEEDS HUMAN DECISION** | See item #1 below — no room mockup exists for this piece; flat product photo used for both platforms; image could not be downloaded/cropped in this sandbox (egress blocked), so the raw catalog URL is being passed straight to Buffer uncropped rather than cropped to style-guide dimensions. |
| Alt text accurate and matches final image/post | **NEEDS HUMAN DECISION** | Alt text (`alt-text/linkedin.md`, `alt-text/instagram.md`) is built from the catalog description only, not from visually inspecting the image — flagged as not visually verified in both files. |
| Tags/mentions appropriate, minimal, no unwanted third-party tagging | PASS | LinkedIn: none. Instagram: 5 relevant tags, no third parties tagged. |
| Compliance constraints from client profile respected | PASS | No professional/medical/legal claims; no fabricated CTA beyond the approved soft-CTA default. |
| No secrets/API keys/private info in the output package | PASS | Checked — none present. |

## NEEDS HUMAN DECISION items (do not bury — also in Step 13 email)

0. **(Top priority) Buffer staging is blocked — 5th consecutive run.**
   `mcp__buffer__upload_asset` failed with "This connector requires
   additional permissions. The user needs to reconnect it from connector
   settings with the appropriate access" — same failure as posts 063,
   064, 065, and 066. Since Instagram's `create_post` hard-requires an
   image asset, no Instagram draft could be created; LinkedIn was also
   withheld rather than ship an image-less post, consistent with prior
   runs' judgment call. **No Buffer draft exists for this topic on
   either platform.** A human needs to reconnect the Buffer connector
   with media-upload permission (via claude.ai connector settings)
   before this step can be retried.
1. **No room mockup for this painting.** The catalog entry for "Sisters"
   has no `chosen_images` field, so this run used the flat
   `primary_image_url` product photo for both LinkedIn and Instagram
   instead of a styled room-wall mockup (which Agata has said she
   prefers for social posts). A human should view this listing's 5
   photos on the live site and, if a usable room mockup exists among
   them, set `chosen_images` on this catalog entry for future runs.
2. **Possible duplication with Agata's own organic post.** Agata posted
   about this same painting herself, organically, on Instagram/Facebook
   on 2026-08-09 (not through this pipeline), including her own
   tweezers-painting anecdote. This run had no access to that caption's
   actual text and deliberately took a different angle (composition +
   Romans 12:15 / being-known theme) built only from the catalog's
   product description — but Agata should sanity-check both drafts
   against what she already said in August before approving, in case
   the framing overlaps more than this run could tell.
3. **Image could not be downloaded or cropped in this sandbox.**
   `images.squarespace-cdn.com` is blocked by the sandbox's egress
   proxy (confirmed by one direct test, not retried, per run
   instructions). The raw catalog image URL is passed straight to
   Buffer for both platforms uncropped (Buffer's own servers fetch it
   independently) rather than resized to the style guide's LinkedIn
   (1200x627) / Instagram (1080x1350) dimensions.
4. **Standing issue, unrelated to this specific painting:** this is the
   **29th consecutive run** finding zero viable Atelier Collection
   candidates (all 10 non-flagged "unused" entries already have post
   folders; the 11th is excluded for political-adjacency and zero
   stock). `painting-catalog.json` needs regeneration from the live
   Squarespace feed, or a human needs to manually clear the stale
   "unused" flags on those 10 Atelier titles, so the collection-balance
   rule can actually alternate collections as intended rather than
   falling back to Studio every run.

## Result

No FAIL items. Package is **review-ready** for both platforms, with the
four items above surfaced for Agata's explicit attention before she
approves anything.
