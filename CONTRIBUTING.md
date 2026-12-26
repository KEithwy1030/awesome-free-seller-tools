# Contributing

Thanks for helping keep this list useful for indie and cross-border sellers. The bar is practical, verified information—not promotion.

## What belongs here

- Tools that are genuinely usable on a free tier by a small seller (storefront, funnels/email, print-on-demand, market data, analytics, SEO, infrastructure, back-office).
- Every tool must have an official pricing/limits URL and exact limits checked on a date you actually verified them.
- Non-affiliate tools must remain the majority of the list.

## What does not belong here

- Paid-only tools, trial-only tools presented as free, or tools with no public free-tier details.
- Affiliate links other than the approved IndieSellerStack shortlinks (see below).
- Sales copy, superlatives, income/traffic promises, fake reviews, ratings, testimonials, or invented search volumes.
- Internal business details, commission rates, personal contact details, or credentials.

## Entry format

Add a `### Tool Name` section under the best category. Keep the same fields:

1. **What it does:** one or two plain sentences.
2. **Free tier & hard limits (checked YYYY-MM-DD):** exact quotas and caps from the official page, with the official link(s). Say "no published cap" when the vendor doesn't state one—don't guess.
3. **Fits / skip:** who should use it and who should skip it.
4. **Workflow note:** one concrete configuration or usage pattern.
5. **Pitfall:** one real limit or failure mode; label a hands-on pitfall accurately.
6. **Hands-on:** `Early testing` (account opened, workflow unfinished), `Live use` (you ran it and can describe the test), or `Untested by us` (official docs only—no hands-on claim).
7. **Links:** official pricing/docs, optional IndieSellerStack review, and—if applicable—the approved affiliate shortlink with `src=github` and a `†` marker.

## Affiliate links and disclosure

- Raw affiliate URLs are not allowed in this repository. Approved affiliate links must use `https://go.indiesellerstack.com/<slug>?src=github`.
- Affiliate links are limited to approved partners; don't add a new affiliate program without agreement from the maintainer.
- No brand-keyword bidding, coupon/incentivized traffic wording, or commission-rate figures.
- The affiliate disclosure stays as one line of small print at the bottom of README. Don't add per-entry calls to action or promotional claims.
- Most entries should remain non-affiliate.

## Before opening a pull request

- [ ] Re-check every new or changed limit on the vendor's official page and update `checked YYYY-MM-DD`.
- [ ] Include the official source URL; no guessed quotas or invented volumes.
- [ ] Label hands-on status honestly (`Early testing`, `Live use`, or `Untested by us`).
- [ ] Keep the tone factual and low-ad; remove superlatives and income/traffic promises.
- [ ] Confirm no secrets, tokens, private keys, `.env` content, internal business details, or personal emails are included.
- [ ] Use only approved `go.indiesellerstack.com` shortlinks with `?src=github` for affiliate links, and keep non-affiliate entries in the majority.
- [ ] Verify the README still renders cleanly in Markdown.

By contributing, you agree that your contributions are licensed under the MIT License used by this repository.
