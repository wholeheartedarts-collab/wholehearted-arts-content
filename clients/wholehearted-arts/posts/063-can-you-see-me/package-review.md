# Content Package Review — Post 063 "Can You See Me?"

Covers both platform variants (LinkedIn, Instagram) together. Facebook is
not produced for this topic — Instagram cross-posts to Agata's Facebook
Page as of 2026-09-30; no separate Facebook draft/review is created.

| Check | Verdict | Notes |
|---|---|---|
| Topic/audience/takeaway/tone/goal clear and match brief | PASS | Art-collector pillar; the painting's own title ("Can You See Me?") as a universal-feeling hook, grounded in Genesis 16:13; matches research.md's recommended angle (#1 blended with #2). |
| Every factual claim supported | PASS | Per fact-check.md — all claims SOURCED after one fix (an unsourced "one of a kind" claim, not stated in this entry's catalog copy, was corrected to the verbatim-sourced "just one in stock"). |
| Balanced treatment of real risks/drawbacks | PASS | research.md's biggest flagged risk — inventing what the painting visually depicts, or claiming Genesis 16:13 was Agata's own stated inspiration — is addressed: neither draft describes the image's visual content, and both explicitly frame the scripture as the writer's own reflection on the title, not Agata's claimed process. |
| No fabricated facts, quotations, personal experiences, or results | PASS | No invented statistics, third-party quotes, personal stories, or customer results anywhere in either draft. |
| Client voice and avoid-list rules followed (no politics, no AI-slop) | PASS | No political content; no generic hype phrasing; voice matches brand-voice.md's warm/personal register. |
| Platform-native structure (LinkedIn) | PASS | Per linkedin-review.md — hook 131 chars, short paragraphs, soft CTA, no forced hashtags. |
| Platform-native structure (Instagram) | PASS | Per instagram-review.md — hook 78 chars, 5 hashtags at the cap (one typo caught and fixed during review), no clickable-link expectation, soft CTA. |
| Hook strength and readability | PASS | Both hooks stand alone and lead with the real, verified painting title; distinct wording between platforms (not a copy-paste reuse). |
| Image relevant, original, matches style-guide.json, correctly sized | **NEEDS HUMAN DECISION** | No `chosen_images` (room mockup) exists for this catalog entry — `primary_image_url` (flat product photo, index 0) is used for both platforms per this run's fallback rule. Additionally, this sandbox's egress proxy blocks the image CDN (tested once, not retried per instructions), so the photo could not be downloaded and cropped to `style-guide.json`'s per-platform dimensions (LinkedIn 1200x627, Instagram 1080x1350) — it is passed to Buffer as an uncropped source URL instead (Buffer fetches it server-side, independent of this sandbox). |
| Alt text accurate and matches final image/post | PASS, with the same caveat | Alt text (alt-text/linkedin.md, alt-text/instagram.md) is limited to the verified facts (title, medium, size) since this entry's catalog copy and all four image records (`alt_from_site`) supply no color/subject/composition detail at all — the thinnest source material seen in this series. Explicitly flagged NOT VISUALLY VERIFIED in both files; no color or subject is invented. |
| Tags/mentions appropriate, minimal, no unwanted third-party tagging | PASS | LinkedIn: no tags (consistent rationale with post 061). Instagram: 5 relevant tags, no third-party tags. |
| Compliance constraints from client profile respected | PASS | None specified beyond avoid-list (politics, generic AI-hype) — both respected. |
| No secrets/API keys/private information in the output package | PASS | Checked both drafts and all supporting files — no keys, no private data. |

## Buffer staging — BLOCKED (operational failure, not a content issue)

Step 11 (pushing both drafts to Buffer) could not be completed. Buffer's
`get_account` and `list_channels` worked normally, but every call that
touches media (`upload_asset`, even a read-only `list_assets` probe)
failed with the same error: "This connector requires additional
permissions. The user needs to reconnect it from connector settings with
the appropriate access." This is a missing OAuth scope on the Buffer
connector itself, confirmed deterministic across three separate calls —
not a bad image URL, not sandbox egress (Buffer's own server-side fetch
was never reached), and not something a retry fixes. Instagram cannot be
staged at all without an image asset; LinkedIn was deliberately not
staged text-only either, since that would ship a package silently missing
the image this whole package was built around. **No Buffer draft exists
for this topic on either platform.** A human needs to reconnect the
Buffer connector with media-upload permission (via claude.ai connector
settings) before this step can be retried.

## Summary of NEEDS HUMAN DECISION items

1. **25-run Atelier-exhaustion pattern, now more urgent.** This is the
   **25th consecutive run** (posts 039 through 063) in which Atelier's
   catalog `unused` list has had zero viable candidates — 10 of its 11
   entries are stale catalog leftovers already used under existing posts,
   and the sole genuinely-unused entry ("Let Our Light Continue to
   Shine") is an explicit Israel/Hanukkah prayer, excluded again as
   politically-adjacent. This has been flagged in every run's
   package-review.md and Step 13 email since post 039 without Agata ever
   being asked to make an explicit call. **Recommend this run finally be
   the one that puts a direct, specific choice to her**: either
   regenerate the catalog's Atelier `used`/`unused` lists from the live
   Squarespace data (her own local MCP server), or formally retire the
   50/50 collection-balancing rule since one side of it has been
   structurally empty for half a year of runs.
2. **No room mockup exists for "Can You See Me?"** Only four flat
   product/detail photos exist in the catalog for this entry — no
   `chosen_images` field was ever set. Used `primary_image_url` (index 0)
   for both platforms. If Agata has, or can take, a styled room photo of
   this piece, she may want to swap it into both Buffer drafts before
   publishing, consistent with her stated preference for mockups over
   flat shots. (Note: no Studio Collection entry currently has a curated
   `chosen_images` set — all 11 curated entries belong to Atelier.)
3. **Image not cropped/resized; not visually verified.** Egress to the
   image CDN is blocked from this sandbox (tested once per instructions,
   not retried), so the image could not be downloaded, cropped to
   style-guide.json's dimensions, or visually inspected for the alt text.
   The full, uncropped source photo is passed to Buffer by URL instead.
   Not a blocking failure, but worth a quick visual check in Buffer
   before Agata publishes either draft.
4. **This painting's catalog copy is unusually thin** — no color,
   subject, or composition description exists anywhere in the source
   data (the shop copy is "Acrylic on Canvas / Size 16"/20" / No Frame"
   only, and all four image records have `alt_from_site: null`). Both
   drafts and the alt text were deliberately kept to the verified facts
   and the title itself, per the skip rule for thin-narrative pieces —
   worth Agata's awareness in case she wants to add real description to
   this listing or supply the backstory behind the title herself.

No other open decisions. All other checks PASS; nothing else requires her
judgment before these drafts could, if she approves, move to scheduled/
published.
