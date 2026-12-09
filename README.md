# Fellers Law – Virginia Beach DUI Page Redesign

Redesign of the content on https://fellers-law.com/dui-lawyer-1, from
"Facing a DUI in Virginia Beach? Don't Leave Your Future to Chance." down to the footer.
All original copy is kept; the goal of the layout is to drive phone calls to (757) 990-3138.

## Files
- `index.html` – the full section (HTML + scoped CSS, everything under `.fl-dui`)
- `images/attorneys-courtroom.jpg` – hero photo
- `images/attorney-headshot.jpg` – "What Sets Us Apart" portrait
- `images/traffic-stop-guide-cover.jpg` – cover for the traffic-stop blog post card

## Page flow
1. Hero – headline, intro copy, gold "Call" button, attorneys photo, "Former Prosecutors" badge
2. Trust strip
3. What to Do After a DUI Arrest – numbered step cards + evidence callout
4. What Sets Us Apart – headshot, pull quote, "Talk to Us" call button
5. Why Local Experience Matters
6. Related guide card → "How to Assert Your Rights During a Virginia Traffic Stop"
7. Final call-to-action with large tap-to-call number
8. Sticky "Call Now" bar on phones

## Using it on the site
Upload the three images to the site's media library and replace the `images/...`
paths in `index.html` with the hosted image URLs. Paste everything inside `<body>`
plus the `<style>` block (and the Google Fonts `<link>`) into the page or an HTML embed.

## GoDaddy version
GoDaddy's custom code block goes inside `<body>` and is limited to 51,000 characters.
- `godaddy-body.html` – the whole section in one block (~20,000 characters).

Regenerate these after editing `index.html` with `python3 build-godaddy.py`.

Images load from jsDelivr, pinned to commit `0bc5021` (`images/web/`), so this repo must stay public.
Links use `target="_top"` so they open in the main window, and the sticky mobile call bar is left out.

---

# Weapons & Firearms Page Redesign

Redesign of https://fellers-law.com/weapons-and-firearms with all original copy kept.
Same design system as the DUI page.

- `weapons/index.html` – full page (sections: hero, trust strip, 360-degree perspective,
  military, local insight + husband-and-wife team, charges, Second Amendment, FAQ, final CTA). On phones each section reorders to headline → photo or icons → text → call button.
- `weapons/godaddy-body.html` – one GoDaddy block (~40,300 characters)
- `weapons/images/web/` – photos served via jsDelivr (pinned to commit `4bb4090`)

The FAQ uses `<details>` so it opens and closes without JavaScript, and includes FAQPage
structured data built from the same questions and answers.

Run `python3 build-godaddy.py` to regenerate the GoDaddy files for both pages.

---

# Violent Crime Defense Page

New page for the violent crime defense content, with a different layout from the DUI and
weapons pages (same navy/gold brand). All styles are scoped to `.fl-vc`.

- `violent-crime/index.html` – full page: edge-to-edge hero photo, overlapping pillar card,
  attorney profile cards, numbered feature rows, 360-degree diagram, results call-out,
  FAQ beside a call card, final call band
- `violent-crime/godaddy-body.html` – one GoDaddy block (~37,800 characters)
- `violent-crime/images/web/` – photos served via jsDelivr (pinned to commit `9339654`)

Markup is written in phone order (headline → visual → text → call button); desktop
rearranges sections with CSS grid areas.

## Client previews
`previews/violent-crime-preview.html` is a single self-contained file (photos embedded) for
sharing a draft by email or file-sharing link. Open it in any browser. It is not for GoDaddy.

---

# Practice Areas Page

Redesign of https://fellers-law.com/practice-areas (scope class `.fl-pa`): light hero with a
staggered pair of attorney photos, six practice-area cards linking to the service pages (original stock photos still load
from GoDaddy's img1.wsimg.com, with a navy/icon fallback underneath), a call banner between
the card rows (removed), and a contact section with the firm's address, hours, email and phone.

- `practice-areas/index.html` – full page
- `practice-areas/godaddy-body.html` – one GoDaddy block (~33,000 characters)
- `previews/practice-areas-preview.html` – client preview (attorney photos embedded)

---

# Drug Possession Page

Redesign of https://fellers-law.com/drug-possession (scope class `.fl-dp`): navy hero with an
arch-framed attorney photo, 360-degree section, topic articles beside a sticky call card,
case results as cards (disclaimer kept), two-column FAQ with FAQPage structured data, and a
final call band. Stock photos still load from GoDaddy (navy/icon fallback underneath).

- `drug-possession/index.html` – full page
- `drug-possession/godaddy-body.html` – one GoDaddy block (~38,500 characters)
- `previews/drug-possession-preview.html` – client preview
