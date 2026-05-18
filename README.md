# Maison Vela — Luxury Clothing Website

A fully responsive, static HTML/CSS/JS luxury fashion brand website. No frameworks or build tools required — just open `index.html` in a browser or deploy to any static host.

---

## 🗂 Project Structure

```
maison-vela/
├── index.html          # Main website (all-in-one: HTML + CSS + JS)
├── README.md           # Project documentation
├── .gitignore          # Files to exclude from Git
└── assets/             # Placeholder for images/fonts (future use)
```

---

## ✨ Features

- Fixed navigation with smooth scroll
- Full-screen hero with SVG garment illustration
- Animated scrolling marquee ticker
- 4-product grid with hover add-to-bag
- 3-category browse section
- Brand story editorial strip
- Stats bar (years, countries, artisans, materials)
- Customer testimonials
- Email newsletter signup with validation
- Fully responsive footer
- Scroll-triggered fade-in animations
- Google Fonts: Cormorant Garamond + Jost

---

## 🚀 Deployment Options

### Option 1 — GitHub Pages (Free)
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, root folder
4. Your site will be live at `https://yourusername.github.io/maison-vela`

### Option 2 — Netlify (Free)
1. Drag and drop this folder at [netlify.com/drop](https://netlify.com/drop)
2. Instant live URL — no account needed

### Option 3 — Vercel (Free)
```bash
npm i -g vercel
vercel
```

### Option 4 — Local Development
```bash
# No install needed — just open the file
open index.html

# Or use a local server
npx serve .
python3 -m http.server 8000
```

---

## 🎨 Customisation

All styles use CSS custom properties defined at the top of `index.html`:

```css
:root {
  --cream: #F5F0E8;
  --warm-white: #FAF8F4;
  --charcoal: #1A1814;
  --gold: #B8955A;
  --gold-light: #D4AE74;
  --muted: #7A7570;
}
```

Change these to restyle the entire site instantly.

---

## 🛒 Connecting to Shopify

This is a **frontend prototype**. To power it with real products and checkout:

1. Create a Shopify store and install the **Buy Button** channel
2. Replace the "Add to Bag" buttons with Shopify Buy Button embed code
3. Or migrate the design into a **Shopify Liquid theme** (Dawn is a good base)

See `SHOPIFY_OPTIONS.md` (if included) for a full breakdown of Shopify plan options.

---

## 📄 License

MIT — free to use and adapt for personal or commercial projects.
