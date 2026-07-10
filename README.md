# Rama Saree Showroom — Website

## What's in this folder
- `index.html` — the page content
- `style.css` — all colours, fonts, and the 3D effects (edit variables at the top)
- `script.js` — makes WhatsApp/call/email buttons work, no editing needed

## Your details are already filled in
- **Phone / WhatsApp:** +91 9350011749
- **Email:** ramasareeshowroom9350@gmail.com (shown in the Visit section only —
  all ordering happens through WhatsApp, there's no email order form)
- **Address:** Musepur Bus Stand, Village Berli Kalan, Rewari City
- **Map:** embedded using your exact coordinates (28.30492678469463, 76.50779731573628),
  with an "Open in Google Maps" link underneath

Every "Order on WhatsApp" button on the site — on each product card, the
floating button, and the nav — opens WhatsApp with your number and a
pre-filled message naming the product. No sign-up or setup needed for this;
it works as soon as the site is live.

A few things still worth changing:
- `[Year]` and `[X]` in the About section — add when the shop was founded / years running.
- A one-line "onwards" price is set per category — update the ₹ amounts in
  `index.html` (search for `class="price"`) to match your actual pricing.

## 1. Add your real photos
Each product card has a `.swatch-*` class in `style.css` (search for
`swatch-saree`, `swatch-suit`, etc.) currently filled with a striped
placeholder pattern. Replace each rule with:
```css
.swatch-saree { background: url('images/saree.jpg') center/cover; }
```
Put your photos in an `images/` folder next to `index.html`.

## 2. Put it online (free)
**Easiest: GitHub Pages**
1. Create a free GitHub account, make a new repository (e.g. `rama-saree-showroom`).
2. Upload these files (`index.html`, `style.css`, `script.js`, and your `images/` folder).
3. Go to the repo's **Settings → Pages**, set source to the `main` branch.
4. You'll get a live link like `https://yourusername.github.io/rama-saree-showroom/`.

**Alternative: Netlify** — drag-and-drop this whole folder onto app.netlify.com
and it's live in seconds, with a free `yourname.netlify.app` link.

**Custom domain (optional, ~₹800–1200/year):** buy `ramasareeshowroom.com`
from a registrar like Namecheap or GoDaddy, then connect it in your GitHub
Pages or Netlify settings ("Custom domain").

## 3. Get found on Google
A website online isn't automatically visible in search — do these two things:

1. **Google Business Profile** (free, most important for a physical shop)
   Go to google.com/business, add your shop name, address, phone, photos,
   and hours. This is what makes you show up on Google Maps and local search.

2. **Google Search Console** (free)
   Go to search.google.com/search-console, add your live site URL, verify
   ownership, and submit it for indexing. This tells Google your pages exist.

3. Ask happy customers for Google reviews — this is one of the biggest
   ranking factors for local shops.
