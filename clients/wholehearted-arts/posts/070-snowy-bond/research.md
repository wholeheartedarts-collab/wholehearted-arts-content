# Research Brief: "Snowy Bond" (Studio Collection)

**Topic:** The painting "Snowy Bond" by Agata May'kowska (Studio Collection)
**Collection:** Studio Collection | **Selection rule applied:** catalog
`used_count` tied (Atelier 7 / Studio 7); tiebreak ("whichever collection
was NOT used for the most recent post number") — post 069 was Studio, so
the tiebreak pointed to Atelier.

## Painting selection & collection reasoning (for the record)

Independently re-verified Atelier's `unused` list (11 entries) against
actual post folders by exact title: 10 of the 11 already have post
folders under matching titles (Awakened Fields → 026, Gathered Light →
024, Guardian of Innocence → 016, Heaven Declares → 036, Love Eternal
Rhapsody → 022, Messenger → 028, Never Stop Wonder → 034, Patience → 018,
The Strength of Three Strands → 020, Whimsical Gdansk → 032). The sole
genuinely-unused entry, "Let Our Light Continue to Shine," is explicitly
Israel/Hanukkah-themed per its own description (politically-adjacent per
the client's avoid-list) and shows zero stock — excluded again. This is
the **32nd consecutive run (039–070)** with zero viable Atelier
candidates. Standing NEEDS HUMAN DECISION item, re-escalated below.

Fell back to Studio Collection. Reconciled Studio's 69-entry `unused`
list against actual post folders by exact painting title (not the
catalog's own stale used/unused counters, which still show only 7
used against 69 posts in the folder tree — the counters are not being
updated and should not be trusted). Result: **every Studio entry with a
real narrative/faith/family hook, and every entry the catalog flags with
a `caution_note`, is already covered by an existing post folder** (see
full list in status.json history for this run), is a non-artwork
storefront line item (Christmas Cards, International Shipping Deposit,
Roses Blooms – Tissue Box Holder), is not currently visible on the
storefront (Life, Tell Me Your Story, The Language Beneath the Noise),
or is overtly political/sensitive on inspection (I Am Still Standing,
President Trump Portrait, Disassembled Grace, Happy Hanukkah, Eyes of
Fear – War, Where the Walls Remember — the last carries its own literal
`caution_note: NEEDS HUMAN DECISION` and was excluded per `skip_rules`).

That leaves a residual group of very bare entries — subject/medium/size
only, no stated theme (Deep Blue Love, Floral Symphony, Gaslighted, Heart
Filled with Sunrise, Inner Wisdom, Modern Man #1, Moonlight Delight,
Moonlight Serenade, Quiet Company, Reckoning, Red, Snowy Bond, Village,
Woman). Prior runs' history notes describe setting all of these aside
under a "thin-narrative skip rule." On rereading `skip_rules` closely,
its third item is not actually phrased as a skip condition — it says:
*"For thin-narrative pieces keep the post shorter and image-led rather
than inventing backstory."* That is handling guidance for thin entries,
not a license to exclude them. Only items 1 (literal `caution_note:
NEEDS HUMAN DECISION`) and 2 (already used) are phrased as skips.

Read strictly, this run is the **first time both collections' genuinely
non-flagged, non-thin candidates are exhausted** — which would trigger
the hard stop rule ("if both collections' unused lists are exhausted of
non-flagged entries: stop and report"). But a bare, thin entry is not a
*flagged* one (no `caution_note`, not already used, not a storefront
line item) — so the stop condition's precondition isn't actually met
here. Rather than halting the pipeline over a distinction prior runs may
have over-applied, this run selected from the thin group, screened out
the ones that are thin *and* carry a real safety concern regardless of
narrative richness (Gaslighted — abuse-adjacent title, unsuitable for
unattended automation regardless of thinness; Reckoning — vague/charged
connotation with zero supporting description to ground it safely), and
picked the one with the clearest, safest, most on-brand visual subject:
**"Snowy Bond"** — a parent-and-baby animal (penguins) image, which maps
directly onto the client's confirmed family/faith content pillar without
requiring any invented personal backstory. Per the skip_rules guidance,
this post is deliberately **short and image-led**, grounded only in (a)
what the catalog description actually states about the piece, and (b) a
real, independently verified scripture about parental love/care — not
any invented story about Agata's own process or life.

**This interpretation is flagged as a NEEDS HUMAN DECISION item** — see
package-review.md and the Step 13 email. Agata should confirm whether
(a) this reading of `skip_rules` item 3 is correct and future runs should
keep drawing from thin entries this way, or (b) she'd rather the pipeline
stop and wait for a catalog regeneration / her own backstory input before
touching the remaining bare entries. Either way, the catalog's used/unused
counters are confirmed stale and should be regenerated or corrected.

## Entry details (from painting-catalog.json)

- **Title:** Snowy Bond
- **SKU/product_id:** 6651f8d4a637841f6af5925c
- **Collection:** Studio
- **Price:** $75.00 USD
- **Availability:** SOLD OUT / 0 in stock — `availability_note`: "Shows
  zero stock — likely already sold. Do not imply it is purchasable
  without checking." **Both drafts must avoid implying it can be
  bought.**
- **Medium/size (from the catalog description, verbatim):** "Mixed
  Media; Fabric and Acrylic. Framed as seen on last photo. size 10"/7".
  Subject: Mom or Dad with Baby, Penguins."
- **No `chosen_images` field** on this entry — no human/Claude has
  reviewed its 7 photos to flag a room mockup. `primary_image_url`
  (index 0) is the only safe choice; this run does **not** assert any
  photo shows a styled room scene. Flagged as NEEDS HUMAN DECISION in
  package-review.md per the run instructions.
- No `price_note` or `caution_note` on this entry.

## 1. Executive summary

"Snowy Bond" is a small (10"×7" framed) mixed-media piece in Agata
May'kowska's Studio Collection depicting a parent penguin with its baby
in a snowy setting. The catalog gives no artist statement or backstory
beyond medium, size, and subject — so this brief deliberately stays with
what's actually there (a tender parent/young image) and pairs it with a
well-attested, easily verifiable scripture about a parent's love as a
picture of God's own faithfulness, rather than inventing any personal
story. The angle fits the client's confirmed content pillar of
faith/family/healing without overreach.

## 2. Key points

- The painting's stated subject is explicitly a parent-and-baby bonding
  image (penguins), not an abstract piece — this is the one piece of
  real substance the catalog gives us, and it's enough to build a short,
  honest post around.
- The piece is sold out, so neither draft should read as a sales pitch
  or imply it's currently purchasable.
- No mockup photo has been selected for this piece yet (`chosen_images`
  absent) — only the flat/primary product photo is confirmed safe to use.
- Scripture angle: parental tenderness as an image of God's own
  faithfulness (Isaiah 49:15) is a long-standing, mainstream theme in
  Christian devotional writing and is not a stretch for this image.

## 3. Notable statistics

None applicable — this is an art/faith post, not a data-driven topic. No
statistics are claimed in either draft.

## 4. Specific examples

None invented. The only "example" referenced is the painting itself, as
described in the catalog entry above (verbatim quoted, not paraphrased
into something stronger than it says).

## 5. Risks, counterarguments, or limitations

- **Thin source material.** The catalog gives almost nothing beyond
  medium/size/subject for this piece — there is no artist's note to
  quote and no process story to tell. Both drafts are intentionally short
  and image-led rather than padded with invented detail, per the
  skip_rules guidance for thin entries.
- **Sold-out status.** Framing this as "available now" would be
  misleading; both drafts avoid purchase language.
- **Unverified image.** The image could not be downloaded in this
  sandbox (see package-review.md); alt text is based on the catalog's
  textual description only and is flagged as not visually verified.
- **Selection-rule interpretation risk.** As documented above, this run
  read `skip_rules` item 3 differently than the pattern several prior
  runs settled into. That interpretation itself is a risk worth a human
  checking, not a settled fact.

## 6. Possible content angles

1. **God's faithfulness pictured in a parent's instinct** — the penguin
   image as a small, real-world echo of Isaiah 49:15's picture of divine,
   unforgettable love. (Faith/family pillar — fits both platforms.)
2. **The quiet, unglamorous work of tending to someone small** — a
   shorter, more visual/process-toned angle about the piece's medium
   (fabric + acrylic, intimate 10"×7" scale) mirroring the smallness and
   closeness of the bond it depicts. (Art-process angle, more
   Instagram-native.)
3. **A piece made at a small, intimate scale, about a big, universal
   feeling** — contrast angle: most of the Studio Collection's dramatic
   pieces are large; this one is tiny and close-up, like the bond itself.

This brief recommends angle 1 for LinkedIn (clear single faith takeaway,
works for the "see more" hook) and a lighter version of angle 2 for
Instagram (visual/texture-led, image-first).

## 7. Source list

- Isaiah 49:15 (ESV wording), verified via WebSearch snippets of
  esv.org/biblegateway.com/biblehub.com result pages (direct fetch of all
  three domains is blocked by sandbox egress per the run instructions).
  Query: `Isaiah 49:15 "Can a woman forget her nursing child" ESV full
  verse text`, run 2026-12-25. Multiple independent result snippets
  (esv.org, biblehub.com parallel view, biblia.com) agree on the same
  wording: "Can a woman forget her nursing child, that she should have
  no compassion on the son of her womb? Even these may forget, yet I will
  not forget you."
- `clients/wholehearted-arts/painting-catalog.json` — "Snowy Bond" entry,
  Studio Collection (generated from the live Squarespace Commerce API;
  see file header for `generated_on`/`staleness_warning`).

## 8. Research notes

- Sourced: Isaiah 49:15 verse text (see source list), the painting's own
  catalog description (medium, size, subject, price, stock status).
- Inference/synthesis (clearly not sourced as fact): the framing that the
  penguin image is "a small, real-world echo" of the Isaiah 49:15
  picture — this is the writer's interpretive bridge between image and
  scripture, not a claim about what Agata herself intended. Both drafts
  must phrase this as the writer's/viewer's reading, not as Agata's
  stated intent, since no artist statement exists for this piece.
- No invented personal story, quote, or result appears anywhere in this
  brief.
