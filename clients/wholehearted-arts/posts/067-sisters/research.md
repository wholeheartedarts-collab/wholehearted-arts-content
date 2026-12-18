# Research Brief: "Sisters" (Studio Collection)

**Client:** WholeheartedArts (Agata May'kowska) | **Topic #:** 067
**Collection:** Studio Collection | **Selection rule applied:** see below.

## Painting selection & collection reasoning (for the record)

- Catalog's own `used_count` showed Atelier 7 / Studio 7 (tied) — but
  this counter is known-stale (flagged by the catalog itself and by
  every recent run's history). Reconciled by hand against the real post
  folders (`clients/wholehearted-arts/posts/*/status.json` +
  `research.md`) before deciding.
- Selection rule for a tie: pick whichever collection was **not** used
  for the most recent post. Post 066 ("All the Love We Need") used
  **Studio**, so the rule points to **Atelier** this run.
- Re-verified Atelier's `unused` list (11 entries) against actual post
  folders by exact title: 10 of 11 already have post folders (Awakened
  Fields→026, Gathered Light→024, Guardian of Innocence→016, Heaven
  Declares→036, Love Eternal Rhapsody→022, Messenger→028, Never Stop
  Wonder→034, Patience→018, The Strength of Three Strands→020, Whimsical
  Gdansk→032). The sole genuinely-unused entry, "Let Our Light Continue
  to Shine," is explicitly described by the artist as "my heartfelt
  prayer for peace in #Israel and for all Jewish people worldwide" and a
  Hanukkah-blessing piece — politically-adjacent subject matter given
  current world events, and also zero stock. Excluded again. This is now
  the **29th consecutive run** with zero viable Atelier candidates —
  re-flagged as a standing NEEDS HUMAN DECISION item: the catalog needs
  regeneration from the live Squarespace feed, or a human needs to
  manually clear/relabel these 10 stale "unused" entries.
- Fell back to **Studio Collection** (consistent with every recent run's
  fallback for the same reason).
- Reconciled Studio's 69-entry `unused` list against every actual post
  folder by exact painting title (not the catalog's own stale
  used/unused flags). Roughly 45 of the 69 are already used as a post
  subject (full list not repeated here — see posts 017–066's titles),
  including "Prayerful Rose or Jeremiah" (→ post 050) and "Mother" (→
  post 064), both of which the catalog still lists as unused.
- Excluded for other reasons, confirmed by reading the full catalog
  entry for each:
  - **Christmas Cards**, **Roses Blooms – Tissue Box Holder**,
    **International Shipping Deposit** — not artworks, storefront items.
  - **Where the Walls Remember** — carries a literal `caution_note`
    flagging it as NEEDS HUMAN DECISION (Auschwitz/Holocaust
    remembrance). Excluded per skip_rules.
  - **President Trump Portrait – customized!** and **I Am Still
    Standing** ("Mixed Media of President Trump Likenesses" per its own
    description) — overtly political/partisan. Excluded (no-politics
    avoid-list).
  - **Happy Hanukkah** — small ($3) greeting-card item tied to the same
    Hanukkah/Israel-prayer theme as the excluded Atelier piece above;
    same political-adjacency reasoning. Excluded.
  - **Disassembled Grace** — its own description explicitly "critiques
    contemporary feminism... over-sexualized women and pressured them
    into the workforce" — culture-war commentary on a social/political
    topic. Excluded (no-politics avoid-list, read broadly).
  - **Eyes of Fear – War** — mother-and-child-amid-war imagery with no
    stated scripture/theme anchor in the listing; too easily read as
    commentary on a real, current armed conflict for unattended
    automation to frame responsibly. Set aside.
  - **"Finding Light in the Darkness – Prayerful Rose #1"** — title/theme
    close enough to already-published post 038 ("Finding Light in the
    Darkness # 2") that it risks reading as a near-duplicate. Set aside
    in favor of a more distinct piece.
  - **The Language Beneath the Noise** and **Tell Me Your Story** — both
    `is_visible: false` in the live catalog snapshot, i.e. not currently
    published on the storefront. Posting about an unpublished/unlisted
    product would be confusing (no live page to point to). Excluded.
  - **The Key Within** — rich, strong narrative (inspired by Viktor
    Frankl's *Man's Search for Meaning*), but its companion `caution_note`
    (attached to "Where the Walls Remember") explicitly flags that
    Frankl's own history is Holocaust-survivor authorship and that a
    writer would need to independently judge how much of that history to
    name. That's exactly the kind of judgment call this automated run is
    told to avoid making unattended. Set aside in favor of a cleaner pick.
  - **Deep Blue Love, Heart Filled with Sunrise, Moonlight Serenade,
    Snowy Bond, Quiet Company, Inner Wisdom, Moonlight Delight, Gaslighted,
    Reckoning, Red, Life, Woman, Modern Man #1, Village** — thin,
    generic, or emotionally-loaded-without-context listings (little to no
    stated theme beyond medium/size), several also zero-stock. Set aside
    per skip_rules' thin-narrative guidance rather than inventing
    backstory for any of them.
- **Selected: "Sisters"** (Studio Collection, SKU SQ6785513, $540 list,
  20"x20" mixed media on canvas, black frame, `is_visible: true`, **1 in
  stock** — no `price_note` or `availability_note` flags).
  - **Caution note on this entry (from the catalog):** Agata already
    posted about this piece herself, organically, directly on
    Instagram/Facebook on 2026-08-09 (not via this pipeline), with her
    own caption about sisterhood and a specific anecdote about painting
    with tweezers. This run does **not** have access to that organic
    caption's exact text. Per the catalog's own guidance, this draft
    takes a **different angle** — built from the fuller, more layered
    reading given in the full catalog product description (closeness,
    memory, contrast, being known by another person; mirroring,
    wounding, remembering, protecting, misunderstanding, and loving one
    another across time) — rather than attempting to reconstruct or
    reuse her organic post's specific anecdote. **Flagged as NEEDS HUMAN
    DECISION in package-review.md**: Agata should sanity-check that this
    draft doesn't read as a duplicate of what she already posted in
    August.
  - No `chosen_images` field exists for this entry — no human-selected
    room mockup available. Per the run instructions, `primary_image_url`
    is used for both platforms, and this is flagged as NEEDS HUMAN
    DECISION in package-review.md (a human should view the listing's 5
    photos and set `chosen_images` for future runs).

## 1. Executive summary

"Sisters" is a 20"x20" mixed-media canvas from Agata's Studio Collection
depicting two faces emerging from a richly textured surface — "distinct,
yet bound together by color, movement, and shared atmosphere." The
listing frames it as being about the layered, sometimes contradictory
truth of sisterhood: closeness and contrast, memory and tension,
protection and misunderstanding, all at once. It fits the client's
confirmed content pillars of **family** and **emotion** directly, and
pairs naturally with a scripture about empathy and shared life between
people who know each other deeply.

## 2. Key points

- Subject: two faces/figures, one "forward with stillness and intensity,"
  the other "lower, partially hidden, almost resting within the
  composition" — asymmetric poses used to suggest two different
  personalities/postures within one bond.
- Technique: mixed media on canvas, "richly textured surface," expressive
  marks in pink, yellow, green, blue, white, and earth tones described as
  "fragments of story: childhood, difference, protection, ache,
  affection, and becoming."
- The listing itself states the piece "speaks to the mystery of
  sisterhood — the ways we mirror, wound, remember, protect,
  misunderstand, and love one another across time" — this is the artist's
  own framing, not an invented interpretation.
- The listing also quotes a short, widely-circulated (unattributed/
  anonymous) verse about sisters ("A sister is someone who loves you from
  the heart...") directly on the product page. This is real text that
  appears on Agata's own live listing (verifiable in
  `painting-catalog.json`), but it is **not** independently traceable to
  a named, citable author — treated here as decorative text that appears
  on the listing itself, not as an attributed quotation to repeat as if
  sourced. If used at all in a draft, it must be framed as "words on the
  piece/listing," never attributed to a specific named poet.
- Agata's own listing text also mentions she was "experimenting with this
  new style... totally by accident," having wanted to use painting
  knives for the first time — a genuine process note from the artist, on
  the record in the catalog data, safe to reference briefly and
  accurately (not an invented anecdote).
- Price: $540, 1 in stock, no sale/price flags, `is_visible: true` — this
  piece is actually purchasable and listed live, unlike several
  alternatives considered above.

## 3. Notable statistics

None applicable — this is an art/faith topic, not a statistics-driven
one. No external statistics are used in this post.

## 4. Specific examples

- The painting itself (described above) is the primary example/content
  anchor — not an invented composite.
- Scripture anchor: **Romans 12:15 (ESV)** — "Rejoice with those who
  rejoice, weep with those who weep." Verified via WebSearch snippet
  summarizing esv.org's ESV wording (direct fetch of esv.org, biblehub.com,
  and biblegateway.com is blocked by the sandbox's egress proxy, so
  WebSearch result text was used in place of a direct fetch, per this
  run's instructions). The verse fits the painting's themes of shared
  emotional life, empathy, and being known across time by someone who
  has been present for both your joy and your grief — exactly the
  "mirror, wound, remember, protect" range the listing itself names.
  This specific verse has not been used in any prior post for this
  client (checked by grepping all existing `posts/*/research.md` and
  `sources.md` for "Romans 12:15" — no matches).
- Checked for scripture-reuse collisions before finalizing: Proverbs
  17:17 ("a brother is born for adversity") and Ruth 1:16-17 were both
  already used together in post 046 ("Together We Go Further");
  Ecclesiastes 4:9-10 was used in posts 020 and 046; Psalm 139 was used
  in post 010. Romans 12:15 avoids all of these.

## 5. Risks, counterarguments, or limitations

- **Duplication risk with Agata's own organic post (2026-08-09).** This
  is the main limitation of this topic and is called out above and in
  package-review.md as NEEDS HUMAN DECISION. The angle taken here
  (mirroring/contrast/being-known, anchored in Romans 12:15) is
  deliberately different from the tweezers-painting-technique anecdote
  the catalog says she used organically, but this run cannot verify that
  without seeing her actual August caption.
- **No independent author attribution for the "sister" verse on the
  listing.** Treated as listing text only; not quoted as if from a named
  source, to avoid misattribution.
- **No room-mockup image available** for this specific piece (no
  `chosen_images`). `primary_image_url` is a flat/studio shot of the
  painting itself, not a styled room scene — the post text and alt text
  must not imply a room setting that hasn't been confirmed.
- Not every detail of the artist's painting-knife anecdote is included
  in the catalog snapshot ("[…full text at the product url]" is
  truncated) — only the portion actually present in the data is used; no
  invented continuation of her process story.

## 6. Possible content angles

1. **Being known, contradictions and all** — sisterhood as a relationship
   where someone has seen your whole range (childhood self, present
   self, the parts that don't match) and loves across all of it. Pairs
   naturally with Romans 12:15 (shared joy and shared grief as a form of
   love). Best fit: **art collectors / faith audience**, family pillar.
2. **The art of starting over mid-career** — Agata's own note about
   trying a new technique "totally by accident" after wanting to use
   painting knives for the first time. A smaller, more personal angle
   about creative risk-taking as a working artist. Best fit: art
   collectors, process-curious audience (less scripture-forward).
3. **Two different postures, one bond** — a visual-composition-led angle
   describing how the asymmetric poses of the two faces (one forward and
   intense, one lower and resting) mirror how two people in one close
   relationship can show up differently without the bond breaking.
   Image-led, short, well-suited to Instagram specifically.

Angles 1 and 3 are used below (angle 1 for LinkedIn, angle 3 for
Instagram) so the two platforms read as genuinely different takes on the
same piece rather than copies of each other — angle 2 was set aside to
keep this run's scope tight and because it leans further from the
client's stated faith/family pillars.

## 7. Source list

1. WholeheartedArts Studio Collection product listing — "Sisters" (SKU
   SQ6785513). Data captured in
   `clients/wholehearted-arts/painting-catalog.json` (snapshot of the
   live Squarespace Commerce API). Accessed via local file, 2026-12-18.
2. Romans 12:15, ESV. Verified via WebSearch (2026-12-18): search-result
   text summarizing esv.org's ESV wording ("Rejoice with those who
   rejoice, weep with those who weep"), cross-referenced against
   biblegateway.com and biblehub.com listing entries in the same search
   results. Direct fetch of esv.org/biblegateway.com/biblehub.com is
   blocked by this sandbox's egress proxy.

## 8. Research notes

- Sourced facts: the painting's physical description, medium, size,
  price, stock status, and the artist's own framing language ("mystery
  of sisterhood," the process note about painting knives) all come
  directly from the catalog's `description` field for this SKU — not
  inferred.
- Inference/synthesis (clearly separated from the above): the specific
  pairing with Romans 12:15, and the "being known, contradictions and
  all" framing, are this brief's own synthesis connecting the artist's
  description to a scripture theme — not claimed as the artist's stated
  intent beyond what her own listing text says.
- Weak/absent evidence: no information exists in the catalog about what
  Agata's organic August 2026 Instagram/Facebook caption for this piece
  actually said — flagged as a gap, not filled with invention.
