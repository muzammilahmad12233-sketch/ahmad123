# RedMart Superstore — Website + Admin Panel

A fully responsive eCommerce storefront and a separate Admin Panel, built with
plain HTML, CSS and JavaScript (no frameworks, no build step).

## How to run it

Because the pages use `fetch`-free local storage only, you can open `index.html`
directly in a browser. For the smoothest experience (and so relative links
behave exactly like a real deployment), serve the folder locally instead:

```bash
# from inside this folder
python3 -m http.server 8080
# then open http://localhost:8080
```

Deploy it anywhere that serves static files (Netlify, Vercel static, GitHub
Pages, any shared host) — no server-side code is required to run it.

## Folder structure

```
index.html            Homepage (hero slider, categories, featured products)
products.html          All products, with category filter, search & sorting
product-details.html   Single product page (gallery, zoom, specs, related)
cart.html              Shopping cart (qty, coupon code, WhatsApp checkout)
favorites.html         Saved / wishlist products
offers.html            Only currently live discounted products
about.html             Editable About page
contact.html           Contact form, info, map, branches
css/style.css          Storefront styles (red/white theme)
js/store.js            Shared "database" — localStorage-backed CMS layer
js/site.js             Renders header, nav, announcement bar, footer
js/product-card.js     Shared product card + cart/favorite wiring
admin/index.html       Admin Panel (not linked from public navigation)
admin/style.css        Admin Panel styles
admin/script.js        Admin Panel logic (all managers)
```

## Admin Panel

Open `admin/index.html` directly (it is intentionally not linked anywhere in
the site navigation).

- **Demo login:** username `admin`, password `admin123`
- This is a **client-side-only** demo login for convenience while there's no
  backend. Do not rely on it for a real deployment — see "Connecting a real
  backend" below.

From the Admin Panel you can manage://
- Products (images, price, discount, offer window, specs, stock)
- Categories (add/edit/hide/delete/reorder)
- Hero Slider (slides, images, headings, buttons)
- Announcement bar (text, colors, speed, on/off)
- Navigation buttons (add custom links, show/hide, icons)
- Footer (address, socials, map)
- About page, Contact page
- Store locations / branches
- Store settings (name, logo, theme color, WhatsApp number, currency, delivery charge)
- Backend Connection (placeholder fields for a future database — see below)

Every change is saved instantly and reflected on the live site because both
the storefront and the Admin Panel read/write through the same `SS` object
in `js/store.js`.

## How data currently persists

There is no server yet. All content (products, categories, settings, cart,
favorites, etc.) lives in the browser's `localStorage`, seeded from sensible
defaults the first time the site loads. This means:

- Changes made in the Admin Panel are visible immediately in the same browser.
- Data is **per-browser**, not shared across visitors/devices — a customer's
  cart and favorites are theirs alone, which is normal; but admin edits to
  products/settings will only show on the same browser/machine unless you
  connect a backend.

## Connecting a real backend later

The whole site was intentionally written so that **only `js/store.js` needs to
change**. Every page calls functions like `SS.getProducts()`, `SS.upsertProduct()`,
`SS.getSettings()`, etc. — none of them talk to `localStorage` directly. To go
live with a real database:

1. Stand up an API (REST or GraphQL) with endpoints for products, categories,
   slides, nav, footer, about, contact, branches, settings and orders.
2. In `js/store.js`, replace the body of each function with a `fetch()` call
   to your API instead of reading/writing `localStorage`.
3. Fill in real credentials on the Admin Panel's **Backend Connection** page
   once your API/database is ready (those fields are stored but intentionally
   unused today — they're a placeholder for that migration).
4. Replace the demo Admin login with real server-side authentication.

## Notes & intentional simplifications

- Checkout is stubbed: the "Proceed to Checkout" button explains that payment
  processing needs a backend; "Order via WhatsApp" works today and sends the
  cart contents as a pre-filled WhatsApp message.
- The only working coupon code in the demo is `SAVE10` (10% off), hardcoded in
  `cart.html` for demonstration — a real coupon system belongs in the backend.
- Category "drag to reorder" is implemented as up/down buttons for reliability
  across all browsers/devices instead of native drag-and-drop.
- Product images are linked to Unsplash placeholder URLs — swap them for your
  own product photography via the Admin Panel's image URL fields.
