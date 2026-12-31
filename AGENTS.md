# Bir Stars — notes for assistants

Rules for Claude, Codex and any other assistant. Claude Code reads them through `CLAUDE.md`, so edit only this file.

Birthday site for the CEO of the Bir ecosystem. Owner: Mirza (design lead). All UI copy is Russian; names in the data are often Azerbaijani (ə, ğ, ş, İ, ı) — keep the font subset covering them.

## Architecture
- Cloudflare Worker with static assets (configured in `wrangler.jsonc`), no build step. `public/` is the assets directory; `src/index.js` is the Worker entry and runs before every asset (`assets.run_worker_first: true`); shared server code lives in `lib/`.
- `src/index.js` gates everything (visit logging lives in `lib/visits.js`): public paths are `/assets/*`, `/robots.txt`, `/og.png`, `/favicon.svg`, `/apple-touch-icon.png`, `/api/login`. Without the recipient cookie any page returns the password screen (`lib/pages.js`). `/admin` and `/api/admin/*` need the admin cookie; the admin cookie also grants the recipient pages. The recipient's password screen also accepts the optional `TEST_PASSWORD` (cookie `bs_test`, signed with a key that includes the test password, so changing it signs out only testers). Admin and tester are **preview** (`who.preview`): `/api/content` returns a clean slate (`read: []`, `watched: []`, `preview: true`), and `/api/read`, `/api/read/reset`, `/api/watched` and page-load logging write nothing. In preview the client keeps reads and watched in localStorage (`public/assets/preview.js`, `BirPreview`) and shows the «Тестовый режим · Выйти» badge (sign-out clears all cookies on the device and the local preview progress; the recipient has no sign-out on purpose). Page loads of `/`, `/force`, `/galaxy` by the recipient are logged to `visits`.
- Telegram notifications (`lib/notify.js`): off unless secrets `TG_BOT_TOKEN` + `TG_CHAT_ID` (comma-separated) are set. Sent from `logVisit` on the first visit row of each page (`FIRST`), and from `/api/read` when the last star is read — recipient only, never preview. Admin: `GET /api/admin/notify`, `POST /api/admin/notify/test`. `TG_API` in `.dev.vars` points at a local mock.
- `lib/api.js` (`handleApi`) is the whole JSON API. Tables are created lazily in `lib/db.js` — no migrations.
- Cookies are HMAC-signed with a key derived from `SITE_PASSWORD` + `ADMIN_PASSWORD` (or `SESSION_SECRET` if set). Changing a password signs everyone out.
- Editable texts and video links: `lib/settings.js` `DEFAULTS`. Adding a key there + a field in `public/admin.html` (`TEXT_KEYS` in `admin.js`) is all it takes.
- Video: `public/assets/video.js` parses Cloudflare Stream (link / embed code / 32-hex id) or YouTube links and mounts the player; the end screen uses the Stream SDK / YouTube IFrame API. From a pasted Stream link/embed it keeps `poster`, `startTime`, `defaultTextTrack` (a Stream thumbnail poster is bumped to height=1080); colours and the black letterbox are always ours.
- Sky: `public/assets/galaxy.js` (d3-force layout + canvas, d3-zoom). Layout parameters interpolate between 30 and 120 stars (`layoutParams`). Star positions are seeded by star id, so they are stable between visits. The force layout itself (`public/assets/layout.js`, `birLayout`) runs in `layout-worker.js` so the arrival animation never stalls; it falls back to the main thread if the worker fails. Tap detection is done on pointer events, not on `click` (d3-zoom swallows clicks with tiny pointer movement) — keep it that way.
- Video pages (`public/assets/video-page.js`): the teaser shows its text and the continue link at once (the link is switched on in the admin). On `/force` the text and buttons stay hidden until the video ends; the recipient finishing it is stored in the `watched` table (`POST /api/watched`, ignored in preview) and logged as `force_end`, so every device shows the button afterwards. If the player API can't load, they show at once. Clearing the visit log in the admin also clears `watched`; each summary card can also be reset on its own (`POST /api/admin/visits/clear {page}`), and resetting `force_end` clears `watched` too.
- Navigation back: «Посмотреть тизер» under the `/force` button; «Смотреть ролик или тизер» on the sky.
- Logos: `public/assets/logo-sky.svg` (transparent mark) is used only at the centre of the sky, where links stop at its edge. Everywhere else — favicon, sign-in screen, centre card, `apple-touch-icon.png`, `og.png` — the square logo `public/favicon.svg`.
- Star card button: nearest unread star while any remain, then «Случайная звезда».
- Shooting stars: one thin streak every 5–7 s in screen space behind the graph (`drawMeteors` in `galaxy.js`); paused while a card is open, off with reduced motion.
- The centre invites a tap (deeper glow breath + a soft ring every ~3.4 s) until its card has been opened on this device (`localStorage` `birstars-center-opened`, or `birstars-preview-center` in preview so sign-out resets it); then only the calm breath remains.
- Stars have optional `video` (Stream/YouTube link or embed code, parsed client-side by `BirVideo.parseVideo`) and `icon`. A video star's card shows a vertical 9:16 player (`.card-video`) above a short caption; text is optional when there is a video. The player is removed on close, which stops playback.
- Star icons: `public/assets/icons.js` (`BirIcons`) + white SVGs in `public/assets/icons/`. No icon = the usual dot. To add an icon: drop the SVG in and add one line; the admin picker and the sky pick it up. The id is stored in the DB, so never rename it. Icons are pre-tinted on canvas in `color`/`readColor` and get a `glow` halo (all optional per icon; the heart is warm amber, family greetings — the one deliberate colour accent on the sky).
- New columns are added to existing databases by `ADDED_COLUMNS` in `lib/db.js` (PRAGMA check + ALTER TABLE) — add new star fields there, not only in `SCHEMA`.
- Switches in the admin save immediately: `show_continue` (texts tab) and `show_roles` (stars tab; when `'0'`, `/api/content` blanks `role` so positions never reach the page). Both are listed in `SWITCHES` in `lib/settings.js`.
- Transition `/force` → `/galaxy` is `public/assets/warp.js` (sessionStorage flag `birstars-warp`). The outgoing streaks dissolve into darkness before the page switch and the arrival starts from dark, so the browser's page switch never freezes a moving frame. Keep heavy work on `/galaxy` off the main thread during the arrival.

## Working with the owner
- Write to Mirza in Russian. Before a new feature or a noticeable change, suggest a Claude model and effort and say why; do not switch yourself.
- If it is unclear which task is meant, ask first. Argue when you see a problem.
- Work in a branch and open a pull request. Merge only when Mirza says so about that pull request: a merge to `main` is live at once.
- The session that wrote a change does not review it, because an author does not see their own assumptions.
- Say in the report what you checked, what you saw and what you could not check. Silence about a skipped step reads as "checked".

## What not to do
- Do not open `.env` or `.dev.vars`: they hold passwords and the bot token, which would end up in the conversation.
- Do not throw away unsaved work (`git reset --hard`, `git clean`, `git restore`): it cannot be brought back.
- Do not deploy or touch the real database from the terminal: nothing in git would show what changed.
- Do not test on the live site with the recipient's password: it writes to the visit log and sends notifications. Use a local copy or the test password.
- Do not put real greetings, names or passwords into the repository or a pull request.

## Rules
- User content (names, texts) is always inserted with `textContent`, never `innerHTML`.
- Visual language: black sky with a faint blue tint (hsl 210–212), white stars, white primary buttons, Onest (self-hosted subset in public/assets/fonts). No colour accents — except the warm family hearts (colours in `icons.js`).
- Respect `prefers-reduced-motion` in every animation.

## Testing locally
```
cp .dev.vars.example .dev.vars
npx wrangler dev        # uses a local D1 copy, the real database is untouched
```
Check in a real browser (Playwright is fine): sign-in, both video pages, star taps on desktop and with touch emulation, admin import/edit/delete, the "continue" switch.

## Deploying
Push to `main` — Workers Builds runs `npx wrangler deploy` automatically. `wrangler.jsonc` is the source of truth for bindings (D1 `DB`); the passwords (`SITE_PASSWORD`, `ADMIN_PASSWORD`, optional `TEST_PASSWORD`) and optional `TG_BOT_TOKEN`/`TG_CHAT_ID` are Worker secrets set in the dashboard (see README). Never add plain-text vars in the dashboard — a deploy removes them.
