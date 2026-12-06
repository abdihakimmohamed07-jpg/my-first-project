# Octane Transport — Website, Company Profile & Digital Channels

Status: Live at octanetransport.com; tracking page brand band in PR (27 Nov 2026)

**Owner:** Abdi Hakim Mohamed, Managing Director, Octane Transport Zambia Limited
**Last updated:** 6 December 2026 (tracking page: "Revised due to border clearance" ETA and checkpoints count the destination; earlier, 2 December 2026: tracking page: "Loaded, waiting to depart" wait for trucks loaded but still at the site; earlier, 27 November 2026: tracking page: dark Octane brand band with faint red route lines behind the title and search box; earlier, 26 November 2026: tracking page: "Route points passed X of Y" box with only the latest point named; earlier, 25 November 2026: tracking page waiting times in days, hours and minutes, running while still waiting; earlier, 23 November 2026: tracking page redesign: status header, progress bar, updates by day, ePOD block; earlier the same day: Status line added under the title; earlier, 21 November 2026: tracking page: "Offloaded, POD being processed" and the offloading wait; earlier: arrival time instead of ETA; delays after arrival hidden)
**Scope:** website (octanetransport.com), Company Profile (PDF/MD), enquiry handling, WhatsApp Business, fleet imagery, and the website chatbot.
**Out of scope:** accounts, truck statements, FQM registration, holding company, and other Octane workstreams (these stay in their own projects).

---

## 1. Current setup (source of truth)

| Item | Detail |
|---|---|
| Live site | https://www.octanetransport.com — static HTML, hosted on **GitHub Pages** (not cPanel) |
| Repository | github.com/abdihakimmohamed07-jpg/my-first-project — **the repo is the source of truth**; merging to `main` deploys the site within 1–2 minutes |
| Domain | octanetransport.com (DNS points to GitHub Pages) |
| Change process | Claude Code works on a branch → opens a PR → Abdi reviews and merges. Cowork reviews PRs and prepares briefs, images and documents |
| Chatbot | Chat widget on every page (`assets/js/chat-widget.js`) + Cloudflare Worker `octane-chat` (`cloudflare-worker/`, deployed by Abdi by pasting `worker.js` in the Cloudflare dashboard; **every `worker.js` change needs a re-paste and Deploy**). Claude model called from the Worker; key held only in Cloudflare |
| Contact form handler | **Web3Forms** (free plan, 250 submissions/month), access key registered to info@octanetransport.com |
| Calls | +260 973 821 013 (Abdi's existing line — kept for calls) |
| WhatsApp Business | +260 965 732 525 (Octane Transport business line) |
| Email | info@octanetransport.com (enquiries); abdihakim.mohamed@octanetransport.com (principal contact) |
| Address | 19 Kafironda Drive, Itawa, Ndola, Zambia |

---

## 2. Completed work

### Website
- [x] Site built with Claude Code and live on octanetransport.com (pages: Home, About, Why Choose Octane, SHE, Projects, Services, Fleet, Industries, Mining & Corporate Procurement, Contact).
- [x] Contact form verified end to end (test submissions confirmed).
- [x] **All 3 forms switched from Formspree to Web3Forms** (Contact enquiry form + 2 Vendor Documentation Request forms on Procurement page). Honeypot spam protection added. Delivery to info@ confirmed (PR #14).
- [x] **Floating WhatsApp button** on every page + WhatsApp item on Contact page (PR #14).
- [x] **WhatsApp switched to business line +260 965 732 525**; calls remain on +260 973 821 013; Contact page shows "Calls" and "WhatsApp" as separate items (PR #15).
- [x] **Fleet photo gallery** added to the Fleet page using real Octane Mercedes-Benz Actros photos (enhanced, number plates blurred, third-party truck cropped out; images in `assets/img/fleet/`).
- [x] Content clean-up: draft wording removed from profile, Mining added to Industries intro, About page purpose wording updated, README corrected (PRs up to #25).
- [x] **Site upgrade (13 Nov 2026 PR).** Audit first, then one PR. No new dependencies, no files deleted; forms, phone and WhatsApp numbers, chatbot code, card pages and the deploy workflow untouched.
  - **Look:** accent colour changed from orange to the logo red (`#d7141a`, CSS variable `--accent`; `--accent-light` for text on dark backgrounds). Headings in Archivo, sentence case instead of all capitals; body text stays Inter. Both fonts are now files in `assets/fonts/` (no Google Fonts request). The chat launcher and WhatsApp button keep their code; the chat launcher picks up the red through the shared variable.
  - **Phones:** the contact strip above the menu is hidden under 640px and a "Request a quote" button sits in the sticky header, so it is above the fold on every page (header 152px to 75px at 375px wide).
  - **Home page:** hero rewritten with supplied facts (over 20 trucks and trailers including Volvo and Mercedes-Benz, live tracking available, GIT cover as standard); new "Routes we run from Ndola" section (DR Congo via Kasumbalesa, Sakania, Mokambo; Tanzania via Nakonde; Namibia and South Africa via Katima Mulilo; Mozambique via Chanida, Cassacatiza); new "What your procurement team can check" section (insurance, safety records, fleet register, company documents, all "on request").
  - **Fleet page:** states the fleet size and makes; photos served at phone sizes through `srcset` (originals kept).
  - **Contact page:** office hours shown (Mon to Fri 09:00 to 18:00, Sat 09:00 to 13:00, closed public holidays).
  - **SEO:** titles at most 60 characters and descriptions at most 160 on all 10 pages; one 1200x630 JPG share image (`assets/img/share-1200x630.jpg`, the real flatbed truck); LocalBusiness schema gained opening hours, the six countries served, a contact point and the five services; sitemap has `lastmod` dates.
  - **Accessibility:** footer column headings were invisible (dark text on dark) and are fixed; heading order corrected; links inside text underlined; form fields 48px tall with a visible focus ring.
  - **Lighthouse mobile (local preview, 13 Nov):** every page 97 to 99 performance, 100 accessibility, 100 best practices, 100 SEO. Before: home 96/94, fleet 88/94.

### Shipment tracking page (16 Nov)
- [x] **`/track?code=OTZ-XXXXX-XXXXX`** (`track.html`, `assets/js/track.js`, `assets/css/track.css`): customers open the link from Octane and see status, from/to towns, milestones (Zambia time), ETA or delivery date. It asks the separate tracking Worker (built in the octane-driver-app repo, `tracking-worker/`), which reads the driver-app database; the website itself holds no data or keys.
- Standalone like `/card`: no `main.js`, chat widget or WhatsApp button; `noindex`, not in nav or sitemap; sends no referrer (the code is in the address); a Content-Security-Policy lets it load only its own files and call `*.workers.dev`.
- Shows only what the Worker sends (no plates, driver, phone or coordinates are ever sent). Not found / too many lookups / unavailable each have a plain message with the office number.
- Delays: the page shows every milestone the Worker returns, newest first. Since SQL step 28 the Worker sends at most two "Delay reported" lines per stage, the first and the last before the truck reaches its next stage; the ones in between are left out. The page does no trimming of its own (16 Nov, Abdi; replaced the earlier "at most one delay" rule).
- Last known location (16 Nov, for driver-app SQL step 26): the Worker's `zone` shows as "Near <town>, <time>" or "On the road, <time>" (Zambia time); `null`, anything else, or a delivered trip shows no row.
- **Download ePOD** (sub-step B, 16 Nov): shown when the Worker answer has an `https` `epod_url` (a Supabase signed link valid 5 minutes). Each click asks the Worker again for a fresh link and opens it in the same tab with `window.location.assign` (phones block `window.open` after a lookup); the link downloads as `ePOD-<code>.pdf`. If the fresh answer has no link, the button hides and the page says "The delivery document is not available right now."
- **Homepage "Track a shipment" box** (16 Nov): a slim grey band under the hero on `/` with one code field (`name="code"`) and a Track button. The form is a plain GET to `/track`, so it still works without JavaScript. With JavaScript, `main.js` tidies the code on submit only (uppercase, drops spaces and other characters, puts the dashes back) and checks it against the same pattern as `track.js`; a wrong code gets a short message under the box and stays on the homepage. The homepage never calls the Worker. `/track` itself is unchanged: plain, `noindex`, no sales copy, no chat.

### Company Profile
- [x] Company Profile PDF (15 pages, brochure design) and Markdown version in the repo, downloadable from the Contact page.
- [x] **Updated with WhatsApp**: cover contact bar now "CALLS / WHATSAPP"; page 11 General Enquiries shows the WhatsApp number; contact table has "Calls" and a new "WhatsApp" row (tappable wa.me link). Markdown updated to match.
- [x] Core Services table clipping fixed.

### Enquiry handling & channels
- [x] Gmail filter: Formspree emails forward from personal Gmail to info@ (now a fallback only).
- [x] WhatsApp Business profile set up: name, @octanetransport username, category, hours (Mon–Fri 09:00–18:00, Sat 09:00–13:00), description, logo profile picture.
- [x] Away message fixed to send only **outside business hours**; greeting message drafted covering both **transport** and **supply** enquiries.

### Chatbot (live)
- [x] Architecture: chat widget on the site + **Cloudflare Worker** holding the Anthropic API key (GitHub Pages cannot run server code); small low-cost Claude model; separate Anthropic workspace with **US$20/month** limit and prepaid credit (auto-reload off); Cloudflare account on info@ with 2FA.
- [x] Knowledge base and rules drafted by Cowork, gap questions answered and approved by Abdi (4 Oct).
- [x] **Widget and Worker built and live** (PRs #28–#33): launcher + chat panel on all pages, message caps (500 characters, 20 per chat), reply cap, per-IP rate limit, allowed-origin check (a deterrent only; the spend cap is the real ceiling), upstream errors logged in the Worker's Logs tab. A fresh chat starts when a visitor arrives from outside the site; reloads and moving between pages keep the chat.
- [x] **Bot rules in the Worker:** formal English; no prices ("quotes within one working day"); no truck types, tonnage or lead times ("fleet register on request"); insurance only "GIT cover is included as standard; policy details on request"; may name clients Impala and Reload only; never lists or hints at excluded cargo, and for any named cargo says the team will confirm after contact; "where is my truck" goes to WhatsApp; urgent or large enquiries go to info@ or abdihakim.mohamed@; plain text only (no markdown).
- [x] **Quote-request form in the chat** (PR #34): when a visitor wants a quote, a small form (name, phone, cargo, route) appears and is sent from the browser to Web3Forms, subject "Chatbot quote request", arriving at info@. The bot never asks for these details in the chat (wording tightened in PR #35 and verified live).
- [x] **Tap-to-ask buttons and full-screen chat on phones** (PR #38, 5 Oct): the chat opens with four buttons (Request a quote, Where do you operate, Opening hours, Track my truck). Request a quote shows the form straight away; the others send a preset question; the buttons disappear after the first message. On screens up to 600px wide the chat fills the screen with a Back button; laptops keep the small box. Site-only change, so the Worker was not touched and no Cloudflare redeploy was needed. Layout options considered: small box, buttons, full screen on phones, side panel on laptops (the side panel was not chosen).
- [x] **Logo in the chat header** (5 Oct): the chat header is now white with the Octane logo (`assets/img/logo.png`, unchanged) and a red line; the launcher button stays orange with the chat icon. Site-only, no Worker redeploy.
- [x] **Chat animation polish** (11 Oct, from a `/review-animations` review): on laptops the chat grows out of the launcher's corner (200ms) and closes faster (150ms); on phones it slides up like a drawer (300ms) and slides down (200ms). The launcher lifts on hover only with a mouse (no more button stuck raised after a tap on a phone), and buttons give a slight press response. Visitors who turn on "reduce motion" get fades without movement. CSS only, no Worker redeploy.
- [x] **Whole-site layout check** (11 Oct): all 11 pages tested at 320, 360, 390, 414, 768, 1024 and 1366px wide, plus every internal link. Fixed: the homepage and /projects were wider than the screen on 360px phones (common Android size) and 320px phones because the coverage map image had a fixed width; the homepage heading was cut off at 320px. Also: the "Abdihakim Mohamed, Managing Director" line on /contact now matches the other contact lines, and the company profile PDF links use the site's /-style address. Every page now fits at every width tested, with no errors or broken links.
- [x] **Contact page fits on phones** (11 Oct): the long email abdihakim.mohamed@octanetransport.com could not wrap, so on phones /contact loaded about 20% wider than the screen (zoomed out, sideways scrolling). It now wraps after the @. The other pages were already fine at 390px.
- [x] **WhatsApp button hover fix** (11 Oct): the floating WhatsApp button got the same treatment as the chat launcher: lifts on hover only with a mouse (no longer stuck raised after a tap on a phone), small press response, no movement for "reduce motion".
- [x] **Privacy line** in the chat panel: chats may be reviewed to improve service.
- [x] **Daily chat summary** (PR #34): each question and answer is stored in Cloudflare KV (binding `CHAT_LOGS`, namespace `octane-chat-logs`; no IP addresses; deleted after 7 days). A cron trigger (`0 6 * * *` UTC, 08:00 Zambia) emails the previous day's chats to info@ through Resend (secret `RESEND_API_KEY`, free plan). No email on days without chats. Web3Forms cannot be used for this: its free plan refuses server-side calls.
- [x] Cloudflare setup done by Abdi on 4 Oct: KV namespace and binding (a mistyped binding name was fixed), `RESEND_API_KEY` secret, cron trigger, Worker redeployed with the final wording. Live tests passed.

### Google & company name
- [x] **Google Business Profile created and verified** (11 Oct) under the exact legal name, Octane Transport Zambia Limited, with the address shown. Already 18 customer interactions on the first day.
- [x] **Website now uses the legal name "Octane Transport Zambia Limited"** everywhere it used "Octane Transport Limited" (footers, page text, page titles and descriptions, structured data, README, company profile Markdown). The domain stays octanetransport.com; a domain doesn't need to match the legal name.
- [x] Website coordinates set to the confirmed office location -12.982864, 28.661287 (structured data and the contact-page map).
- [x] **Google pin corrected** (11 Oct): the profile now sits at -12.98287, 28.66117, about 13 m from the confirmed office point (was ~230 m off).
- [x] **Company profile PDF updated to "Octane Transport Zambia Limited"** (11 Oct): p. 3 Executive Statement (reflowed on its original four lines; "in the heart of the Copperbelt Province" shortened to "in the Copperbelt Province" so it fits, same in the Markdown) and p. 4 Legal / Trading Name. Old text removed, not covered, so search and copy-paste find only the new name. PDF title set to "Octane Transport Zambia Limited - Company Profile". All other 13 pages are pixel-identical. Same download link on the website.
- [x] **Website linked to the profile** (11 Oct): `hasMap` in the structured data on `/` and `/contact` uses the stable link https://www.google.com/maps?cid=7074308477456269480, and the contact page has an "Open in Google Maps for directions and reviews" link under the map. (The share link Abdi sent was a directions link that included his phone's location, so it was not used.)
- [x] **Square logo** (1080×1080, supplied by Abdi 11 Oct) now gives the website's browser-tab icon (swirl only, `assets/img/icon-192.png`) and phone home-screen icon (full logo, `assets/img/apple-touch-icon.png`); before, the wide header logo was squashed into those spots. The header keeps the wide logo.
- [x] Square logo uploaded as the Google profile photo (11 Oct).
- [ ] Add 5–10 real photos (plates blurred); ask 2–3 clients for Google reviews.
- [x] **Google Search Console set up** (11 Oct) under info@octanetransport.com as a **Domain** property (covers www, bare domain, http and https). Verified by a `google-site-verification=…` TXT record in Africana's cPanel Zone Editor — **never delete that record**, or Search Console access is lost. Sitemap `https://www.octanetransport.com/sitemap.xml` submitted; indexing requested for `/`, `/about` (both already indexed with the old name, now re-queued) and `/contact` (new to Google under its clean address).
- [ ] In a few days: check Search Console > Sitemaps shows Success (10 pages) and that Google results show "Octane Transport Zambia Limited" and the new icon.

### Privacy of project notes
- [x] **This file is no longer published on the website** (11 Oct): the deploy step now removes `PROJECT.md` along with `.claude/`, so octanetransport.com/PROJECT.md is a 404. It is still readable on GitHub because the repository is public; making the repository private is a separate decision (check GitHub Pages plan requirements first).

### Claude tools
- [x] **Five design skills installed in Abdi's claude.ai account** (11 Oct, all enabled): `design-taste-frontend` and `redesign-existing-projects` (taste-skill, MIT), `mobile-native`, `break-ui` and `review-animations` (Emil Kowalski's skills, MIT). They work in claude.ai chats and in Claude Code sessions. `review-animations` runs only when called with `/review-animations`. The copies briefly kept in the repo (PR #42) were removed so there is one source and no drift.

---

- [x] **Tracking page ETA at the border (18 Nov 2026):** new ETA wording from the driver-app database (its SQL step 34): "Delayed at the border. Earliest arrival <date>", "Delayed, please contact us", and a "First estimate" row once the date has moved past the first range. Old answers still show as before, so this can go live before step 34 runs.
- [x] **Tracking page waiting time (19 Nov 2026):** a "Waiting time" block on `/track` shows time at loading, at the border (several borders add up) and for each named delay reason (documents, seals, loading), worked out in `track.js` from the milestones the Worker already sends (no database or Worker change). "Delay reported" (any other problem, incl. breakdowns) is never counted. An open wait counts up to 3 hours ago (the publishing delay) and says "so far". Whole hours, so it can differ by a few hours from the office trip view. 20 Nov: when the driver never taps "Cleared border", the border wait now stays, counted up to "Arrived at destination" and marked "(to arrival)" (Abdi, needed for demurrage; includes the short drive after the border), instead of disappearing.
- [x] **Tracking page after arrival (21 Nov 2026):** once the status is "Arrived at destination", `/track` shows "Arrived" with the time of the latest "Arrived at destination" milestone (the driver's Arrived at site tap, published 3 h later) instead of "ETA not yet available", and hides "First estimate" and "Last known location" (Abdi: it should show when the truck arrived). The Worker already sends no ETA once arrived; delay taps after arrival (e.g. offloaded, waiting for POD) never change the status. No Worker or SQL change. Same day: delay taps made after the arrival (e.g. "offloaded, waiting for POD") are no longer shown to clients, so they don't read as a problem with the delivery (Abdi). Drivers still send them and the dispatch app still records and shows them; only the public page filters them, in `track.js`.
- [x] **Offloaded before the POD (21 Nov 2026):** drivers get an "Offloaded" tap (driver app SQL step 37, published with the next driver-app batch). The Worker then sends a milestone `unloaded`, "Offloaded, POD being processed"; the status stays `arrived`. `/track` shows that text on the status badge and adds a "Waiting time → At offloading" row (arrived → Offloaded). The row appears only once the Offloaded milestone is there: never an open "so far" wait and never counted to the POD, which can come back days later (until the driver app is published, no trip has the milestone, so nothing changes). No Worker change.
- [x] **Tracking page redesign (23 Nov 2026):** `/track` now looks like the big carriers' pages (DHL, FedEx, Maersk), using only data the Worker already sends: a status header (large status, the ETA / arrival / delivery date, a pill when delayed, From/To, last known location) with a progress bar Loaded, Departed, Border, Arrived, Delivered (the Border step appears only once a border milestone, border status or border ETA is there, never guessed); waiting times as tiles; "Shipment updates" grouped by day in Zambia time with an icon per milestone, newest 3 shown and the rest behind "Show all N updates"; a green "Proof of delivery" block with the Download ePOD button when delivered; a "Copy link" button. No map: it would need truck positions, against the 3-hour anti-theft rule. No Worker or SQL change; all earlier rules kept (delays after arrival hidden, Offloaded state, waiting-time maths, ePOD refetch).

- [x] **Waiting times to the minute (25 Nov 2026):** the "Waiting time" tiles on `/track` show days, hours and minutes (`2d 5h 14m`, `durText` in track.js) instead of whole hours. A wait still open has a yellow "Still waiting" tag (replaces "so far") and counts up every minute while the page is open (`startWaitClock`), always to 3 hours ago, never to the clock, so it can never read longer than the real wait (a truck that left 2 hours ago still looks parked). It stops when the next milestone is published. Needs driver-app SQL step 43 first (milestone times to the minute instead of the hour); before that, minutes would be invented. No Worker change.

- [x] **Status line (23 Nov 2026):** a one-sentence `Status:` line now sits directly under the title of this file, so the owner's project panel can show where the site stands. Documentation only: no site, Worker or profile change. Update it whenever the last-updated line changes.

- [x] **Route points passed (26 Nov 2026, design agreed with Abdi 25 Nov):** on corridor trips `/track` shows a box under the progress bar: "Route points passed 6 of 10", a green bar, and "Last passed: <point>, <time>" (`routePoints` in track.js, `.track-points` in track.css). Only the latest point, never a list; the driver-app database leaves out truck parks and villages, applies the usual 3-hour publishing delay and does the counting (driver-app SQL step 44). The page never mentions the delay (Abdi). Hidden when the Worker sends no `route_points`, on arrival and after delivery; a count that doesn't make sense (0, or more passed than total) is ignored. Needs driver-app SQL step 44 and the Worker re-pasted first; before that the box just doesn't show.
- [x] **Brand band (27 Nov 2026, Abdi chose option 1 of 3 samples, without the watermark):** on `/track` the title and search box sit on a full-width charcoal band (`.t-band`) with faint red dashed route lines and a red bottom edge; the first result card overlaps the band, and all tracking content stays on white cards on light grey. The pattern is `assets/img/track-routes.svg` (under 1 KB, a file because the page CSP allows only `img-src 'self'`, no `data:` images). The logo bar stays white because `logo-300.webp` has dark lettering. Samples: driver-app project files `tracking-redesign/backgrounds/`.
- [x] **Loaded, waiting to depart (2 Dec 2026):** `/track` waiting time adds "Loaded, waiting to depart": from *Loaded* to *Departed* (`waitRows` in track.js), open and still counting while the truck has not left, like the other waits (to now minus 3 hours). Skipped when the next stage is not *Departed*. Abdi: a loaded truck can wait days at the client's site (ACP577 since 6 Nov), which matters for demurrage. No Worker or SQL change.
- [x] **Border clarity (6 Dec 2026, Abdi's feedback on OTZ-3Y37R-FF23S):** (1) ETA state `border_revised` from driver-app SQL step 61 shows "Estimated arrival X to Y" with a "Revised due to border clearance" pill and the first estimate under it (`etaHero` in track.js); the Worker passes the state as is. Before step 61 runs, nothing changes. (2) The checkpoints box counts the destination as the last point and is now labelled "Checkpoints passed" (`routePoints`): at the border it read "2 of 2" with a full bar while the steps above said Border. (3) The logo clipping in Abdi's screenshot did not reproduce at 360, 390 or 412 px (no sideways overflow); the screenshot looked like Chrome's Desktop site mode or a zoomed page. No CSS change. (4) Each country clears the truck separately: driver-app step 62 adds the driver's "Cleared DRC side" (southbound) / "Cleared Zambia side" (northbound) tap; while at the border the header shows its label from the Worker plus ", now clearing on the other side" (`.track-side`), and the timeline lists it with the border flag icon. Nothing shows until step 62 runs and a driver taps it.

## 3. Pending / to do

### High priority
- [x] **Daily chat summary email verified (5 Oct).** The first scheduled run (08:00 Zambia) did not send because the Worker had no cron trigger (lost after a dashboard redeploy). Abdi re-added `0 6 * * *`; a one-off test trigger sent the email at 08:25 Zambia and it landed in the inbox, not spam. The test trigger (`25 6 * * *`) must be deleted. After ANY Worker redeploy, open Worker > Settings > Triggers and confirm `0 6 * * *` is still listed.
- [x] Temporary test cron `25 6 * * *` deleted by Abdi (5 Oct). [ ] Check the real 08:00 email arrives on 6 Oct.
- [x] **Procurement forms tested** (11 Oct): Abdi sent one live submission from each (New Customer / Existing Customer); both emails arrived. All 3 Web3Forms forms are now confirmed end to end.
- [ ] **Confirm WhatsApp Business greeting message** is switched on with the transport + supply wording.

- [x] **Tracking page live (16 Nov):** `TRACK_API` in `assets/js/track.js` points to the tracking Worker `https://octane-tracking.withered-morning-91b5.workers.dev/`. After merge: open a real trip's link from the dashboard (Copy tracking link) and check status and milestones show.

### Housekeeping
- [x] Chatbot: spend alert at US$10 set by Abdi (11 Oct) in the Anthropic Console, on the chatbot's workspace (Limits tab > notification). Email warning only; the US$20 spend limit stays the hard cap.
- [ ] Chatbot: read the daily summaries for the first weeks and send Claude Code any wrong or awkward answers to fix in the Worker's rules.
- [ ] Optional chatbot extra: a WhatsApp button inside the chat window.
- [x] **Formspree removed from code (17 Oct):** checked all 3 forms — `contact.html`, `procurement.html` (×2) — none ever reverted to Formspree; all have posted to Web3Forms since PR #14. There was nothing left to delete on the code side. [ ] **Delete the Gmail forwarding filter** that still forwards old Formspree-style mail to info@ — that's in Abdi's Gmail settings, not the repo.
- [ ] Check the Web3Forms dashboard monthly (submissions vs 250/month limit, spam folder).
- [ ] When customers WhatsApp the personal line, redirect them once to +260 965 732 525.
- [ ] Update the business number elsewhere over time: email signatures, Google Business listing (if any), vendor/supplier files (incl. FQM), business cards, truck door stickers (some still show old numbers).
- [x] **Removed (17 Oct):** the old `images/` folder (14 files) and the `company_profile_updated.md` source. Re-confirmed unreferenced: no HTML page linked the `.md` (only the `.pdf`), and nothing but that `.md` used `images/`. Both flagged unlinked since a 27 Sep scan.
- [x] **Read-only security/architecture audit (26 Oct):** no secrets found anywhere, including git history; the Web3Forms `access_key` in the HTML/chat widget is intentionally public (Web3Forms' own model), not a leak. Fixed: `deploy-pages.yml` was publishing `cloudflare-worker/` (the Worker source, including its system prompt and rate-limit constants) to the live site — only `.claude/` and `PROJECT.md` were excluded before; now `cloudflare-worker/` is excluded too. Added a `.gitignore` (`.graph-indexer/`, `.env`, `.claude/`, `node_modules/`, local caches) so local tooling artifacts can't be accidentally committed. Left as-is (intentional tradeoffs, already documented in the Worker's own code comments): the Origin-based CORS check (spoofable, not relied on alone) and the in-memory per-isolate rate limiter (resets on cold start; the $20/month Anthropic spend cap is the real ceiling).

- [ ] Revisit **impeccable** later only if wanted: it downloads and runs its own program, and writes `PRODUCT.md`/`DESIGN.md` to the repo root, which this site would publish.
- [x] **Digital staff business card pages (4 Nov)**, for printed business cards' QR codes. `/card/` is Abdihakim (Managing Director); `/card/zephaniah/` is Zephaniah Mpakani (Operations Manager, `+260 973 547 176`, `operations@octanetransport.com`). Dark `#1C1C1E` pages using the card's own red `#D7141A` (the site's CSS red, `#9c2b26`, is different — Abdi chose the card's own red to match print, not the site). Logo on a white rounded tile (`logo.png` has a white background). Buttons: Save Contact, Call, WhatsApp, Email; address linked to the shared Google Maps `cid` link; back-link to the site. `noindex`, not in nav or sitemap, no chat widget/`main.js` (kept lightweight).
  - **Built from one shared template**, not copy-pasted: `card/assets/card.css` and `card/assets/card.js` hold the shared styling and a `PEOPLE` data object (name, title, phone, WhatsApp, email, vCard path) keyed by person; each person's `index.html` is a ~20-line wrapper that just sets `window.CARD_PERSON = "<key>"` and loads the shared CSS/JS, plus a `<noscript>` fallback with the phone/email/vCard link. A third staff card means adding one entry to the `PEOPLE` object and one small wrapper `index.html` + `.vcf` — not copying a page.
  - **Deliberate exception to the site's URL rules**: every person's page is built as `<slug>/index.html` (a folder), not a flat file — the only pages on the site that are. It's the only layout where both `/card`/`/card/zephaniah` and their trailing-slash forms resolve (verified live on a real GitHub Pages site before building), which the already-printed QR codes required. Every other page keeps the flat-file, no-trailing-slash pattern; don't "fix" these back to flat files.
  - GitHub Pages serves `.vcf` as `text/x-vcard`, not `text/vcard` (confirmed live) — still opens as a contact on iOS/Android. No `.htaccess` effect on Pages (not Apache).



- [x] **Client logo strip on the homepage (15 Nov).** The "Companies we have worked with" section now shows six client logos on white tiles (Reload Logistics, Impala, HASS, Fracht Group / Polytra Zambia, Worldco Shipping, Logistar) instead of text names. They scroll right to left in a seamless loop, pause on mouse hover and with a "Pause logos" button, and show as a still row for visitors who have reduced motion switched on. Files in `assets/img/clients/`. The Logistar file is a cropped phone screenshot and the Fracht file is small and is a pink-ribbon campaign version; replace both when cleaner files arrive.
- [x] **Client names corrected (15 Nov)** on `/projects` (cards and page descriptions) and `/why-choose-us`: "World Co. Logistics" is now "Worldco Shipping" and "Logistra Africa" is now "Logistar", to match the logos Abdi supplied.
- [x] **Company profile PDF client names corrected (15 Nov)**: page 14, 4.2 Client Portfolio table, now reads "Worldco Shipping" and "Logistar". Edited directly with `.claude/tools/profile_client_names.py` (old text removed, not covered; the rest of the PDF is unchanged, still 15 pages). Carry these names into the design source when it is recreated.
- [ ] Cleaner logo files for Logistar and Fracht / Polytra Zambia (Abdi to supply).

### Needs input from Abdi (site content gaps, 13 Nov)
Nothing below is on the website. Supply any of these and they can be added.
- [ ] Year the company was founded or started operating.
- [ ] Licences and permits held (for example RTSA, cross-border permits) and any certifications.
- [ ] Insurer name for the GIT cover, if you want it shown.
- [ ] Trailer types and payload capacities (currently "fleet register on request").
- [ ] Safety figures you are willing to publish (currently "records on request").
- [ ] Client permission for the logos now shown on the homepage (Abdi chose to publish on 15 Nov; permission not recorded), and a short testimonial.
- [ ] A privacy notice for the forms and chat (no privacy page exists).
- [ ] Better photos: the home hero image is small (612px wide) and five sector photos are stock.

### Nice to have
- [ ] Professional fleet photo shoot (washed trucks, clean background, morning/evening light) to replace yard photos and the remaining stock images.
- [ ] WhatsApp Business **Catalog** with one item per truck/trailer type (no prices).
- [ ] Future: move calls to the business number when vendor forms come up for renewal.

### Security & DNS
- [ ] **Keep the Africana Solutions account paid and its login safe.** It still hosts the DNS for octanetransport.com (nameservers ns1/ns2.africana.co.zm), which carries the Google Workspace email (MX), SPF/DMARC, the website address (www → GitHub Pages) and the Search Console TXT record. If it lapses, email and the website stop. Login was recovered 11 Oct; cPanel is reached at cpanel.africana.co.zm:2083. Note the renewal date.
- [ ] Tighten DMARC from `p=none` to `quarantine` once DMARC reports to abdihakim.mohamed@ look clean (SPF/DKIM/DMARC all verified passing 28 Sep; DKIM selector `google`; DNS in Africana's cPanel Zone Editor).
- [ ] Optional: move DNS off cPanel (currently `africana.co.zm` nameservers) if cancelling cPanel hosting — cPanel is still needed today because it hosts DNS, and the MX records for Google Workspace must be preserved through any move.

---

## 4. Decisions log

| Date | Decision | Reason |
|---|---|---|
| 28 Sep | Keep website on GitHub Pages; use a third-party form service | Static hosting cannot run PHP |
| 29 Sep | Formspree → Web3Forms (key on info@) | 250 vs 50 submissions/month; leads go to company inbox; better spam controls |
| 29 Sep | Chatbot backend = Cloudflare Worker | GitHub Pages can't hold API keys securely |
| 29 Sep | API spend limit US$20/month, prepaid, separate workspace | Caps cost and isolates chatbot usage |
| 30 Sep | WhatsApp → business line; calls stay on existing line | Existing line already on vendor files; changing everywhere is costly |
| 30 Sep | Profile picture: logo with wording | Abdi's choice |
| 30 Sep | Fleet gallery: exclude red Volvo; blur number plates | Worn livery hurts credibility; plate cloning risk |
| 4 Oct | Chatbot never gives prices, lead times, truck types or tonnage; never hints at excluded cargo | Abdi's rules; the team confirms specifics after contact |
| 4 Oct | Chat logs kept 7 days in Cloudflare KV, no IP addresses; daily summary to info@ | Review answers and spot leads without keeping data long |
| 5 Oct | After any Worker redeploy, re-check the cron trigger exists; Worker logs every cron outcome | The first summary email failed silently because the cron trigger was missing |
| 5 Oct | Chat layout: tap-to-ask buttons plus full screen on phones; keep the box on laptops | Phones are likely the main traffic, and a blank box does not tell visitors what to ask |
| 5 Oct | Logo in the chat header only, not on the launcher button | The logo has a white background, so it needs a white header; on the small round button it hides the chat icon |
| 5 Oct | **Every change updates PROJECT.md in the same pull request** (Abdi authorised this without asking each time) | One status file that every session starts from |
| 11 Oct | Add 5 of the 28 uploaded design skills; leave out the rest for now | The others clash on style (brutalist, minimalist, soft), are older versions, or target other tools (Swift, React Native, Codex, image generators); impeccable held back for the reasons in section 3 |
| 11 Oct | Chat opens with a short animation; messages and tap-to-ask buttons stay instant | Opening is occasional, so a quick animation helps; messages appear many times per chat, where animation would only slow it down |
| 11 Oct | Search Console as a Domain property verified by DNS TXT, not a URL-prefix property with an HTML tag | Covers every version of the domain and needs no change to the website |
| 11 Oct | Link the site to the Google profile with the place's `cid` URL, not the share link | Share links can be directions links that carry the sender's own location; the `cid` link is stable and points only at the business |
| 11 Oct | Square logo for icons and the Google profile photo; wide logo stays in the site header | The square version reads well in small square/round spots; the wide one fits the top bar |
| 11 Oct | Use the legal name "Octane Transport Zambia Limited" on the website, matching PACRA and the Google Business Profile; keep the domain | Google trusts a business more when the name matches everywhere; the domain name is unrelated to the legal name and changing it would be costly |
| 11 Oct | Keep the GitHub repository public | Making it private needs GitHub Pro (about US$4/month) and the site goes offline if that payment fails; the notes hold no secrets |
| 11 Oct | Stop publishing PROJECT.md on the website | It holds internal detail (chatbot budget and rules, which clients the bot may name, DNS host, internal decisions) that customers and competitors don't need |
| 11 Oct | Chatbot spend: US$10 email alert, US$20 hard limit unchanged | A US$10 limit would switch the chatbot off mid-month; the alert warns early without stopping it |
| 11 Oct | Keep the design skills in the claude.ai account only; remove the repo copies | The account copies already reach Claude Code sessions; two copies would drift apart |
| 4 Oct | Daily email via Resend (free), not Web3Forms | Web3Forms free plan blocks server-side sends; quote form still uses Web3Forms from the browser |
| 17 Oct | Removed `images/` folder and `company_profile_updated.md` source from the repo | Neither was referenced by any published page (only the `.md` used `images/`, and nothing linked the `.md` itself); flagged unused since 27 Sep |
| 26 Oct | Exclude `cloudflare-worker/` from the published site; keep CORS/rate-limiting as-is | Worker source (system prompt, rate-limit tuning) was being published with no benefit; the CORS/rate-limit tradeoffs are deliberate and already documented in code |
| 4 Nov | Staff cards (`/card`, `/card/zephaniah`) are built as `<slug>/index.html` folders, not flat files like every other page; card's own red `#D7141A`, not the site's `#9c2b26`; shared `card/assets/card.css`+`card.js` template with a per-person data object, so a new staff card is data, not a copied page | Only the folder layout makes both the slash and no-slash URLs resolve, which the already-printed QR codes need; the business cards' print red is the fixed reference point, not the site CSS; a shared template avoids drift across staff cards as more are added |

| 13 Nov | Accent colour is the logo red, not orange | One consistent brand across the site, staff cards and chat |
| 13 Nov | Keep all six client names on the site | Abdi's choice; the chatbot rule (Impala and Reload only) is unchanged |
| 13 Nov | Publish fleet size and makes ("over 20 trucks and trailers, including Volvo and Mercedes-Benz") and that live tracking is offered | Supplied by Abdi; the chatbot's own no-truck-types rule is unchanged |
| 13 Nov | Fonts are files in the repo, not loaded from Google | Google Fonts delayed first paint by about a second on phones |
| 15 Nov | Show client logos on the homepage, moving right to left | Abdi supplied the six logos and asked for motion; the chatbot rule (Impala and Reload only) is unchanged |
| 15 Nov | Client names follow the logos: Worldco Shipping and Logistar | Abdi's instruction; the old spellings were wrong |
| 15 Nov | Same two names corrected in the company profile PDF | Abdi's instruction; the PDF must match the website |
| 16 Nov | Customer tracking link is `https://www.octanetransport.com/track?code=…` (clean URL; `/track.html` also works) | Matches the site's URL rules; no `/track/` folder exists |
| 16 Nov | Tracking Worker runs on its `workers.dev` address, not `track-api.octanetransport.com` | DNS is at Africana, not Cloudflare; a Cloudflare custom domain would need the DNS moved |
| 16 Nov | Homepage gets a "Track a shipment" box; sales messaging stays off `/track` | Gives clients an easy way in from the homepage while the tracking page stays a plain, focused tool (Abdi) |
| 16 Nov | Every website change updates this file (PROJECT.md) in the same PR | Abdi's standing rule, restated 16 Nov |
| 18 Nov | A truck stuck at the border past the usual wait shows an earliest arrival date that moves forward each day, not a date range; the first estimate stays visible | Nobody knows the latest date while it waits; a slipping range reads as broken promises (Abdi) |
| 25 Nov | Waiting times in days, hours and minutes; an open wait runs like a clock but only up to 3 hours ago | Abdi wanted a running clock that stops when the truck moves; counting to the real clock would overstate waits by 3 h or more once the truck has left, and the numbers may be used for demurrage |
| 26 Nov | Route points: a count and the latest point by name, never the list of points; truck parks and villages never named; no mention of the delay | Abdi wanted clients to see progress along the corridor without the page becoming a trail of where trucks stop overnight (anti-theft); full checkpoint history stays in the office app |
| 27 Nov | Tracking page: brand colour only in a band behind the title and search box, results on white cards; no logo watermark, no dark full page | Follows how the big carriers style tracking pages and stays readable outdoors on phones; the watermark was hidden on phones and duplicated the logo already in the header (Abdi agreed) |
| 2 Dec | Clients also see how long a loaded truck waits before it departs | Demurrage at the loading site (Abdi, 2 Dec) |
| 6 Dec | Border ETA revised from the border arrival after 24 h, never earlier than the first estimate; checkpoints count the destination | Abdi: a truck 3 days at Sakania still showed the first range, and "2 of 2" contradicted the Border step. Abdi's label "Border checkpoints cleared" was rejected because the truck had not cleared |
| 19 Nov | Clients see waiting time at loading, at the border and for named delays, but never for "Delay reported" (breakdowns) | Abdi wants clients to see their delays (19 Nov), accepting that border hours can come up in demurrage talks |

---

## 5. How to work on this project

1. **Website code changes:** Claude Code, on the repo, always via branch + PR. Abdi merges.
2. **Reviews, images, documents, planning:** Cowork. Cowork can read the public repo and review PRs but cannot push.
3. After any merge: test on a phone (forms, WhatsApp button, profile download).
4. Keep this file updated in the repo as `PROJECT.md` so every session (Claude Code or Cowork) starts from the same status. **Standing rule (Abdi, 5 Oct): every pull request that changes the site, the Worker or the profile also updates this file (completed work, pending items, decisions log, last-updated line). Claude does this without asking; Abdi still reviews and merges.**
