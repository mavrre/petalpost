# Petal Post

A responsive, interactive flower-gift creator. This starter runs as a static website and includes an optional Supabase persistence integration.

## Run locally
Open `index.html` in a modern browser, or serve this folder with any static web server (recommended):
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Features implemented
- Animated pastel sky, drifting cloud layers, bird and distant plane
- Responsive landing page and multi-step creator
- Recipient/sender/title fields
- Flower type and colour choices, stem quantity, arrangement and wrapping
- Live bouquet and letter preview
- Five cover themes and five letter styles
- Envelope opening/closing interaction
- YouTube URL validation for standard, youtu.be, embed and Shorts URLs; recipient play button opens the selected video
- Gift creation validation, copyable share link and recipient-only view
- Self-contained share URLs (gift data is encoded in the URL fragment) for easy cross-device sharing without a server
- Optional Supabase database persistence for shorter ID-based links
- Reduced-motion support

## Supabase setup (for persistent database links)
1. Create a Supabase project.
2. In the SQL editor, run `supabase/schema.sql`.
3. In Supabase Project Settings → API, copy the Project URL and the **anon/public** key.
4. In the browser console on your deployed Petal Post site, run:
```js
localStorage.setItem("petal_supabase_url", "https://YOUR-PROJECT.supabase.co");
localStorage.setItem("petal_supabase_key", "YOUR-ANON-PUBLIC-KEY");
location.reload();
```
Do not put a service-role key in the browser. The included schema enables anonymous insert/select for gift rows. Anyone with a gift ID can read that gift, so only put information in a gift that the sender is comfortable sharing with its recipient. For stronger privacy, use an Edge Function or authenticated server endpoint and add rate limits.

## Deploy
Upload the folder to a static host such as Netlify, Vercel, or GitHub Pages. Configure the same Supabase URL and anon key in the browser on the deployed site to use database-backed links. A self-contained `#giftdata=` link works on any host and does not require Supabase, but it is longer and the data is visible to anyone holding the link.

## Honest limitations / next production steps
- Flower imagery is loaded from Unsplash image URLs. An internet connection is needed, and image availability/licensing should be reviewed before commercial use.
- Flower colour changes are preview filters on the selected flower photograph, not individually photographed colour variants; some source photos may not recolour perfectly.
- Supabase connection values are stored in that browser's local storage for this prototype. A production deployment should use a server-side function for validation, rate limiting, spam prevention and stricter access controls.
- The current recipient song button opens YouTube after a user click; it does not autoplay or embed a player.
- This project has not been deployed to a public host from this environment.
