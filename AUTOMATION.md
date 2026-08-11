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
Once `index.html` is deployed on Netlify, every submission lands in the Netlify dashboard under **Forms**. Use a Zapier "Netlify Forms" or webhook trigger to push each new submission into a Google Sheet — that sheet is your waitlist CRM until you need more than that. Columns to track: name, email, role, market, date added, contacted (Y/N), status (waitlist / call booked / beta / declined).

### 2. Auto-send a welcome email
Chain a second Zapier step off the same trigger: send a short "you're on the list" email immediately, so nobody waits days to hear from you. Keep it short:

> Subject: You're on the Keyloop waitlist
>
> Hey [name] — you're in. I'll reach out personally as we open up beta access in [market]. In the meantime, reply to this email anytime with questions.
>
> — Shane

### 3. Give hot leads a way to book time with you directly
Set up one Calendly event type — "Keyloop intro call," 15 minutes — and drop that link in your follow-up texts/emails from `SALES_SCRIPT.md` for anyone who says "tell me more" instead of playing phone tag. This is the single highest-leverage automation available right now: it turns "let me find a time" into a booked call with zero back-and-forth.

### 4. Route your first real referrals by hand — on purpose
Before automating referral routing, do it manually for the first 10–20 real ones: a text to the right person in your circle, a spreadsheet row to track whether it converted. This tells you exactly what the automated version needs to do, and it's the fastest way to validate the whole concept without building anything.

## What I can set up for you right now

I can actually configure some of this in this session if you want:
- Create the Calendly "Keyloop intro call" event type
- Set up a Gmail/AgentMail welcome-email draft template
- Build the Zapier connection from Netlify Forms → Google Sheet → welcome email

Say the word on any of these and I'll wire it up — each one touches your real connected accounts, so I'll walk through what it'll do before creating anything.
