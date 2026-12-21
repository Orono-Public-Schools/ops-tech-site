# OPS Tech Site

The internal website of the Orono Public Schools (MN) Technology Department, live at
[ops-tech.web.app](https://ops-tech.web.app). Staff sign in with their district Google account.
It is a small Firebase app with no build step: plain HTML and JavaScript pages, Firestore,
Cloud Storage and a handful of Cloud Functions.

This repository is shared so other districts can read it and run their own copy. It is the code
as Orono runs it, not a packaged product: the district's domain, name and logos are written into
the code, and the steps below say where. Expect an afternoon of setup if you know Firebase
a little, and a day if you are new to it.

## What it does

- **Home** — cards linking to the department's pages and tools.
- **Links, Documentation, Image Library** — shared bookmarks, how-to documents and images,
  with categories, tags and search. Images upload to Cloud Storage.
- **Status** — checks vendor status pages every 15 minutes (Google Workspace, Microsoft 365,
  Statuspage.io sites, any RSS or Atom feed, or a plain web page) and keeps 7-day uptime.
  Staff can post incidents and scheduled maintenance. Optional alert emails go to the team
  when something goes down.
- **Public status page** (`/status-embed`) — a read-only page with no sign-in, made to be
  embedded on the district website. Staff can subscribe to incident emails (double opt-in,
  district addresses only, every email has an unsubscribe link).
- **Communications** — compose branded HTML emails from layouts, send them now or schedule them,
  share drafts in folders with teammates, and keep an archive of everything sent. Mail goes out
  from one department mailbox.
- **Admin** — who can sign in and what each person can change (Admin, Editor, or view-only),
  sender settings, email groups, public status page branding, and an optional staff
  directory sync for recipient autocomplete.

## How access works

Signing in takes two checks, and both are enforced on the server, not only in the page:

1. The Google account must be in your district's domain, with a verified email.
2. The address must be on the site's allowlist (the `allowedUsers` collection), which admins
   manage on the Admin page. Each entry carries a permission map: `homePages`, `links`,
   `documentation`, `images`, `communications`, `admin`.

`firestore.rules` and `storage.rules` check both on every read and write, and every Cloud
Function that changes data or sends mail checks them again. The only things readable without
signing in are what the public status page shows: current status results, incidents and
maintenance, and the page's title and logo.

## What you need

- **Google Workspace** for your district. Sign-in uses Google accounts. Sending mail uses
  a service account with domain-wide delegation, which needs a Workspace super admin to grant.
- **A Firebase project on the Blaze (pay-as-you-go) plan.** Scheduled functions and Secret
  Manager need it. A site this size usually costs little or nothing a month. Set a budget alert
  in Google Cloud Billing anyway.
- **Node.js 22** and the Firebase CLI (`npm install -g firebase-tools`), signed in with
  `firebase login`.
- **A mailbox to send from**, such as `technology@yourdistrict.org`. It must be a real user
  mailbox with a license; a Google Group cannot send.

## Setup

### 1. Create the Firebase project

In the [Firebase console](https://console.firebase.google.com):

1. Create a project and upgrade it to Blaze.
2. **Authentication** → Sign-in method → turn on **Google**.
3. **Firestore Database** → create it in production mode.
4. **Storage** → create the default bucket.
5. **Project settings** → Your apps → add a **Web app**, and keep the config object it shows.
6. **Hosting** → get started. Your site will be at `<project-id>.web.app` (you can add more
   sites or a custom domain later).

### 2. Put in your district's values

Everything specific to Orono is written into the files below. Search the `firebase/` folder for
`orono`, `ops-tech` and `770722055544` (Orono's project number) to find each place.

| File | What to change |
| --- | --- |
| `firebase/.firebaserc` | Your project ID, and your hosting site name for the `main` target |
| `firebase/firebase.json` | Remove the second hosting entry (`"target": "legacy"`); Orono serves the site on two domains and you need only one |
| `firebase/public/js/firebase-init.js` | The web app config from step 1. Set `authDomain` to your hosting domain (for example `your-project.web.app`) |
| `firebase/public/js/domain.js` | `ALLOWED_DOMAIN`, for example `'@yourdistrict.org'` |
| `firebase/firestore.rules` | The domain pattern in `isOrono()` (`.*@orono[.]k12[.]mn[.]us`) |
| `firebase/storage.rules` | The same domain pattern in its own `isOrono()` |
| `firebase/functions/index.js` | The domain in `assertAllowed`, `statusSubscribe` and `parseStaffRows`; `SUBSCRIPTION_ACTION_URL` (your project ID); `STAFF_SHEET_DEFAULT` (set it to `''`, then choose your own sheet on the Admin page); `STAFF_SA_HINT` (your project number); the default sender name |
| `firebase/functions/lib/notify.js` | `SITE` (your site's address) and the district name in the email wording |
| `firebase/functions/lib/gmail.js` | The default sender name |
| `firebase/public/admin.html` | The domain check when adding a user, and the example addresses in the inputs |
| `firebase/public/status.html` | The site address and district name in the incident email layout |
| `firebase/public/status-embed.html` | Title, footer text and the example address |
| `firebase/public/index.html`, `js/layout.js` | The department name in the title, heading and footer |
| `firebase/public/img/` | Replace the logos (`logo.png`, `favicon.png`, `wordmark.png`, `torch-*.png`) with your own. **Orono's logos are the district's marks and are not covered by any permission to reuse this code** |
| `firebase/public/css/site.css` | Colours, if you want your district's instead of Orono navy and red |

The domain check appears in three places on purpose: the page (for a clear message), the
security rules, and the functions. If you change one, change all three.

### 3. Sign-in with ClassLink, or without it

The sign-in page offers Google and ClassLink. The ClassLink button uses a SAML provider named
`saml.classlink`, which needs Firebase Authentication upgraded to Identity Platform, and an app
set up in ClassLink. If your district does not use ClassLink:

- In `firebase/public/signin.html`, remove the `classlinkBtn` button and the code that handles it.
- In both rules files and in `assertAllowed` in `functions/index.js`, you can leave the
  `saml.classlink` lines alone. They do nothing if no such provider exists. You can also remove
  them so that only Google sign-in counts.

If you do use it, add the SAML provider in Authentication → Sign-in method with the ID
`saml.classlink`. The ClassLink LaunchPad tile must be a plain link to your site's address.

Under **Authentication → Settings → Authorized domains**, make sure your hosting domain is listed.

### 4. Set up sending mail

The functions send as the department mailbox through the Gmail API, using a service account
with domain-wide delegation.

1. In the [Google Cloud console](https://console.cloud.google.com) for the same project, enable
   the **Gmail API**.
2. IAM & Admin → Service accounts → create one (for example `mail-sender`) and create a JSON key
   for it.
3. In the Workspace Admin console → Security → Access and data control → API controls →
   **Domain-wide delegation**, add the service account's client ID (a long number on its details
   page) with exactly one scope:
   `https://www.googleapis.com/auth/gmail.send`
4. Store the key as a secret, then delete the file from your computer:
   ```bash
   cd firebase
   firebase functions:secrets:set GMAIL_SA_KEY --data-file path/to/key.json
   ```

> **Know what this grants.** Domain-wide delegation lets whoever holds the key send mail as
> *any* user in your domain, not only the department mailbox. The key lives only in Secret
> Manager, the functions only ever use it as the address set on the Admin page, and nobody
> should keep a copy. If you think it has leaked, delete the key in the Cloud console and remove
> the delegation.

### 5. Let Storage rules read Firestore

`storage.rules` checks the allowlist in Firestore. For that to work, the Storage service agent
needs one role, or every upload is refused with a 403:

```bash
gcloud projects add-iam-policy-binding <project-id> \
  --member="serviceAccount:service-<project-number>@gcp-sa-firebasestorage.iam.gserviceaccount.com" \
  --role="roles/firebaserules.firestoreServiceAgent"
```

Running `firebase deploy --only storage` yourself in a terminal also offers to grant it.

### 6. Deploy

```bash
cd firebase/functions
npm ci
cd ..
firebase deploy --only firestore,storage
firebase deploy --only functions
firebase deploy --only hosting
```

If the functions deploy fails with "User code failed to load ... Timeout after 10000", it is
the CLI's discovery timeout, not your code: set `FUNCTIONS_DISCOVERY_TIMEOUT=60` in the
environment and run it again.

### 7. Make yourself the first admin

The Admin page manages the allowlist, but nobody can reach it until someone is on the list.
In the Firebase console → Firestore, create:

- Collection `allowedUsers`, document ID **your email in lowercase**
- A field `perms` of type map, holding these booleans, all `true`:
  `homePages`, `links`, `documentation`, `images`, `communications`, `admin`

Sign in to the site, open **Admin**, and from there:

- Set the **sender email** and **sender name** (the mailbox from step 4).
- Add your teammates and give each one a role.
- Optionally set the status alert recipients and the public status page's title and logo.

### 8. Fill it in

- **Status → Manage Systems**: add the services you watch. For Google Workspace, enter `INTERNAL`
  as the URL. For other vendors, give their status page address, and an RSS or Atom feed address
  when they have one (feeds are more reliable than reading the page). Bulk Import takes one line
  per system.
- **Home, Links, Documentation, Images**: use the Add buttons on each page.
- **Email groups** (Admin page): the Google Groups or addresses that Communications can send to.
- **Public status page**: put `https://<your-site>/status-embed` in an iframe on your district
  website.

### Optional: staff directory

The Admin page can sync a staff list from a Google Sheet once a day, for name autocomplete when
choosing email recipients. The sheet needs columns A to H in this order: ID, building, username,
email, employee ID, last name, first name, title. Share it (Viewer) with the project's default
compute service account (`<project-number>-compute@developer.gserviceaccount.com`), enable the
Google Sheets API in the project, and enter the sheet ID on the Admin page. Skip this entirely
if you don't need it; everything else works without it.

## Notes from running it

- **The Firebase web SDK is pinned at 10.12.5** (the gstatic imports in `public/js`). Upgrading it
  to 12.x broke popup sign-in on the live site. If you upgrade, test the full sign-in round trip
  before relying on it.
- `statusCheck` and `checkNow` need 512 MiB of memory; at the default 256 MiB they run out while
  fetching every status page at once. This is already set in the code.
- The functions run on **Node 22**, which Cloud Functions retires on 2027-10-31 (deprecated
  2027-04-30). Moving to Node 24 is a change to `firebase.json` and `functions/package.json`.
- Functions use the modular `firebase-admin` imports (`firebase-admin/app`,
  `firebase-admin/firestore`). The older `admin.firestore()` style does not work in v14.
- `legacy-apps-script/` is the earlier Apps Script version of the site. It is kept for history
  and is not needed to run anything.

## Questions

This is maintained by one person in a K-12 technology department, as a working tool, not a
supported product. Issues and questions on GitHub are welcome, but answers may be slow.
