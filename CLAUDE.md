# Claude Code Instructions — OPS Tech Site

The site runs on **Firebase** (project `ops-tech-ed432`), live at **https://ops-tech.web.app**
(the second hosting target `ops-tech-ed432.web.app` serves the same site). All active code
lives in the `firebase/` folder.

**This repo is public** (`README.md` is the setup guide for other districts). Never commit
secrets, keys, staff names, or the IDs of Sheets or Drive files that hold staff data: those
live in Firestore config (set on the Admin page) or Secret Manager. The domain, project ID
and branding are in the code on purpose; the README lists where.

The old Apps Script web app still runs and just redirects to ops-tech.web.app (cutover
2026-07-23). Its code was removed from the repo on 2026-12-21; it is kept at the git tag
`legacy-apps-script-final`. If the redirect ever needs changing, restore the folder outside
the repo (`git archive legacy-apps-script-final legacy-apps-script | tar -x -C <temp dir>`),
then from there `clasp push --force` and
`clasp deploy --deploymentId AKfycbz2w7Le3BFViUITPqWklg9AAWNLAc6knBmJd8KC7jH1l1w4Bg_cFL7VDUbvxRxywzjlkw -d "..."`.
The old bound spreadsheet is a read-only backup: never modify it.

## Layout

- `firebase/public/` — static site (vanilla HTML/JS, no bundler; Firebase ESM SDK from gstatic CDN)
  - `js/layout.js` — shared top bar + sidebar + footer (`renderLayout(page)`), `SITE_VERSION`
  - `js/auth.js` — auth gate (Google sign-in, @orono.k12.mn.us + allowlist); `authReady`,
    `permsReady`, `gateEditing(key)`, `requirePerm(key)`. Importing it runs the gate —
    signin.html imports from `domain.js` instead.
  - `js/data.js` — all Firestore reads/writes
  - `js/upload.js` — `attachImageUpload(field)` Cloud Storage upload widget
  - `css/site.css` — shared chrome. Body top offset lives HERE
    (`padding-top: 88px !important`) — adjust it here, not per page.
- `firebase/functions/` — Cloud Functions (Node 22, us-central1): `statusCheck` (15-min
  status sweep), `checkNow`, `sendEmail`, `sendPreviewEmail`, `processScheduledEmails`
  (5-min scheduled-email queue sweep), `statusSubscribe` / `statusSubscriptionAction` /
  `notifyStatusSubscribers` (public status emails; subscribe is unauthenticated, so it is
  rate-limited), `syncStaff` / `scheduledStaffSync` (staff sheet from `config/staffSync`).
  Email functions use secret `GMAIL_SA_KEY` (DWD service account, sends as
  `config/app.senderEmail`).
- `firebase/firestore.rules`, `firebase/storage.rules` — security rules. Permissions come
  from `allowedUsers/{email}.perms` (homePages/links/documentation/images/communications/admin);
  the Admin page assigns them via role presets (Admin / Editor / Tech Specialist view-only).

## Deploying

Always deploy from the `firebase/` folder with `--project ops-tech-ed432`:

```bash
cd firebase
firebase deploy --only hosting                 # site changes (most common)
firebase deploy --only firestore:rules         # rules changes
firebase deploy --only "functions:sendEmail,functions:statusCheck,..."   # by name
```

**Gotchas learned the hard way:**
- If a combined deploy (`hosting,...,functions`) errors at the end, hosting may have
  uploaded but NOT released — rerun `firebase deploy --only hosting` to release it.
- If a functions deploy fails with "User code failed to load ... Timeout after 10000", it is
  usually the discovery timeout, not the code: rerun with `FUNCTIONS_DISCOVERY_TIMEOUT=60`
  set in the environment.
- After editing an HTML page's inline `<script type="module">`, syntax-check it before
  deploying (extract the script block and `node --check`).
- `statusCheck` and `checkNow` need `memory: '512MiB'`. At the 256MiB default they ran out of
  memory (all status pages fetched at once, `googleapis` loaded at startup). The killed instance
  made Check Now fail with a bare "internal" error and dropped sweeps (fixed 2026-12-08, v2.6.3).
- Active incidents (and maintenance in its window) override a system's `statusOverride` in the
  sweep. The edit form offers to resolve the incident when a manual status is set.
- `firebase-admin` v14+ has no namespaced API (`admin.firestore()` is gone) — functions use the modular
  imports (`firebase-admin/app`, `firebase-admin/firestore`). Keep it that way when adding code.
- After `npm install -g firebase-tools`, npm 11 can drop the `firebase` command shim. If `firebase` is
  "not found", run `npm rebuild -g firebase-tools --bin-links`.
- Cloud Build installs functions with Node 22's bundled npm 10, but the local machine runs npm 11. Keep
  `functions/package.json` overrides simple (plain package keys, no `pkg@range` scoped keys) or
  `npm ci` fails in the build with "package.json and package-lock.json are not in sync". Verify with
  `npx npm@10 ci --omit=dev --ignore-scripts` in a copy of the functions folder before deploying.
- Web SDK is pinned at **10.12.5** on purpose. Bumping the gstatic imports to 12.19.0 (2026-10-06) broke
  popup sign-in for Google and ClassLink on the live site ("The requested action is invalid" from the
  auth handler) while everything else worked; it was rolled back the same day. Do not bump the web SDK
  without a way to test the full popup sign-in round trip first (preview channels need their domain
  added to Auth > Authorized domains).
- Hidden `<select id="template">` on compose.html must list every template value the
  segmented buttons use, or `select.value = x` silently becomes `''`.
- ClassLink SAML sign-in (verified 2026-07-27) depends on settings that must not change:
  Firebase SAML provider `saml.classlink` with Service Provider Entity ID
  `https://classlink.com`; `authDomain` is `ops-tech.web.app` (same-origin auth handler,
  which keeps `signInWithRedirect` working under storage partitioning); the GCP OAuth web
  client and ClassLink's Consumer Service Url both point at
  `https://ops-tech.web.app/__/auth/handler`; ClassLink NameID = staff email. Firebase rejects
  IdP-initiated SAML, so the LaunchPad tile must be a plain URL app to
  `https://ops-tech.web.app/signin.html?sso=1`, never ClassLink's "IDP Initiate Login URL".

## Conventions

- Styling: card style "G" (white tile, red duotone icon chip, ghost watermark, red
  underline sweep) and button style "B" (solid red pills, `#ad2122`; navy `#2d3f69`).
  Font Lexend, Material Icons.
- Version: bump `SITE_VERSION` in `js/layout.js` for notable feature releases
  (major.minor.patch — no deployment-number coupling anymore).
- Edit affordances: gate with `gateEditing(key)` + the `.edit-only` class
  (hidden until `body.can-edit`); rules enforce server-side regardless.
- Project docs: `firebase/ROADMAP.md` tracks remaining/optional work.
