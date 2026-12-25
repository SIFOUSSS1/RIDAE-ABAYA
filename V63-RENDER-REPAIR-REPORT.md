# RIDAE ABAYA V63 — Render repair report

## Root cause found
The bundled `data/admin-data.json` contained only two products, while the exported storefront contained four other product detail pages linked from the homepage (`ensemble-sofia`, `abaya-cape`, `manteau-cachemire`, and `untitled-15-dec-at-23-00`). The cart script resolves the product from `/api/storefront` by the current product slug. Those four pages therefore could not resolve a local product record, and the add-to-bag flow could not add them to the cart.

The exported Shopify product pages also did not contain a usable local HTML product form. The local cart script only creates that form when it can resolve the product from the local catalog.

## Changes made
- Added the four missing exported products to `data/admin-data.json`, preserving the two existing admin catalog products.
- Reused each product's embedded product JSON for title, slug, price, image, and available variants.
- Mapped images to local `/cdn/shop/files/...` paths already included in this ZIP.
- Added available color/size combinations to each product record.
- Updated the local cart script to validate selected variants and include the selected variant title in the cart line.
- Updated order API validation to reject unavailable color/size combinations.
- Updated package version to 63.0.0.
- Kept Render Blueprint settings: Node, Frankfurt, Starter, persistent disk mounted at `/var/data`.

## Checks performed
- `npm run check`: passed.
- Node server startup: passed.
- `GET /`: HTTP 200.
- `GET /cart`: HTTP 200 and includes the local cart script.
- `GET /storefront-cart.js`: HTTP 200.
- `GET /api/storefront`: HTTP 200 and returns six products (the original two plus four restored exported products).
- All four exported product detail routes: HTTP 200.
- Test order using an available variant: HTTP 201.
- Test order using an invalid color: HTTP 400 as expected.
- Product image files referenced by the restored catalog are present in the package.

## Not claimed as tested
- A real browser click-through of add-to-cart and checkout was not run because a Chromium browser binary is not available in this environment.
- Live Render deployment, Render persistent-disk behavior, and the deployed domain were not changed or verified from this environment.
