# Research Brief: "Moonlight Delight" (Studio Collection)

**Topic:** The painting "Moonlight Delight" by Agata May'kowska (Studio Collection)
**Collection:** Studio Collection | **Selection rule applied:** catalog used_count showed Atelier 7 / Studio 7 (stale, unchanged since early posts). Reconciled both collections against actual post folders by exact title match (see "Painting selection" below) — Atelier has zero viable unused candidates; fell back to Studio.
**Client:** WholeheartedArts (Agata May'kowska)
**Run:** Automated scheduled pipeline, 2026-12-30

## Painting selection & collection reasoning (for the record)

- Catalog's `used_count` (7 Atelier / 7 Studio) is stale and does not reflect real usage. Reconciling the Atelier `unused` list (11 entries) against actual post folders by title: 10 of 11 already have post folders under matching titles (Awakened Fields→026, Gathered Light→024, Guardian of Innocence→016, Heaven Declares→036, Love Eternal Rhapsody→022, Messenger→028, Never Stop Wonder→034, Patience→018, The Strength of Three Strands→020, Whimsical Gdansk→032). The one genuinely unused entry, "Let Our Light Continue to Shine," explicitly states in its own description "my heartfelt prayer for peace in #Israel and for all Jewish people worldwide" — a modern-geopolitical framing, not a neutral biblical reference, so excluded under the client's no-politics avoid-list; it is also SOLD OUT. **Atelier has had zero viable candidates for at least 34 consecutive runs now (posts 038–072) — see NEEDS HUMAN DECISION note below.**
- Reconciled Studio's 69-entry `unused` list the same way: excluded already-used entries matched by title (including several more the catalog itself still lists as "unused" despite post folders existing, e.g. "The Key Within" → already post 068 — another stale-catalog instance), non-artwork storefront items (Christmas Cards, International Shipping Deposit, Roses Blooms - Tissue Box Holder), explicitly political/sensitive items (President Trump Portrait; Happy Hanukkah — a product spun off the same Israel/Hanukkah painting excluded above; Eyes of Fear - War), items with a standing caution_note (Where the Walls Remember — explicit NEEDS HUMAN DECISION, Holocaust subject; The Key Within — already used anyway), an item already posted about organically by Agata herself (Sisters), items flagged by prior runs for independent safety concerns (I Am Still Standing, Disassembled Grace, Gaslighted, Reckoning), and three items marked `is_visible: false` in the live catalog snapshot (Life, Tell Me Your Story, The Language Beneath the Noise) — excluded as not currently live on the storefront.
- Of the remaining candidates, two had explicit, substantive scripture text in their descriptions: "Mother" (Psalm 139) and "Prayerful Rose or Jeremiah" (Jeremiah 31:33–34). Both were excluded for scripture-reuse collisions with existing posts (010 already covers Psalm 139 for a mother/prayer theme; 050 "Written on Our Hearts" already covers Jeremiah 31's "write it on their hearts" passage).
- That left a set of real but thin-narrative entries (material/size only, no stated theme): Floral Symphony, Heart Filled with Sunrise, Inner Wisdom, Modern Man #1, Moonlight Delight, Moonlight Serenade, Quiet Company, Red, Village, Woman. Per `skip_rules` item 3, a thin entry is not itself a skip condition — it calls for a shorter, more image-led post rather than invented backstory.
- Selected **"Moonlight Delight"**: visible on the live site, 1 in stock (unlike most of the other thin candidates, which are sold out), no caution_note, title gives an honest sensory/mood hook (moonlight, stillness, quiet joy) that supports an image-led post without asserting any artist-stated intent the catalog doesn't contain. Did not select Quiet Company (a sleeping-cat piece with no connection to the stated faith/family/marriage/healing content pillars) to keep this run squarely on-pillar.
- **NEEDS HUMAN DECISION:** Atelier collection has had no viable, non-flagged, unused entry for 34+ consecutive runs. The catalog needs regeneration from the live Squarespace Commerce API (via Agata's local Squarespace MCP server) to pick up any new Atelier listings, and/or Agata needs to decide whether "Let Our Light Continue to Shine" is actually fine to post about (it is a real, heartfelt piece — the exclusion here is conservative, not a judgment that it's wrong) despite its explicit Israel/Hanukkah framing.

## Painting facts (from live catalog snapshot)

- **Title:** Moonlight Delight
- **Collection:** Studio Collection
- **SKU:** SQ7793752 | product_id 6651e959c00148215c454553
- **Medium/size:** Structural mixed media — acrylic, fabric, mica; 16"x20" art, framed 17"x21"
- **Price:** $200 list, **currently ON SALE at $150** — catalog's `price_note` flags this should be verified before quoting; this brief quotes the sale price as seen in the snapshot (2026-08-28) but a human should confirm it's still current before publishing a price.
- **Availability:** 1 in stock (not sold out — unusual among this run's candidate pool, most of which were sold out).
- **Image:** No `chosen_images` set for this entry (no human has reviewed its 5 photos yet). `primary_image_url` (index 0, 2494x2500, square) is used for both platforms per the no-chosen-images fallback rule. Three other images (indexes 2–4) are landscape/portrait shaped and could plausibly be styled room shots, but this cannot be verified visually in this sandbox — **not asserted as a room mockup.** Flagged as NEEDS HUMAN DECISION: a human should view all 5 photos and set `chosen_images.mockup_url` for this entry.
- **No stated theme, scripture, or backstory in the catalog description** — the description is purely material/size ("Structural Mixed Media; Acrylic, Fabric, Mica | Size 16"/20" | Framed 17"/21""). Nothing about meaning or inspiration is asserted by Agata in the catalog; none is invented here.

## Executive summary

"Moonlight Delight" is a mixed-media Studio Collection piece with no stated backstory in the catalog — just materials and dimensions. Rather than invent a story behind it, this brief treats it as an image-led, reflective post: the title and visual mood (moonlight, quiet, delight) support an honest, present-tense reflection on finding stillness and quiet joy after dark, paired with a verified scripture about resting in God's peace at night. The post stays short and visual rather than claiming any artist-stated meaning.

## Key points

- The piece is real, in stock, and purchasable — a legitimate opportunity for a soft, honest CTA toward the portfolio/shop, unlike most of this run's sold-out alternatives.
- No personal story, inspiration, or scripture is claimed as Agata's own for this piece — none exists in the source data, and none is invented (per the no-fabrication rule).
- A scripture pairing is appropriate only as the writer's own reflection on the painting's mood (night, stillness, light), explicitly not presented as Agata's stated inspiration.

## Notable statistics

None applicable — this is an art/product post, not a data-driven topic.

## Specific examples

None applicable — no personal anecdote exists for this piece; none is invented.

## Risks, counterarguments, or limitations

- Risk of over-claiming meaning behind a piece whose catalog description says nothing about theme. Mitigated by keeping the post explicitly reflective ("this piece brought to mind...") rather than asserting it's what Agata intended.
- Price is marked ON SALE in the snapshot (2026-08-28, four months old as of this run) — could have changed. The post should either omit the price or Agata should confirm it before the draft goes live.
- No chosen_images means the image used is a flat product shot, not guaranteed to be the most feed-friendly option. Flagged for human follow-up.

## Possible content angles

1. **Quiet joy after dark** — the title itself ("delight" + "moonlight") as an invitation to notice small joys in still, quiet moments, paired with Psalm 4:8 on sleeping in peace.
2. **Texture/process-led** — mixed media with mica (a light-catching mineral) — how the piece physically catches and reflects light, tying into "light in the darkness" as a visual theme without assigning it specific scriptural meaning.
3. **Direct invitation** — a short, visual caption asking the audience what their own "moonlight moment" looks like — inviting comments/DMs per the client's soft-CTA default.

## Source list

- [Psalm 4:8, ESV](https://www.biblegateway.com/verse/en/Psalm%204%3A8) — Bible Gateway (ESV text), verified via search snippet since direct fetch is blocked by sandbox egress.
- Squarespace Commerce catalog snapshot: `clients/wholehearted-arts/painting-catalog.json`, entry "Moonlight Delight," modified_on 2026-08-28 (source of all painting facts above).

## Research notes

- All painting facts (price, stock, dimensions, SKU) are sourced directly from the live catalog snapshot, not inferred.
- The scripture pairing (Psalm 4:8) is the writer's own thematic choice based on the painting's title/mood — explicitly not presented in the post as Agata's stated inspiration, since the catalog carries no such claim.
- Verified no prior post has used Psalm 4:8 (checked via repo-wide search across all research.md files).
