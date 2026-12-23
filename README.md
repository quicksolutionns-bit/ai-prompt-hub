# AI Prompt Hub — Professional

English-first AI photo prompt hub (single-file static site) with a Romanized Bangla guide.
Built for reel traffic: the first screen shows the clear headline **"AI Photo Prompt — Copy-Paste Free"**,
search, Boys/Girls category chips, and feature tiles (Trending, Prompt Builder, Captions, Image → Prompt,
Daily Challenge, User Gallery). Nav links every section; mobile has a scrollable top nav + bottom bar.

## Open / Deploy
- Open `index.html` in any browser — no server, no build, no CDN, works offline.
- Deploy: drag the folder into **Vercel** (static) or `vercel deploy` from this folder. No config needed.
- Before going live: replace `https://your-domain.example/` in the canonical / OG / JSON-LD tags with the real domain, and add a real `og-image.png`.

## Features
- **108 ready prompts** — Boys 41, Girls 67. Demo prompts (old id 1–60) deleted; real picture prompts keep their original ids 61–168.
  Each has title, category, style tags, full copy-paste prompt with a face-lock line
  ("Keep the exact same face… do not change the face"), trend score and copy count.
- Search + category filter (incl. ♥ Saved) + sort (Trending / New / Most copied / A–Z).
- **Trending Today** (top 4 by trend score) directly below the hero.
- **Prompt detail modal**: before/after drag slider (CSS gradient placeholders, labelled — no fake
  real photos), copy / share (Web Share API + copy fallback) / save favourites (localStorage),
  Bangla 3 steps, similar prompts.
- **Daily Challenge**: style rotates by date, live countdown to midnight, steps, submit form
  (entries stored in localStorage per day).
- **User Gallery**: grid with like buttons, submit form (name, style, photo upload resized
  on-device or photo link) stored in localStorage. Sample cards are labelled gradient placeholders.
- **Image → Prompt (Basic)**: upload a photo; on-device canvas analysis of dominant colours,
  brightness/mood, warm/cool tones and orientation + subject/style selects → generated prompt.
- **Preview Filter**: upload photo, apply B&W / Retro / Cinematic / Vivid / Soft, download preview PNG.
- **Prompt Builder**: subject + style + outfit + background + mood + ratio, Surprise Me, copy.
- **Caption Generator**: Attitude / Romantic / Eid / Funny, English + Banglish + hashtags, copy.
- **Bangla Guide**: 4 steps in Romanized Bangla.
- **SEO**: title, meta description, robots, canonical placeholder, Open Graph + Twitter cards,
  JSON-LD `WebSite` (with SearchAction) + `ItemList`, semantic headings.
- **Ad placeholders only** (clearly labelled): Social Bar note below Trending, Native below the
  prompt grid and below the modal copy button, voluntary SmartLink "Support Us" button.
  No real ad code; the Copy button is never gated or delayed by ads.
- Telegram / WhatsApp channel CTA placeholders (`#` links, toast "coming soon").
- Footer safety/privacy note. Mobile-first premium design, bottom nav on phones.

## Honest limits
- **Image → Prompt is basic** — no AI API. It only reads colours/brightness/orientation in the
  browser and combines them with the user's subject/style choices; it cannot recognise people,
  outfits or scenes.
- **Gallery & Daily Challenge are localStorage-only** — posts, likes and entries live on the
  visitor's own device and are not shared publicly until a backend (e.g. Firebase) is added.
  Uploaded photos never leave the device.
- Before/after previews and gallery samples are **gradient placeholders**, not real photos —
  replace with real example images per prompt for higher conversion.
- Trend scores / copy counts are seeded values (local copies add on top); real analytics need a backend.
- Ad slots and channel links are placeholders — add Adsterra code and real Telegram/WhatsApp
  links only when ready, keeping copy free.

## Verified (2026-12-23)
- Prompt count 108 (real picture prompts id 61–168), face-lock line in all 108, JS syntax OK, JSON-LD valid.
- Headless Chromium (earlier build): cards + trending rendered, countdown live; interaction tests pass
  (hero chip filter, search, builder, captions, image-to-prompt, modal, before/after slider,
  save, gallery like/submit, challenge submit, filters) + copy-button toast/copy-count test.
- Screenshots: `screenshot.png` / `screenshot-desktop.png` (1280×900), `screenshot-mobile.png`
  (390×844 @2x), `screenshot-builder.png`, `screenshot-prompt-page.png`.

## Admin Panel (`admin.html`)
- Open `admin.html` on the same domain as `index.html`. First visit seeds the 108 prompts
  by reading `index.html`; after that the admin copy in localStorage (`aph_prompts`,
  `aph_categories`, `aph_ads`, `aph_settings`) is what the main site renders.
- Tabs: Dashboard stats (local counts; visitor stats placeholder), Prompts
  (search/filter/sort, edit, trending pin, duplicate, delete), Add/Edit form
  (title, category, tags, trend score, copies, ratio, emoji, card image URL, prompt,
  face-lock helper, pin/NEW/hidden), Categories (add/rename/delete), Ads
  (Social Bar / Native / Popunder code + SmartLink URL, injected into the site's ad
  slots — Copy is never gated), Settings (site name, hero text, announcement,
  Telegram/WhatsApp links, optional light PIN lock), Backup export/import + reset.
- Honest limit: localStorage is per-browser — admin changes show only on that
  device/browser. For changes to reach every visitor, connect Firebase later.

## Advanced Admin + Analytics (2026-12-23)
- **Themes:** Midnight / Light / Emerald / Royal Gold / Sunset — header picker or
  Settings, saved per browser (`aph_admin_theme` + settings), applies instantly.
- **Main-site tracking** (`index.html`): daily visitor (unique id), session, pageview,
  copy (per prompt + category), share, save, view, search, builder, caption — with
  device (Mobile/Desktop/Tablet), source (utm_source or referrer: Facebook/TikTok/
  Google/…) and hour. Stored 90 days in localStorage `aph_stats`; no personal data.
  Reel links: add `?utm_source=facebook` (or tiktok/instagram) to see source split.
- **Analytics tab:** today vs yesterday, 7/14/30-day totals, visitor-bar + copy-line
  chart, top tracked prompts, category/device/source bars, daily table, CSV export,
  auto-refresh (30s + cross-tab storage event), clearly-labelled demo-data seed/clear.
  Dashboard shows today's visitor/pageview/copy live.
- **Firebase-ready:** Settings → Firebase (project ID + web API key + ON) sends each
  event to Firestore `aph_events` via REST (rules snippet in Settings). Honest limit:
  config saved in admin is per-browser, so only that browser's events reach Firebase;
  for every visitor, bake the config into `APH_FIREBASE` in `index.html` and deploy,
  and add admin read rules/login before reading events back. Until then analytics
  counts only visits from the browser where admin is opened.
- Verified headless Chromium: site visit+2 copies tracked (visitor 1, pageview 1,
  copy 2, source Facebook), analytics + demo chart/top/device/source render,
  Light/Royal theme switch, no JS errors. Screenshots:
  `screenshot-admin-analytics.png`, `screenshot-admin-light.png`.
