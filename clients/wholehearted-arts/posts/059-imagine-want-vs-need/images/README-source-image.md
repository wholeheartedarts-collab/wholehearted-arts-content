# Image source note — Post 059 ("Imagine")

No `chosen_images` field exists for this catalog entry (no Studio Collection
entry currently has one — only Atelier entries have been through the
human/Claude photo-review pass as of this run). Per the run instructions,
used `primary_image_url` for both LinkedIn and Instagram and flagged this
explicitly rather than guessing or asserting it's a styled room mockup.

Source URL (landscape, 2500x2172px):
https://images.squarespace-cdn.com/content/v1/5b412dba5ffd201a3f9205e4/1679062509748-81JDTBR894M6LBG8M21J/257FE787-F07F-43B5-8307-3FCF065721A0

Local download/crop to the style-guide's per-platform dimensions (LinkedIn
1200x627, Instagram 1080x1350) was attempted once via curl and failed:
`CONNECT tunnel failed, response 403` against images.squarespace-cdn.com —
same CDN-egress block documented in prior runs' status.json history. Per
instructions, this was not retried. The raw URL was passed directly to
Buffer for both platforms; Buffer's own servers fetch the image
independently of this sandbox.

No image file is saved in this `images/` folder for this run — there is
nothing to crop or version locally. If a human later wants a
platform-cropped version, this source URL plus the style-guide.json
placeholder is the starting point.
