# Publish Instructions — BFFence
**Post:** Frost Depth and Fence Posts in Oakland County: What 42 Inches Below Grade Actually Buys You — and Why a Shallow Hole Shows Up Three Winters Later
**Date:** 2026-12-12
**Slug:** `2026-12-12-frost-depth-fence-posts-oakland-county`
**Live URL:** https://bffence.com/blog/2026-12-12-frost-depth-fence-posts-oakland-county/

---

## 1. Files to Publish
Push these four files to `public/blog/2026-12-12-frost-depth-fence-posts-oakland-county/` in the `AgenticPortfolioX/BFFence` repo:

| File | Source |
|---|---|
| `final.md` | `blog_final/final.md` |
| `feature_image.png` | `blog_images/feature_image.png` |
| `schema.json` | `schema/schema.json` |
| `publish_instructions.md` | this file |

The folder name is the URL. Do not rename it.

## 2. Frontmatter (already set — do not edit)
- `title`: Frost Depth and Fence Posts in Oakland County: What 42 Inches Below Grade Actually Buys You — and Why a Shallow Hole Shows Up Three Winters Later
- `date`: 2026-12-12
- `category`: BF Fence
- `author`: BFFence
- 5 keys, opening `---` at byte 0. The build reads this for `<title>`, meta description, canonical and Article JSON-LD.

## 3. Build Behavior
`npm run build` runs `scripts/build-static.mjs` first. It regenerates the post page, `/blog/index.html`, `sitemap.xml`, `feed.xml`, `llms.txt` and site-wide contact details from whatever sits in `public/blog/`. **Never hand-edit those artifacts.**

## 4. Publish Checklist
- [ ] All four files in `public/blog/2026-12-12-frost-depth-fence-posts-oakland-county/`
- [ ] `final.md` starts with `---` (verified: `head -c 3` returns `---`)
- [ ] `category` is `"BF Fence"`, not the pillar name
- [ ] Feature image present, 1280x720 PNG
- [ ] `schema.json` parses as valid JSON with 4 graph nodes: Article, FAQPage, LocalBusiness, Service
- [ ] FAQ count in body = 8 = FAQPage `mainEntity` count (verified by the pipeline)
- [ ] Slug appears in `src/data/blog-posts.json` (field is `id`, not `slug`)
- [ ] Blog Auto-Sync workflow completes and the Pages deploy for head of main shows success

## 5. Post-Publish Verification (plain HTTP, no browser required)
```bash
SLUG="2026-12-12-frost-depth-fence-posts-oakland-county"
curl -s https://bffence.com/blog/$SLUG/ | head -c 400        # article text must appear in raw HTML
for f in final.md schema.json publish_instructions.md feature_image.png; do
  echo "$(curl -s -o /dev/null -w '%{http_code} %{size_download}' -L https://bffence.com/blog/$SLUG/$f)  $f"
done
curl -s https://bffence.com/blog/$SLUG/ | grep -c "<table"     # expect 3
curl -s -o /dev/null -w '%{http_code}\n' https://bffence.com/blog/2026-12-05-backyard-chickens-fence-predator-proof-run-oakland-county/  # control: 200
curl -s -o /dev/null -w '%{http_code}\n' https://bffence.com/blog/2026-12-12-does-not-exist/                                            # control: 404
```

## 6. Internal Links in This Post (all verified 200 on 2026-12-12)
- `/blog/2026-09-12-leaning-fence-posts-michigan-repair/`
- `/blog/2026-10-24-storm-proof-wood-fence-michigan-wind-snow-load/`
- `/free-estimate`

## 7. Notes
- Three GFM tables (soil, depth comparison, post-hole components). Tables render since the 2026-11-28 renderer fix; expect 3 `<table>` elements live.
- No byline line under the H1 (avoids the setext-H2 artifact).
- No em dashes were converted to hyphens — the copy uses em dashes intentionally; the renderer handles them.
- Do not link the legacy `/#blog-post/<slug>` route anywhere.
- Pillar: Local Durability (49-day gap at selection time). Calendar and strategy files for this date live in `strategy/content_calendar/` and `strategy/content_strategy/`.
