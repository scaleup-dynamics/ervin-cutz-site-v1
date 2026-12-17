# ERVIN CUTZ — Barbershop Site (v1)

Single-file demo site for **ERVIN CUTZ** (@ervincutz), a luxury barbershop on Rruga Fehmi Agani, Prishtinë, Kosovo. Dark-mode editorial style: matte obsidian `#080808`, chrome typography, glass borders.

**Stack:** one `index.html` (vanilla CSS/JS, zero dependencies) + `assets/` + `images/`. Works fully offline except the 4 retail product photos (Pexels hotlinks).

## What's inside

| View | Contents |
|---|---|
| Home | Status pill (open until 11 PM), hero, Featured Cuts (real photos), testimonials |
| Lookbook | 6 filterable styles → each books its service |
| Services & Booking | 5 services, date/time slots, name → **WhatsApp pre-filled** (`wa.me/38348118911` with service, date, time) |
| Our Story | `assets/ervin-brothers.jpg` + brand pillars |
| Studio & Grooming | Retail products (clay, sea salt spray, pomade, beard oil) + location/hours + Google review card |

## Owner Edit Mode (the demo "wow" moment)

- **Footer → Owner Login → PIN `1234`**
- Unlocks: `● Edit Mode` badge in the top bar, owner toolbar (edit hours/announcement/services, toggle open/closed)
- Before login the badge is hidden — Ervin sees the site as a customer first
- State persists in `localStorage`

## Recent fixes (this pass)

1. **Duplicate nav** — desktop pill nav and mobile drawer can never both show (added `min-width: 981px` hard-hide on the drawer)
2. **Edit Mode badge** — verified hidden until PIN 1234 (wrong PIN keeps it hidden)
3. **Real photos** — all 3 Featured Cuts + all 6 Lookbook items now use his actual work from `images/` (10 supplied JPEGs); only the 4 retail *product* shots remain stock
4. **Our Story photo** — `ervin-brothers.png` (1.9 MB) optimized → `ervin-brothers.jpg` (140 KB, 1400×1120)
5. **Action links verified** — all 4 Google links → `maps.app.goo.gl/TSfUuTEMzBD6nFcy9`; WhatsApp confirm pre-fills name/service/date/time; added footer social row (Instagram, Facebook, Google Maps)
6. **A11y** — footer Owner Login contrast fixed → **Lighthouse 100 / 100 / 100, zero failures**

## Business details

- **WhatsApp / Phone:** +383 (0) 48 11 89 11 → `https://wa.me/38348118911`
- **Instagram:** https://www.instagram.com/ervincutz/
- **Facebook:** https://www.facebook.com/p/Ervin-Cutz-61559550350784/
- **Google Maps:** https://maps.app.goo.gl/TSfUuTEMzBD6nFcy9
- **Hours:** Monday–Sunday until 11:00 PM

## Before sending

- [ ] Confirm 4 retail product photos are acceptable (stock) or shoot the real products
- [ ] Booking form is front-end only (WhatsApp deep link works; no backend needed)
- [x] Testimonials replaced with real Google reviews (michael naylor, Blin Bytyçi, Tobyn Packer; listing shows 4.9 ★ from 99 reviews)
- [ ] `assets/ervin-brothers.png` (original, 1.9 MB) is no longer referenced — delete before deploy if you want a lighter upload

## Deploy

Static — drop the folder on Netlify/Vercel as-is (no build step). Keep `images/` and `assets/` alongside `index.html`.

---

Built by Arbab.
