# Content package review: 064 — "Mother" (Studio Collection)

Covers both platform variants (LinkedIn + Instagram) together. Facebook
is not produced for this topic (Instagram cross-posts to the Facebook
Page, per CLAUDE.md's current scope and this run's instructions).

| Check | Verdict | Notes |
|---|---|---|
| Topic/audience/takeaway/tone/goal clear and match brief | PASS | Art-collectors/faith audience; takeaway: Psalm 139 applied to the mother's own formation, not just the child's. Matches research.md angles 1 (LinkedIn) and 3 (Instagram). |
| Every factual claim supported | PASS | Per fact-check.md — no UNSUPPORTED claims in either draft. |
| Balanced treatment of real risks/drawbacks | N/A | Not a topic with a counterargument/drawback structure (art/faith reflection, not an evaluative claim). research.md's "Risks" section (Psalm-reuse overlap, thin catalog narrative, no chosen_images) is each addressed below rather than needing balance in the post text itself. |
| No fabricated facts/quotes/personal experiences/results | PASS | No third-party story, quote, or statistic invented. The "mother's own formation" reading is clearly the writer's interpretive angle, not attributed to Agata as her own statement, per research.md's Research notes. |
| Client voice / avoid-list followed | PASS | No politics; no AI-slop phrasing in either draft; voice matches brand-voice.md (first person, concrete/sensory detail, no hype words). |
| Platform-native structure (LinkedIn) | PASS | Per linkedin-review.md. |
| Platform-native structure (Instagram) | PASS | Per instagram-review.md — hashtags at exactly 5, no raw links, image-caption fit confirmed. |
| Hook strength and readability | PASS | Both hooks verified within platform truncation limits (LinkedIn ~97 chars, Instagram ~79 chars) and grounded in the actual piece, not generic. |
| Image relevant, original, style-guide-consistent, correctly sized | **NEEDS HUMAN DECISION** | See note 1 below — no chosen_images curated for this entry, and the flat product photo could not be downloaded/cropped this run (sandbox egress blocked). The real, un-cropped product photo (primary_image_url) is passed straight to Buffer for both platforms, at its native dimensions, not style-guide-cropped to LinkedIn 1200x627 / Instagram 1080x1350. It is a real, relevant photo of the actual piece — not a generated or unrelated image — but it is not confirmed to be a styled room mockup (none exists for this entry) and is not visually verified by a human or model in this run. |
| Alt text accurate, matches final image and post | **NEEDS HUMAN DECISION** | Alt text (alt-text/linkedin.md, alt-text/instagram.md) is built from the catalog's stated medium/size/description only, since the image could not be downloaded this run and `alt_from_site` is null on every photo for this entry. It is accurate to what's documented but explicitly flagged as not visually verified — a human should confirm it matches the actual photo once viewable. |
| Tags/mentions appropriate, minimal, no unwanted third-party tagging | PASS | LinkedIn: none, with rationale. Instagram: 5 relevant tags, no third-party tagging. |
| Compliance constraints from client profile respected | PASS | No politics; no professional/medical/legal claims; no AI-automation claims in this art-pillar topic. |
| No secrets/API keys/private information in the output package | PASS | No keys, no personal contact info, no internal data in any file. |

## NEEDS HUMAN DECISION items (all carried to the Step 13 email and run summary, top-priority first)

1. **Buffer staging is blocked again — the same missing OAuth scope
   flagged in post 063, confirmed unresolved on 2026-12-11.**
   `get_account` and `list_channels` succeeded (org
   6a74d8f28ea6cd91794407b3; channels confirmed — instagram
   6a74f44c99afb44349156296, linkedin 6a74f43399afb4434915623a,
   facebook 6a74f4ad99afb4434915640b never touched). But
   `mcp__buffer__upload_asset` failed with the identical error as post
   063: "This connector requires additional permissions. The user needs
   to reconnect it from connector settings with the appropriate
   access." This is a connector-level permission gap, not a bad URL or
   sandbox egress (Buffer's own servers were never reached — upload's
   url mode fetches server-side). Since it reproduced identically more
   than two months after first being flagged, this is now a
   **recurring, unresolved blocker**, not a one-off. Instagram's
   `create_post` hard-requires an image asset for a feed post, so no
   Instagram draft could be created. LinkedIn could technically post
   text-only, but that would silently ship a package missing the image
   this run was built around — judged worse than not staging it, per
   the same call made in post 063, so **no Buffer draft was created for
   either platform this run.** Both platforms remain at `review-ready`;
   nothing was approved, scheduled, or published. **This requires a
   human to reconnect the Buffer connector with media-upload permission
   via claude.ai connector settings before Step 11 can be retried** —
   Claude cannot start that OAuth flow itself. This is the top-priority
   item for this run.
2. **No styled room mockup exists for "Mother," and the flat product
   photo could not be downloaded this run** (sandbox egress to
   images.squarespace-cdn.com returned HTTP 403 via the proxy tunnel, a
   separate issue from item 1 above). If/once Buffer staging is
   unblocked, both platforms would be staged with the catalog's
   `primary_image_url` passed through directly — Buffer's own servers
   fetch it independently of this sandbox — but it would not be
   style-guide-cropped or human/model-verified as a room scene. Recommend
   Agata (a) confirm the primary photo is the right one of the 5
   available for this listing, and (b) consider curating a
   `chosen_images` mockup for this entry if one exists.
3. **Atelier Collection has now been exhausted of viable candidates for
   26 consecutive runs (039–064).** This is carried forward from post
   063's history and remains unresolved: Atelier's only unused,
   non-flagged entry is excluded for being politically-adjacent
   (Israel/Hanukkah) and shows zero stock. A human should decide whether
   to regenerate the catalog from Agata's Squarespace data (new Atelier
   pieces may have been added/listed since the last snapshot) or
   formally retire the 50/50 collection-balancing rule in favor of
   "Studio by default until new Atelier work exists."

## Hard-rule check

No FAIL items — nothing requires a loop back to an earlier skill.
Package is **review-ready** with the two NEEDS HUMAN DECISION items
above presented explicitly, not buried, per [[content-package-review]]'s
hard rule.
