# EF McCambridge & Co. website

A static website for EF McCambridge & Co., Chartered Accountants, Chartered Tax Advisers & Registered Auditors. It is plain HTML, CSS and a little JavaScript, with no build step, so it can be hosted on any static host.

## Pages

- `index.html`: home; "Find your nearest office" links to the contact page
- `services.html`: services; ticked services carry over to the enquiry form
- `team.html`: Leadership (the directors)
- `contact.html`: office map, the three offices, and the enquiry form
- `thanks.html`: shown after an enquiry is sent
- `404.html`: page not found

## Preview locally

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening the files directly from disk also works, but the self-hosted font will not load.

## Hosting and deploys

The site is hosted on Firebase Hosting and deployed by GitHub Actions (`.github/workflows/firebase-hosting.yml`):

- A push or merge to `main` deploys to the live site.
- A pull request gets a temporary preview site (kept for 7 days), and the link is posted on the PR.

The Firebase project ID is set in `.firebaserc`. The workflow signs in to Google Cloud with Workload Identity Federation (no stored key) as the `github-deploy` service account. Only workflows in this repository can use it. `firebase.json` keeps the repo's tooling and notes (`.claude/`, `.impeccable/`, the Markdown files) off the public site.

## Enquiry form

The contact form posts to [Formspree](https://formspree.io), so it works on any static host, including Firebase Hosting. To switch it on:

1. Create a free Formspree account and a new form. Enquiries go to reception@efmccambridge.co.uk.
2. Copy the form ID (the part after `/f/` in the endpoint URL).
3. In `contact.html`, replace `YOUR_FORM_ID` in the form's `action` with that ID.

Until then, submitting the form shows a message asking visitors to ring the Derry office. After a successful send, visitors land on `thanks.html`. The hidden `_gotcha` field is Formspree's spam honeypot.

## Office map

The contact page opens with a map showing a pin for each office. Clicking or tapping a pin, or tabbing to it and pressing Enter, shows the office's address and phone number, with Call and Directions buttons. The map only loads when a visitor scrolls near it.

The map uses **Google Maps** once a key is set. Until then, or if Google rejects the key, it falls back to [OpenStreetMap](https://www.openstreetmap.org/copyright) using [Leaflet](https://leafletjs.com) 1.9.4. Leaflet is self-hosted in `assets/vendor/leaflet/` under the BSD-2-Clause licence.

To switch on Google Maps:

1. In Google Cloud, enable the **Maps JavaScript API** on a project with billing turned on.
2. Create an API key and restrict it to **Websites** (HTTP referrers). Add every address the site is served from: `https://efmccambridge.co.uk/*`, `https://www.efmccambridge.co.uk/*`, `https://efmcc-27ea5.web.app/*` and `https://efmcc-27ea5.firebaseapp.com/*`. A missing one makes Google reject the key there (`RefererNotAllowedMapError` in the console) and the page falls back to the OpenStreetMap map. Under API restrictions, allow only the Maps JavaScript API.
3. Create a **Map ID** (Google Maps Platform, Map management, type JavaScript). The pins need one.
4. In `js/site.js`, set `GOOGLE_MAPS.key` and `GOOGLE_MAPS.mapId`.

A browser map key is always visible in the page source, so restricting it in step 2 is what protects it.

Pin positions are the `lat`/`lng` values in each page's map data. Derry and Ballycastle use their postcode centres and Donegal Town is on Castle Street, so adjust them if a pin isn't on the door.

## Fonts

Jost is self-hosted from `assets/fonts/` under the SIL Open Font License 1.1.

## Search (SEO)

- Each page has a title, meta description, canonical URL and Open Graph tags pointing at `https://efmccambridge.co.uk/`. `thanks.html` and `404.html` are marked `noindex`.
- `index.html` and `contact.html` carry the same JSON-LD block describing the firm and its three offices (address, phone, map position). If an office, phone number or director changes, update that block in both files as well as the visible text.
- `sitemap.xml` lists the four public pages; add any new page there and bump its `lastmod`. `robots.txt` points crawlers at it.
- `assets/og-image.png` (1200×630) is the preview image shown when the site is shared; `assets/apple-touch-icon.png` is the icon for home screens and search results.
