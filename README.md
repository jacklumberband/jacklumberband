# Jack Lumber Band – Website

Simple, mobile-first single-page site for the Calgary Canadiana rock band **Jack Lumber Band**.

Built from the website planning discussion: strong booking CTA, originals + covers/Bandyoki, venues, and a clean sticky layout.

---

## Quick start (local)

1. Open the folder `jack-lumber-band`
2. Double-click `index.html` **or** run a local server:

```bash
# Python
python3 -m http.server 8080

# Node (if you have npx)
npx serve .
```

Then visit `http://localhost:8080`

---

## What’s included

| File            | Purpose                                      |
|-----------------|----------------------------------------------|
| `index.html`    | Complete functional website (all-in-one)     |
| `README.md`     | This file – setup & deployment instructions  |
| `netlify.toml`  | Optional Netlify config                      |
| `robots.txt`    | Basic search-engine file                     |

Everything lives in one HTML file (CSS + content). No build step required.

### Sections on the site
- Hero + sticky **Book Us** CTA  
- **Listen** – Spotify embed slot (ready for your code) + YouTube video embeds  
- **Photo gallery** – band photo, Ship & Anchor poster, video stills  
- Covers + **Bandyoki** (live band karaoke)  
- Band members + venues list  
- Booking form + phone/email

---

## Deploy (free options)

### 1. Netlify (easiest – recommended)

1. Go to [netlify.com](https://www.netlify.com) → Sign up
2. Drag & drop the entire `jack-lumber-band` folder onto the Netlify dashboard
3. Site is live in ~30 seconds
4. Optional: add a custom domain later

**Form handling (optional upgrade):**  
Replace the form `action` with a free Formspree endpoint:

1. Create account at [formspree.io](https://formspree.io)
2. Create a new form → copy the endpoint (looks like `https://formspree.io/f/xxxxxxxx`)
3. In `index.html` change the form to:

```html
<form action="https://formspree.io/f/YOUR_ID" method="POST">
```

### 2. Cloudflare Pages

1. Push the folder to a GitHub repo (or use direct upload)
2. In Cloudflare Dashboard → Pages → Create project
3. Connect the repo or upload the folder

### 3. GitHub Pages

1. Create a new repo
2. Upload `index.html` (and this README)
3. Settings → Pages → Source: Deploy from a branch → main / root
4. Site will be at `https://yourusername.github.io/repo-name`

### 4. Traditional hosting

Upload `index.html` via FTP/SFTP to any web host. Point the domain document root at the folder.

---

## Customization checklist

### Required / high priority

- [ ] **Spotify embed** – In the Listen section, replace the placeholder with your real Spotify artist/playlist embed code (instructions are in the HTML comments)
- [ ] **More photos** – Add JPGs to an `images/` folder and drop extra `<figure class="gallery-item">` blocks into the gallery
- [ ] **Form endpoint** – Switch from `mailto:` to Formspree / Netlify Forms so submissions arrive reliably

### Nice to have

- [ ] Favicon (add a 32×32 or SVG in the `<head>`)
- [ ] Real event calendar or “Upcoming shows” section
- [ ] Merch / Shopify link if you start selling shirts
- [ ] Google Analytics or privacy-friendly alternative (Plausible, Fathom)
- [ ] Open Graph image for better Facebook/iMessage previews

---

## Content already in the site

- Band name & tagline: **Canadiana Rock n' Roots**
- Members: Chad Schroter-Gillespie, Russell Gillespie, Nick Robbins, Adam Chiasson, Garrett Thorson
- Contact: (403) 861-1473 · jacklumberband@gmail.com
- Venues listed: King Eddy, Ship & Anchor, Ironwood, South Block, Charbar, Charcut, Village Brewery, National Music Centre
- **Bandyoki** (live band karaoke) section
- YouTube embeds for three tracks
- Booking form + peak season note (summer / Stampede)

---

## File structure after upload

```
jack-lumber-band/
├── index.html      ← the entire website
└── README.md       ← this file
```

That’s all you need for a working site.

---

## Support / next iteration

Want a multi-page version, photo carousel, merch section, or a proper CMS later?  
Just say what to add and we can extend it.
