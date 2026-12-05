# Publish Instructions — BFFence
**Post:** Backyard Chickens in Oakland County: The Perimeter Fence, the Predator-Proof Run, and the Two Structures That Keep a Michigan Flock Alive
**Date:** 2026-12-05
**Slug:** `2026-12-05-backyard-chickens-fence-predator-proof-run-oakland-county`
**Live URL:** https://bffence.com/blog/2026-12-05-backyard-chickens-fence-predator-proof-run-oakland-county/

---

## 1. Files to Publish
Push these four files to `public/blog/2026-12-05-backyard-chickens-fence-predator-proof-run-oakland-county/` in the `AgenticPortfolioX/BFFence` repo:

| File | Source |
|---|---|
| `final.md` | `blog_final/final.md` |
| `feature_image.png` | `blog_images/feature_image.png` |
| `schema.json` | `schema/schema.json` |
| `publish_instructions.md` | this file |

The folder name is the URL. Do not rename it.

## 2. Frontmatter (already set — do not edit)
- `title`: Backyard Chickens in Oakland County: The Perimeter Fence, the Predator-Proof Run, and the Two Structures That Keep a Michigan Flock Alive
- `date`: 2026-12-05
- `category`: BF Fence
- `author`: BFFence
- 5 keys, opening `---` at byte 0. The build reads this for `<title>`, meta description, canonical and Article JSON-LD.

## 3. Build Behavior
`npm run build` runs `scripts/build-static.mjs` first. It regenerates the post page, `/blog/index.html`, `sitemap.xml`, `feed.xml`, `llms.txt` and site-wide contact details from whatever sits in `public/blog/`. **Never hand-edit those artifacts.**

## 4. Publish Checklist
- [ ] All four files in `public/blog/2026-12-05-backyard-chickens-fence-predator-proof-run-oakland-county/`
- [ ] `final.md` starts with `---` (verified by the pipeline)
- [ ] Feature image present, 1280x720 PNG
- [ ] `schema.json` parses as valid JSON with 4 graph nodes: Article, FAQPage, LocalBusiness, Service
- [ ] FAQ count in body = 8 = FAQPage `mainEntity` count (verified by the pipeline)
- [ ] Blog Auto-Sync workflow completes and the Pages deploy for head of main shows success
- [ ] Slug appears in `src/data/blog-posts.json` (field is `id`, not `slug`)

## 5. Post-Publish Verification (plain HTTP, no browser required)
```bash
SLUG="2026-12-05-backyard-chickens-fence-predator-proof-run-oakland-county"
curl -s https://bffence.com/blog/$SLUG/ | head -c 400        # article text must appear in raw HTML
for f in final.md schema.json publish_instructions.md feature_image.png; do
  echo "$(curl -s -o /dev/null -w '%{http_code} %{size_download}' -L https://bffence.com/blog/$SLUG/$f)  $f"
done
curl -s -o /dev/null -w '%{http_code}\n' https://bffence.com/blog/2026-12-02-fence-easements-septic-utility-lines-oakland-county/   # control: 200
curl -s -o /dev/null -w '%{http_code}\n' https://bffence.com/blog/2026-12-05-does-not-exist/                                          # control: 404
```

## 6. Internal Links in This Post (all verified 200 before deploy)
- `/blog/2026-12-02-fence-easements-septic-utility-lines-oakland-county/`
- `/blog/2026-10-17-dog-proof-fence-oakland-county-michigan/`
- `/free-estimate`

## 7. Notes
- Tables render on BFFence since the 2026-11-28 renderer fix. This post carries three GFM tables; expect 3 `<table>` elements live.
- No byline line under the H1 (avoids the setext-H2 artifact).
- Do not link the legacy `/#blog-post/<slug>` route anywhere.
