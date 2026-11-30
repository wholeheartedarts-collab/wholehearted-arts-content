# Content Package Review — Post 059 ("Imagine")

Covers both platform variants (LinkedIn, Instagram) produced for this topic.
Facebook is not-needed this run (Instagram cross-posts to the Facebook
Page, per CLAUDE.md's current scope).

| Check | Verdict | Notes |
|---|---|---|
| Topic/audience/takeaway/tone/goal clear and match brief | PASS | Art-collector audience, faith/contentment reflection tied to a specific, real painting. |
| Every factual claim supported | PASS | Pulled from fact-check.md — no UNSUPPORTED claims on either platform. |
| Balanced treatment of real risks/drawbacks | PASS | Research's limitation (don't idealize poverty; "enough," not "nothing") is reflected in both posts via the Proverbs framing, not flattened into generic anti-materialism. |
| No fabricated facts, quotes, personal experiences, results | NEEDS HUMAN DECISION | Both posts include generic first-person reflection lines ("I don't always live that out," "most days I'm somewhere in the wanting") in Agata's voice. These are not a specific invented anecdote, event, or named example — but they are also not something Agata has explicitly confirmed as a real admission about herself. Flagged per factual-verification's hard rule on personal-experience claims; a human should confirm this reads true to her before it goes out, or ask for a lighter edit. |
| Client voice / avoid-list (no politics, no AI-slop) | PASS | linkedin-review.md and instagram-review.md both PASS this; Lennon reference kept neutral/non-political. |
| Platform-native structure (LinkedIn format) | PASS | Pulled from linkedin-review.md: PASS on all items. |
| Hook strength and readability | PASS | Distinct, platform-appropriate hooks on both; neither reuses the other's phrasing verbatim. |
| Image relevant, original, consistent with style-guide, correctly sized | NEEDS HUMAN DECISION | Image is relevant (it is the actual painting), and original (Agata's own product photo, not a reference/copy). It is NOT locally cropped to style-guide.json's per-platform dimensions (LinkedIn 1200x627 / Instagram 1080x1350) — CDN egress is blocked in this sandbox (tested once, not retried, per instructions), so the raw catalog image URL was passed straight to Buffer for both platforms uncropped. Separately: this catalog entry has no `chosen_images` curation, so a flat product shot was used by default rather than a styled room mockup Agata has said she prefers — flagged below as its own item. |
| Alt text accurate, matches final image and post | NEEDS HUMAN DECISION | Alt text is based on catalog product data (medium, size, framing, shape) rather than direct visual confirmation, since the image could not be downloaded/viewed in this sandbox. It should read as accurate but is not visually verified — flagged per the same egress limitation as above. |
| Tags/mentions appropriate, minimal, no unwanted third-party tagging | PASS | LinkedIn: none used (explicit choice). Instagram: 5 relevant tags, no third-party tagging. |
| Compliance constraints respected | PASS | No professional/medical/legal claims present; price/availability intentionally omitted from both posts given the "ON SALE... verify before quoting" flag in research.md. |
| No secrets/API keys/private info in output | PASS | Checked all files in this topic folder; nothing resembling a key, token, or private detail appears anywhere. |

## NEEDS HUMAN DECISION items (summary, most important first)

1. **Escalating Atelier-exhaustion pattern (now ≥22 consecutive runs, 039-059).**
   Every run since 039 has had to fall back to the Studio Collection because
   Atelier's catalog "unused" list is stale — in reality it is fully
   exhausted of non-politically-flagged candidates (the only nominally
   "unused" entry, "Let Our Light Continue to Shine," is excluded again this
   run on the same no-politics grounds as every prior run). This has never
   been put to Agata as an explicit decision despite being flagged in at
   least posts 050 and 058's history entries already. **Recommend:** either
   regenerate painting-catalog.json with Atelier's actual used list
   corrected (it should show far more than 7 used), add new Atelier
   inventory, or have Agata explicitly decide to retire the 50/50
   Atelier/Studio balancing rule in favor of "use whichever collection has
   real unused inventory."
2. **No `chosen_images` curation exists for any Studio Collection entry**
   (all 11 curated entries are in Atelier). Since Studio is now the
   collection being used by default almost every run, every Studio-sourced
   post is defaulting to a flat product photo rather than Agata's stated
   preference for styled room mockups. **Recommend:** a human/Claude pass
   to add `chosen_images` to Studio Collection entries, mirroring the
   2026-09-01 Atelier pass.
3. **Generic first-person reflection lines not explicitly confirmed by
   Agata** (see fact-check.md and the row above) — low risk (no specific
   invented story/event), but a human should sign off that it reads true to
   her before publishing.
4. **Image not locally cropped or visually verified** — CDN egress blocked
   in this sandbox (tested once this run, consistent with every prior run);
   raw catalog image URL passed directly to Buffer, which fetches
   independently and should display correctly, but no cropping to the
   style-guide's per-platform dimensions was possible, and alt text is
   based on product data rather than direct visual confirmation.
5. **Price/availability unverified** — catalog snapshot shows "Imagine" ON
   SALE ($250, marked down from $400) with "1 in stock" at snapshot time;
   neither published post states a price, so this doesn't block the posts,
   but flagging in case Agata wants to confirm current pricing separately
   (e.g., in a reply to interested comments).

## Hard-rule check

No FAIL items. All NEEDS HUMAN DECISION items are presented per
content-package-review's rule (surfaced explicitly, not buried) rather than
blocking the package.
