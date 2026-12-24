# Insite Integrative Wellness: coherency / handoff

Live client site for Dr. Janelle Thompson, DNAP, CRNA. Houston and Laredo, TX.

## Current state (2026-12-01)

- **Live:** https://www.insiteintegrativewellness.com (also https://insite-site-production.up.railway.app).
- **Code:** https://github.com/Blaquestalyon/Insite. The site is in `insite-site/`. Pushes to `main` auto-deploy on Railway. Deploys have taken from 40 seconds to over 5 minutes.
- **Stack:** Express (`server.js`) serves plain HTML pages and swaps in `partials/` (head, header, footer). See `insite-site/README.md`.
- **Appointment form** (`/contact`): `POST /api/appointment` emails info@ via Web3Forms and writes a row to Airtable (`Insite` base, `Appointments` table). Secrets live in Railway env vars only.
- **Online booking:** Boulevard self-booking, live since 2026-11-30. Details below.

## History

| Date | PR | Change |
| --- | --- | --- |
| 2026-06-10 | none | Initial site, privacy page, HTTPS + HSTS |
| 2026-11-05 | #1 | Redesign: immersive multi-page site, Wellness Lab tools |
| 2026-11-05 | #2 | Body text legibility on dark backgrounds |
| 2026-11-15 | #3 | Office phone changed to (713) 766-1399 |
| 2026-11-30 | #4 | Boulevard booking widget; 18 Book/Request buttons open it |
| 2026-11-30 | #5 | Book buttons open the matching Boulevard service when one exists |
| 2026-12-13 | #7 | Terms of Service page (`/terms`) with the cancellation policy; footer link |
| 2026-12-13 | #8 | Full Terms of Service on `/terms`; the cancellation policy text is unchanged. Live before legal review; the legal team edits in place |
| 2026-12-24 | #9 | Vertical spacing sweep, all pages and screen sizes. Section spacing is set once, by `--sec` in `site.css`; do not add per-page section padding. `site.css` changes need a `?v=` bump in `partials/head.html` |
| 2026-12-24 | #10 | Menu "Book a Visit" button: dark readable text everywhere, pill shape and centered text in the phone menu |

## Boulevard booking

- **Snippet:** `insite-site/partials/head.html`, so it loads on all 15 pages. Business ID `b9c70d90-a932-4686-9959-24a11a71b26b`. Jay supplied the snippet on 2026-11-30.
- **Buttons:** any link with `data-book` opens Boulevard (`public/js/site.js`). If Boulevard hasn't loaded, the link falls back to its `/contact` URL. 18 buttons have `data-book`:
  - header "Book a Visit"
  - Book buttons on the aroma, compass, kitchen and reflexology lab pages
  - every "Request an Appointment" (home x3, about, services, lab index)
  - the seven "Request <service>" buttons on `/services`
- **Still go to the contact form** because they pass notes into it: the anesthesia links, "Send to Dr. Thompson" (surgery-ready), "Bring this to a session" (OPTIMIZE²).
- **Lost note:** the compass "Book with these results" button now opens Boulevard, so the quiz results no longer reach the booking. Boulevard can't receive them.
- **Desktop vs phone:** desktop opens Boulevard's side panel over the page. On narrow screens Boulevard sends the visitor to its own booking page. Boulevard's injector does this; the site can't change it.

### Service deep links

- The `BLVD` map in `public/js/site.js` maps a button's `?service=` value to a Boulevard path (the widget's `#/cart/menu/...` hash).
- **Mapped:** only `Reiki & Healing Touch` → Virtual Reiki.
- **Unmapped:** every other button opens Boulevard's service menu (`/cart/menu`).
- **Boulevard's menu (checked 2026-11-30):**
  - Functional Medicine: one service, "Functional Medicine Appt with Dr. J"
  - "Virtual Appointmenst" (Boulevard's spelling): Exponential Health Coaching, Consultation, Optimize Protocol 1/2/3, Reiki, Functional Medicine
- **Not in Boulevard:** massage, yoga, culinary medicine, reflexology, aromatherapy, herbal medicine and anesthesia.
- **To map a new service:**
  1. Open the widget at `https://www.joinblvd.com/b/insiteintegrativewellness/widget`.
  2. Click through to the service and copy its `#/cart/menu/<Category>/s_<id>` hash.
  3. Add a line to `BLVD`, using the site's `?service=` string as the key.
  4. Bump `site.js?v=` in `partials/footer.html`.

### Boulevard gotchas

- The widget URL accepts `?path=` (deep link) and `?visitType=SELF_VISIT_DIRECT`.
- For new visitors, Boulevard shows the Individual/Group screen first and ignores `path` unless `visitType` is sent. Mapped services send `visitType`. Unmapped ones don't, so new visitors still get the Group option.
- The widget remembers its last screen, and its storage lives in Boulevard's iframe where we can't clear it. That's why unmapped buttons ask for `/cart/menu` explicitly. Without it, a Massage click after a Reiki click reopens Reiki.
- `/visit-type` as a path lands repeat visitors on an empty cart. Don't use it.
- After any `site.js` change, bump `?v=` in `partials/footer.html`, or browsers keep the old script.

## Open items

- Map each remaining service once the client adds it in Boulevard (see the list above).
- Decide whether the anesthesia links should book through Boulevard. They stay on the form for now.
- Dr. Thompson's headshot is still pending. Drop it at `public/img/dr-thompson.jpg` and swap the commented `<img>` in `about.html`.
