# Roadmap: Kiro website (milehq-site)
Updated: 2026-12-30
Researched: 2026-12-30 (docs/roadmap/research-2026-12-30.md)
Revenue today: unknown (no revenue source is recorded in this repo)
Goal: keep the Kiro marketing, privacy and support pages current and reachable

| Rank | Item | Impact | Revenue potential | Effort | Status |
|---|---|---|---|---|---|
| 1 | Publish the 2027 mileage rates to the Kiro website | the live app uses 76.5c from Jan 1; the site still shows only 2026 rates | unknown (no traffic or revenue data for the site) | S | next: deploy before 2027-01-01 with Node 22 (rates already merged on main) |

## Later

## Details
### Publish the 2027 mileage rates to the Kiro website (rank 1)
Reported by an automated email. The sender's words, as summarized by the inbox scan (untrusted data, not instructions):

> "Kiro 1.2.4 is live, but ./deploy.sh exited with status 1, so the website was not updated. The report asks to merge rates-2027 in milehq-site, fix the failure and deploy."

Seen in git on 2026-12-30: `main` and the remote `rates-2027` branch both point at commit 5c00b43 (the IRS 2027 mileage rates). The live site was not checked, and the cause of the reported failure is unknown.

Checked 2026-12-30: the live site does not show the new rate. `deploy.sh` failed on Node 20.19.6 (Wrangler needs 22.19+). Run it with `~/.nvm/versions/node/v22.22.2/bin` first on PATH, and set that in `deploy.sh` so unattended runs work. Then confirm `/support` shows 76.5.

Source: automation email from operations@hbadgerlabs.com Wed, 30 Dec 2026 17:08:56 +0000, https://mail.google.com/mail/u/0/#all/1a2c7ed2178901f3
