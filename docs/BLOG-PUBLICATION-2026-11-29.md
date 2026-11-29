# Weekly article resumed: 29 November 2026

## Scope and dates

Resumed the existing draft PR #14 rather than creating a duplicate article. Remote main was still 62c46a3 and the live archive's latest article was the 13 November office guide. No other open article PR was found. Browser access is available again, resolving the earlier quality-gate blocker.

This run publishes at most one article. It does not backfill an additional dated article for 20 November or 27 November. The retained draft was prepared on 20 November; its publication candidate uses **29 November 2026**, the actual Europe/London date, for both date and updated fields. Source moved from docs/drafts/ to src/blog/posts/2026-11-29-end-of-tenancy-cupboards-wardrobes.md.

Topic: **Move-Out Cleaning: What About Cupboards and Wardrobes?** End-of-tenancy storage-interior scope, emptying responsibilities, maintenance/disposal boundaries and a practical checklist. 864 body words; 141-character description. Related guides, service link and quote CTA included. No invented statistics, customer work, credentials, prices, guarantees, health or legal claims. Existing brand/layout/privacy controls and unrelated original-checkout changes preserved. No dependency or application-code changes.

## Image provenance

Original built-in generated illustration retained from the draft; exact prompt and source identifier are recorded in BLOG-PUBLICATION-2026-11-20.md. Asset: assets/images/blog/end-of-tenancy-cupboards-wardrobes.webp, **1600 × 900, 114,216 bytes**. Optimised WebP visually re-inspected this run; descriptive alt text and existing AI-generated editorial illustration caption retained. No customer imagery or private information used.

## Verification

- Complete existing npm test passed: **38 tests, 0 failures**, now including the published candidate's metadata, indexable output and collection assertions. No tests weakened.
- Additional root-relative article links resolve against built output, including extensionless HTML routes. New slug included in archive, sitemap and RSS. Actual date and image disclosure confirmed.
- Connected Chrome article and archive checked at 1440 × 1000 and 390 × 844: no horizontal overflow, one H1 per page, no broken loaded images; mobile table width 351 pixels. Desktop/mobile screenshots visually inspected and article body checked at mobile width. Existing cookie banner/contact bar unchanged. Viewport reset and preview tab closed.
- Final diff review limited to article, cover and provenance/publication notes. GitHub and Cloudflare preview checks must pass before normal merge, without bypass. Actual preview, merge and production verification evidence will be recorded in PR #14 after those steps, not claimed in advance.

## Rollback

Revert the content merge through a new PR and let Cloudflare Pages rebuild. No forms, analytics, pricing, operational portal or unrelated user changes are included.
