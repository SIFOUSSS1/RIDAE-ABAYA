# RIDAE ABAYA V63 — Render deployment

This project is a Node.js web service (not a static site). The V63 includes the repaired storefront catalog mapping, local product-page add-to-bag form, variant availability checks, and a syntax-check script.

## Deploy
1. Extract this ZIP and upload the CONTENTS of this folder to the root of your GitHub repository (so `package.json`, `server.js`, `render.yaml`, `index.html`, and `data/` are at repository root).
2. In Render, choose **New + → Blueprint** and connect the repository.
3. Render reads `render.yaml`. The Blueprint uses the Frankfurt region and a Starter web service with a 1 GB persistent disk.
4. Set the prompted `ADMIN_PASSWORD` secret in Render. Use a unique password of at least 10 characters.
5. Deploy. The store opens at the Render URL; the admin page is at `/admin`.

## Persistence
`DATA_DIR` and `UPLOAD_DIR` point to `/var/data`, which is the attached persistent disk.
On the first boot, existing bundled `data/admin-data.json` and `uploads/` files are copied to that disk if it is empty. Later deploys keep the disk data.

## Secrets
The supplied `.env` file was intentionally excluded. Configure secrets in Render → service → Environment.
Optional Meta variables (`META_PIXEL_ID`, `META_CAPI_ACCESS_TOKEN`) can be added there if needed.

## Important
- Persistent disks require a paid Render service. Do not switch this Blueprint to the free plan if you need orders, admin changes, or uploaded images to survive restarts/deploys.
- Back up store data regularly using the admin backup feature.

## V63 repair notes
- Added the four exported product pages to the local catalog because the original JSON seed contained only two products. This mismatch prevented the product-page cart handler from resolving those products.
- Added local product records using the product JSON embedded in the exported product pages, including local image paths, prices, available colors/sizes, and variant combinations.
- Product pages can now render a local Add to bag form when the exported Shopify page has no usable local form.
- Cart add and order submission reject unavailable color/size combinations.

## V62 repair notes
- Loads the bundled storefront cart module on public pages, including `/cart`, product pages, and the homepage.
- Avoids loading the cart module twice on the wishlist page, where its bundled asset is already present.
- `npm run check` validates the server and JavaScript bundles that are actually included in this export.
