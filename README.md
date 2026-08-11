# Keyloop

AI automation for real estate referral networks. Keyloop routes new buyer/seller leads to the right agent, and keeps the agent's circle of lenders, inspectors, and contractors on an automated follow-up loop — so referrals in both directions don't go cold.

This repo is the landing page + waitlist for the pre-launch phase.

## Name

**Keyloop** — "key" for real estate, "loop" for the referral network that runs on autopilot. Domain suggestions to check: `keyloop.ai`, `keyloop.io`, `getkeyloop.com`. If any of those are taken or don't feel right, the name is easy to swap — it only appears in `index.html` (search for "Keyloop") and in the footer/meta tags.

Backup names considered, in case you want to A/B test: **Referloop**, **Circleclose**.

## What's in this repo

- `index.html` — the full landing page (self-contained, no build step, no dependencies).
- `netlify.toml` — minimal config so the site deploys correctly on Netlify.
- `SALES_SCRIPT.md` — scripts for calling/texting agents and outreach-partners (lenders, inspectors, contractors) to get them on the waitlist.

## How the waitlist works

The signup form uses **Netlify Forms** — no backend or database needed:

1. Deploy this repo to [Netlify](https://app.netlify.com) (drag-and-drop the folder, or connect the GitHub repo — new site from Git).
2. Netlify auto-detects the form (`data-netlify="true"` on the `<form>` in `index.html`) at deploy time.
3. Submissions show up in your Netlify dashboard under **Forms**. You can turn on email/Slack notifications for each new signup there for free.
4. A hidden honeypot field (`bot-field`) filters basic spam bots.

If you'd rather not use Netlify, the same form works on Vercel/GitHub Pages if you swap the submit handler in `index.html` for a Formspree, Google Form, or Airtable endpoint — the form fields (`name`, `email`, `role`, `market`) stay the same either way.

## Deploying

Quickest path:

```bash
# From this folder
npx netlify-cli deploy --prod
```

Or connect the repo in the Netlify dashboard (New site from Git → pick this repo → publish directory `.` → deploy). No build command needed.

## Before you launch

- [ ] Swap the footer/contact email placeholder for a real inbox (don't publish a personal Gmail on a public page — set up `hello@yourdomain` once you pick one).
- [ ] Buy the domain and point it at the Netlify site.
- [ ] Turn on Netlify's email notification for new form submissions so you see signups in real time.
- [ ] Update the founder photo/initials block once you're ready to put a face on it.
