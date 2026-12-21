# Package review — 068 "The Key Within" (LinkedIn + Instagram)

## NEEDS HUMAN DECISION items (read first)

0. **BUFFER STAGING BLOCKED — 6th consecutive run, unresolved.** Same
   connector/infrastructure failure as posts 063, 064, 065, 066, and 067.
   `get_account` and `list_channels` succeeded (org
   `6a74d8f28ea6cd91794407b3`; channels confirmed — instagram
   `6a74f44c99afb44349156296`, linkedin `6a74f43399afb4434915623a`,
   facebook `6a74f4ad99afb4434915640b` never touched).
   `mcp__buffer__upload_asset` failed with: "This connector requires
   additional permissions. The user needs to reconnect it from connector
   settings with the appropriate access." — identical error text to every
   prior run. This is a missing OAuth scope for media read/write on the
   Buffer connector, not a bad URL and not sandbox egress (Buffer's own
   servers were never reached). Instagram's `create_post` hard-requires
   an image asset for a feed post, so no Instagram draft could be
   created. LinkedIn could technically post text-only, but doing so would
   silently ship a package missing the image this run was built around —
   judged worse than not staging it, consistent with posts 063–067's
   call, so no LinkedIn draft was created either. **Net effect: no Buffer
   draft exists for this topic on either platform.** Both platforms
   remain at `review-ready`. A human must reconnect the Buffer connector
   with media-upload permission via claude.ai connector settings before
   Step 11 can be retried for this topic — Claude cannot start that OAuth
   flow itself.
1. **Catalog's 50/50 collection-balancing rule is structurally stuck.**
   This is the 30th consecutive automated run (039–068) with zero viable
   Atelier candidates — every single "unused" Atelier entry already has a
   post folder under a different exact title, except one explicit
   Israel/Hanukkah-prayer piece excluded as politically-adjacent per the
   client's avoid-list. Every run since 063 has re-escalated this without
   a decision. **Recommend:** either (a) regenerate the catalog from the
   live Squarespace feed so new/updated Atelier inventory can enter the
   unused pool, or (b) have Agata explicitly decide to retire or adjust
   the tie-break rule for Atelier specifically. A 31st identical
   escalation next run helps no one.
2. **No room mockup exists for "The Key Within."** Only 2 plain product
   photos exist for this entry, no `chosen_images` field. Used
   `primary_image_url` for both platforms. Agata has said she wants the
   styled room mockup used wherever one exists — none does here. A human
   should add one for this entry if she wants a lifestyle shot instead of
   the flat product photo.
3. **Frankl/Holocaust-history framing judgment call.** "The Key Within"
   carries a non-literal caution note (not the catalog's blocking
   "NEEDS HUMAN DECISION" flag — that's reserved for the paired piece,
   "Where the Walls Remember," which was excluded from selection
   entirely) noting Viktor Frankl's own history as a Holocaust survivor.
   This run deliberately kept both drafts general — no mention of the
   Holocaust, Auschwitz, or Frankl's personal history anywhere; only the
   painting's own stated visual/thematic content and the quote itself are
   used. Flagging so Agata can confirm she's comfortable with that
   framing choice before approving.
4. **Image not visually verified.** Sandbox egress to the image CDN is
   blocked (confirmed again this run, consistent with every run since
   063) — alt text and the image-caption fit were written from the
   catalog's text description only, not an actual look at the photo.

## Checklist

| Check | Verdict | Notes |
|---|---|---|
| Topic/audience/takeaway/tone/goal clear | PASS | Art-collectors pillar (faith, healing, overcoming struggles); both drafts reflect a single clear takeaway (an inner, not outer, freedom) matched to that audience. |
| Factual claims supported | PASS | Per fact-check.md — two unsupported personal-process claims were caught and removed/revised before finalizing; no UNSUPPORTED claims remain. |
| Balanced treatment of risks/drawbacks | PASS (n/a) | Not a topic with a "two-sided" business/factual debate (art piece), so research.md's "risks" section covers process/sensitivity risks rather than a counterargument the post needs to represent both sides of — handled via the Frankl-framing decision above. |
| No fabricated facts/quotes/personal experiences | PASS | See fact-check.md — two fabricated personal-process lines removed during fact-check, before this review. |
| Voice / avoid-list (no politics, no AI-slop) | PASS | Both drafts checked against brand-voice.md; no politics; no generic hype phrasing. |
| Platform-native structure (LinkedIn) | PASS | See linkedin-review.md — full PASS, no revision needed. |
| Platform-native structure (Instagram) | PASS | See instagram-review.md — full PASS after the two fact-check edits; hashtags at exactly 5. |
| Hook strength and readability | PASS | LinkedIn hook ~194 chars (under 210), Instagram hook ~100 chars (under 125); both concrete and grounded in the actual painting. |
| Image relevant, original, on-style, correctly sized | NEEDS HUMAN DECISION | See item 2 and 4 above — correct subject (the actual painting), but flat product shot rather than Agata's preferred room-mockup style, and not downloaded/cropped to style-guide.json dimensions (egress blocked) — raw URL passed to Buffer, which will serve it at its native size rather than a cropped 1200x627 / 1080x1350. |
| Alt text accurate, matches image/post | NEEDS HUMAN DECISION | See item 4 — alt text is grounded in the catalog's own description/medium/size fields, consistent with both posts, but not visually verified against the actual photo. |
| Tags/mentions appropriate, minimal, no unwanted third-party tags | PASS | LinkedIn: none (appropriate for a reflective personal post). Instagram: exactly 5, all genuinely relevant, no third parties tagged. |
| Compliance constraints respected | PASS | No professional/medical/legal claims; no AI-automation claims in this topic at all (art pillar only). |
| No secrets/API keys/private info in output | PASS | Checked both drafts, research.md, sources.md, fact-check.md, alt-text files — no secrets or private info present. |

## Verdict

**No FAIL items.** Four NEEDS HUMAN DECISION items recorded above — none
block presenting the package, but all four must be surfaced explicitly to
Agata (done in the Step 13 email and the final run summary) rather than
buried. Package is presented as review-ready for both platforms.
