# Waitlists

Small static landing pages that collect waitlist signups into one Google Form.

| Page | What it is |
|---|---|
| `earlyapply/` | Earlyapply: new roles pulled from companies' own job boards, filtered to you. Never applies for you. |
| `hypewall/` | Hypewall: a real, sourced line on your lock screen. Anime, Stoic and Scripture variants. |
| `seersay/` | Seersay landing page. |
| `privacy.html` | Shared privacy page. |

## Connect the form

Every page reads `config.js`. Set `formUrl` and the `entries` field ids to your Google Form's `formResponse` endpoint; `setup-form.gs` is an Apps Script helper for creating the form. Until `formUrl` is set, the pages tell visitors the form isn't connected instead of losing signups silently.

Optional: `goatcounter` for analytics and `contact` for the inbox shown on the privacy page.

No build step: plain HTML, CSS and JS served by GitHub Pages.
