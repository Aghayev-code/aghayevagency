# AGHAYEV AGENCY — veb-sayt

Static site with no build step. HTML + CSS + vanilla JS.

## Structure
- `index.html` — page structure and static copy (SEO)
- `css/styles.css` — all styles (brand palette in `:root`)
- `js/config.js` — **central config**: contacts, filters, projects, services, steps, form options
- `js/previews.js` — custom browser mockup templates (`academy`, `fitness`, `restaurant`, `beauty`, `medical`)
- `js/main.js` — rendering, filtering (by `categoryKey` only), WhatsApp form, navigation, animations

## Adding a new project
Add an object to `projects` in `js/config.js`:
`name`, `categoryKey` (one of the `filters` keys), `categoryLabel`, `description`, `url`, `features`,
`preview: { layout, theme, content }`. For a new category, also add an entry to `filters`.

## Running locally
`python3 -m http.server` → http://localhost:8000

## Deploy
Upload the folder as-is to Vercel / Netlify / GitHub Pages / Cloudflare Pages.
