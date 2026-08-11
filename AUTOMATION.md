# Keyloop — Running the Business on Automation (Before the Product Exists)

The whole pitch is "AI automation." You can start living that promise today, manually assembled from tools you already have connected, without writing a line of product code. This is the pipeline to wire up.

## The pipeline

```
Waitlist signup (Netlify Form)
        │
        ▼
Zapier catches the submission
        │
        ├──► Row added to a spreadsheet (your waitlist CRM for now)
        ├──► Welcome email sent automatically (via Gmail/AgentMail)
        └──► You get notified (Slack/email/text) so you can personally follow up
        │
        ▼
Hot leads (agents/partners who reply "yes, tell me more")
        │
        ▼
Calendly link → 15-min intro call booked directly on your calendar
```

This is your actual MVP: a waitlist, an inbox, a calendar, and a spreadsheet. Most successful pre-launch businesses run on exactly this for months.

## Step-by-step setup

### 1. Connect the waitlist to a spreadsheet
Once `index.html` is deployed on Netlify, every submission lands in the Netlify dashboard under **Forms** — that's your submissions table on day one, no setup required. For a real-time email on every new signup, turn on **Site settings → Forms → Form notifications → Email notification** in the Netlify dashboard and point it at `shane@boukorrasgroup.com`.

If you want the data in a Google Sheet too (e.g. to sort/filter or hand to someone else), that needs one manual step first: authorize Google Sheets in Zapier at https://mcp.zapier.com/mcp/servers/adfbaafb-9af2-4a6d-9e79-6ad896b7fd07/app-auth/GoogleSheetsV2CLIAPI. Once connected, ask and I'll create the sheet with columns: name, email, role, market, date added, contacted (Y/N), status (waitlist / call booked / beta / declined). Worth knowing up front: Zapier's Netlify integration only exposes a "trigger a redeploy" action, not a live "new form submission" feed — so this sheet gets filled in by pasting Netlify's export or by me adding rows when you share new signups, not by a fully automatic pipeline. The Netlify dashboard + email notification above is the part that's actually real-time.

### 2. Auto-send a welcome email
✅ Draft ready — a "You're on the Keyloop waitlist" email is saved in your Gmail drafts (`shane@boukorrasgroup.com`), with a placeholder for the recipient's first name and the Calendly link already in it. Fastest path right now: copy it per new signup until volume makes that annoying, at which point wiring Gmail into the same Zapier pipeline (once Sheets is connected) can automate the send.

### 3. Give hot leads a way to book time with you directly
✅ Done — the **Keyloop Intro Call** event type (15 min) is live: https://calendly.com/shane-boukorrasgroup/keyloop-intro-call. It's already dropped into `SALES_SCRIPT.md` and the waitlist success message on the landing page. This is the single highest-leverage automation available right now: it turns "let me find a time" into a booked call with zero back-and-forth.

### 4. Route your first real referrals by hand — on purpose
Before automating referral routing, do it manually for the first 10–20 real ones: a text to the right person in your circle, a spreadsheet row to track whether it converted. This tells you exactly what the automated version needs to do, and it's the fastest way to validate the whole concept without building anything.

## Status

- ✅ Calendly intro call — live
- ✅ Gmail welcome-email draft — saved
- ⏳ Google Sheets waitlist CRM — waiting on you to authorize Google Sheets in Zapier (link above), then say the word and I'll build it
- 🔲 Netlify email notification — one toggle in your Netlify dashboard once the site's deployed (Site settings → Forms → Form notifications)
