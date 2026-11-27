# Edifier Pakistan: storefront modernisation

**Client:** Edifier Pakistan (official Edifier channel in Pakistan), through NexumFocus\
**Role:** Shopify developer and UX engineer · audit, design, theme engineering, QA, campaign creative\
**Platform:** Shopify (Horizon 4 theme), Liquid, HTML, CSS, JavaScript, Shopify CLI\
**Period:** Sept 2026 to present · **Status:** Active development. The redesigned theme went live on 27 Nov 2026; further work is in progress.

> Figures here describe the work, not commercial outcomes. No traffic, conversion or sales numbers are claimed.

## The problem
The store had grown page by page. A baseline audit in October 2026 found:
- no homepage H1 and no structured data on the home and collection pages;
- duplicate collection headings and category pills that pointed to the wrong pages;
- menus that opened single products instead of categories;
- product images without alt text, and inconsistent card imagery;
- legacy URLs from the earlier WordPress site returning 404.

## Approach
1. **Audit first.** A combined SEO, GEO (generative engine optimisation) and conversion review, scored against a written rubric, with a prioritised 30/60/90-day roadmap.
2. **Never edit the live theme.** Every change was built in a separate, unpublished development theme and pushed file by file with the Shopify CLI. Each theme was backed up before work started.
3. **Small, reviewable iterations:** navigation, collections, product pages, homepage, imagery, performance. Each was checked at 360, 390, 430, 768, 1024 and 1440 px before the client reviewed it.
4. **Change register.** Every change carried an ID, a priority (P0 to P3), its files and a rollback note. Store-wide changes (tags, collections, redirects) waited for the owner's written approval.
5. **The client publishes.** The owner made the final publish click; a full backup theme was kept for rollback.

```mermaid
flowchart LR
  A[Live theme] -->|read-only pull + backup| B[Dev theme]
  B -->|iterate · test 6 widths| C[Client review]
  C -->|approved| D[Owner publishes]
  C -->|changes| B
  D --> E[Backup kept for rollback]
```

## What I built (custom theme work, described, not published)
| Area | Delivered |
| --- | --- |
| Navigation | Category mega menus, mobile drawer with focus trap, clearer labels (Speakers, Headphones, Earbuds & Earphones) |
| Categories | Ten automated collections (studio monitors, 2.1 systems, bookshelf, portable, TV & home theatre and more), a category explorer and a "Shop by Category" grid |
| Collection pages | Single H1, intro copy per category, guide and FAQ blocks with JSON-LD, consistent product cards |
| Product pages | Buy box with delivery, warranty and payment facts taken from store policy; spec sheets and FAQs; product spotlight section |
| Homepage | Rebuilt sequence: hero, categories, favourites, product spotlight, shop by use, new arrivals, comparison table, experience centre, reviews, guides and FAQ. Page height cut from about 10,100 to 5,300 px in the first rebuild |
| Imagery | Thumbnail system (clean cut-out first, lifestyle on hover), alt-text fallback, image guidelines |
| Performance | Deferred motion CSS, unused CSS moved out of the critical path, lighter phone hero video |
| Campaigns | Product-focused advertising creative and a seasonal sale theme (embargoed until launch) |

## Before and after

**Homepage**

| Before (Oct 2026) | After (live, 28 Nov 2026) |
| --- | --- |
| <img src="screenshots/before-home-desktop.jpg" alt="Previous Edifier Pakistan homepage with a full-width video hero and basic navigation"> | <img src="screenshots/after-home-categories.jpg" alt="Redesigned homepage Shop by Category section with category tiles and a featured product"> |

**Collection page**

| Before | After |
| --- | --- |
| <img src="screenshots/before-collection-desktop.jpg" alt="Previous speakers collection page"> | <img src="screenshots/after-collection-desktop.jpg" alt="Redesigned collection page"> |

**Mobile**

| Before | After: categories | After: product page |
| --- | --- | --- |
| <img src="screenshots/before-home-mobile.jpg" width="240" alt="Previous mobile homepage"> | <img src="screenshots/after-home-mobile-categories.jpg" width="240" alt="Redesigned mobile category grid"> | <img src="screenshots/after-product-mobile.jpg" width="240" alt="Redesigned mobile product page"> |

## Selected sections (live)
<img src="screenshots/after-home-spotlight.jpg" alt="Product spotlight for the Edifier S300 with specs, price and buy buttons">
<img src="screenshots/after-home-favourites.jpg" alt="Edifier Favourites product grid with category tabs">
<img src="screenshots/after-home-arrivals.jpg" alt="Shop by use and New arrivals sections">
<img src="screenshots/after-home-why-buy.jpg" alt="Why buy from edifier.pk comparison table">
<img src="screenshots/after-product-desktop.jpg" alt="Redesigned product page on desktop">

## Engineering practices
- Shopify CLI pushes scoped with `--only` to one development theme ID; the live theme was never pushed to directly.
- Read-only backups of all 15 store themes, with file counts checked against the CLI pull log.
- Theme Check kept at the live baseline (no new errors).
- Headless-Chrome screenshot and contrast tooling for repeatable QA at six widths.
- Client rules encoded as constraints: no stock wording, no product counts, Title Case labels.

## What's next
- PageSpeed fixes on the live theme (mobile LCP, product-page layout shift).
- Legacy URL redirects (waiting for approval).
- Product metafields for specs and collection filters.
- 12.12 campaign theme launch.

<sub>Edifier is a trademark of its owner. Screenshots are of the public website edifier.pk.</sub>
