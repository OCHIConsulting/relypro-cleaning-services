# Weekly article: 11 December 2026

## Scope and review

- Remote main 266270a and live archive both identified the 4 December mid-stay guide as latest. No open PR or matching post existed for this slot. Actual Europe/London date used, no backdating.
- Clean isolated content worktree, branch automation/blog-2026-12-11. Original dirty website/portal checkout untouched. Repository workflow and October catch-up instructions reviewed; no AGENTS.md found in the worktree or parent.
- Household rotation: **Christmas Guests Arriving? Prioritise These Cleaning Tasks**. 939 body words, 149-character description, practical room table and final-day checklist, two related articles, service link and quote CTA.
- No new prices, availability promises, guarantees, statistics, customer stories or legal/health claims. Practical recommendations only; appliance extras and requested dates require agreement. Existing templates, consent, analytics, forms and brand unchanged.

## Original image provenance

Built-in image-generation skill/tool. No customer data or source photograph supplied. Generated source exec-9f21f318-f81e-4096-9998-fd895afc6cd9.png visually inspected. Pillow optimisation produced assets/images/blog/cleaning-before-christmas-guests.webp, 1600 x 900, 127,572 bytes. Descriptive alt text and existing AI-generated editorial illustration caption included.

Prompt: “Use case: photorealistic-natural. Asset type: original landscape 16:9 editorial cover for RelyPro Cleaning Services blog. A realistic modest British family dining room prepared for Christmas visitors, a clean wooden table set simply for four, tidy adjacent living room, a few restrained evergreen decorations, soft December daylight, green cushions and cream walls. Emphasis on clear usable dining surfaces and welcoming uncluttered space, not luxury staging. Natural photographic textures, calm premium editorial composition suitable for 1600x900 crop. No people, text, logos, watermarks, private documents or suggestion this is a real customer property.”

## Quality evidence

- Complete npm test after cover creation: 38 passed, zero failed. Initial pre-cover run correctly failed the missing-image gate; no tests changed or weakened.
- All article root-relative links resolve in built output, including extensionless quote route. New slug present in archive, sitemap and feed.xml.
- Cloudflare preview https://23bec7c6.relypro-cleaning-services.pages.dev reviewed in connected Chrome at 1440 x 1000 and 390 x 844. Article and archive: one H1, no document overflow; no broken loaded images. Mobile article table 351px. Desktop/mobile article and mobile archive screenshots inspected. Essential-only consent selected; analytics not enabled. Viewport reset and temporary tab closed.
- Initial GitHub build and Cloudflare preview checks both passed. Final documentation commit requires checks again before normal merge. PR #16 records final merge and production evidence; this note does not pre-claim production.

## Rollback

Production follow-up: a request to the new cover before deployment cached the site's HTML fallback at the original asset URL (HTTP 200, text/html, 30-day asset cache). Article/archive/sitemap/feed served the correct new content after deployment, but the cover did not. A fresh sibling asset name, assets/images/blog/cleaning-before-christmas-guests-v2.webp, avoids that poisoned cache without account-level cache purging or unrelated cache-policy changes. Same inspected image, dimensions and bytes. The original file is retained; only the versioned URL is referenced. The existing image-name test initially rejected an alternative basename; it now permits only a slug-matching basename with an optional numeric -vN suffix. Existence, uniqueness, alt text, source/build checks and size limits remain enforced. Verify the fresh production asset only after the follow-up deployment succeeds.

Revert the content-only merged PR through a new PR and let Cloudflare rebuild. Removes only this article, its cover and this note. No operational, pricing or portal changes.
