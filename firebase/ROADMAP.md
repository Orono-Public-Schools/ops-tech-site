# OPS Tech Site — Open Work

Live at **https://ops-tech.web.app** (Firebase project `ops-tech-ed432`). The move from Apps
Script finished in July 2026. The full history of what shipped and when is in git: this file
up to commit `22a02b1` has the old, longer version.

## Open

- **Monitored systems:** finish adding them (Status → Manage Systems). Prefer RSS/Atom feeds;
  for Statuspage-hosted vendors, append `/history.rss` to the status page address.
- **ClassLink LaunchPad tile:** a plain URL app pointing to
  `https://ops-tech.web.app/signin.html?sso=1`, assigned to staff (check whether it is done).
- **Node 24:** Cloud Functions deprecates Node 22 on 2027-04-30 and shuts it off 2027-10-31.
  Change `runtime` in `firebase.json` and `engines` in `functions/package.json`, then deploy
  all functions.

## Ideas, anytime

- Compose import from a Google Doc (needs the Docs API); pasting text already works.
- Custom domain (for example tech.orono.k12.mn.us): Hosting → add custom domain, a CNAME in
  district DNS, and the domain added to Auth → Authorized domains.
- Firestore TTL policy on `statusResults/*/history` (an `expireAt` field) so old uptime
  history stops piling up.
