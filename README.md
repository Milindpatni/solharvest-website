# Sol Harvest — Website

Official website for **Sol Harvest**, artisanal hot-air dried pineapple chips and fruit garnishes from Jodhpur, Rajasthan.

🌐 **Live site:** https://www.solharvest.in
📸 **Instagram:** [@solharvest.india](https://instagram.com/solharvest.india)

## What's in this repo

| File | What it is |
|---|---|
| `index.html` | The complete website in one file: design, text, product photos, logo and ordering logic. |
| `CNAME` | Tells GitHub Pages to serve the site on `www.solharvest.in`. Delete it if you host somewhere else. |
| `README.md` | This file. |

There's no build step and nothing to install. Open `index.html` in any browser to preview it.

## How ordering works

Customers choose packs in the Shop section and tap **Order on WhatsApp**. A ready-made message with the items, quantities and total opens in WhatsApp, addressed to the Sol Harvest number. Payment and delivery are confirmed in that chat.

## Editing prices, products and contact details

Open `index.html` and search for **`EDIT YOUR DETAILS HERE`** (near the bottom). Everything you'll usually change is there:

```js
const CONFIG = {
  whatsapp:  "919351196870",     // country code + number, no + or spaces
  instagram: "solharvest.india"  // Instagram username, without @
};

const PRODUCTS = [
  { id:"classic", name:"Classic Pineapple", weight:"30 g", price:149, ... },
  { id:"peri",    name:"Peri Peri Pineapple", weight:"30 g", price:169, ... }
];
```

- **Price:** change the `price` number (in ₹).
- **Pack size:** change `weight`.
- **Taste meter:** change the numbers in `taste` (0–5).
- **Badge:** change `tag`, for example `"Bestseller"`.

Addresses, FSSAI and GST numbers are in the `<footer>` section of the same file.

## Publishing

### Option A: Hostinger (current host)
1. hPanel → Websites → solharvest.in → **File Manager** → `public_html`
2. Upload `index.html`, replacing the old one.
3. To deploy from GitHub instead: hPanel → **Advanced → Git**, add this repo's URL and branch `main`, and set the install path to `public_html`.

### Option B: GitHub Pages (free)
1. Repo → **Settings → Pages** → Source: *Deploy from a branch* → `main` / root.
2. Keep the `CNAME` file. At your domain registrar, point DNS to GitHub Pages:
   - `CNAME` record: `www` → `<your-github-username>.github.io`
   - `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. Tick **Enforce HTTPS** once the certificate is ready.

## Business details

- **FSSAI Lic. No.:** 22226074003955
- **GSTIN:** 08AMUPI9297D1ZB
- **Email:** solharvestjdp@gmail.com
- **Phone / WhatsApp:** +91 93511 96870

© Sol Harvest. All rights reserved.
