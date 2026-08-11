# Keyloop — Getting the Business Actually Running

This is the checklist for going from "landing page + waitlist" to "real business taking real signups," in the order that actually matters. Most of this takes an afternoon, not a quarter — don't let it become a reason to delay outreach.

## Phase 0 — Right now (no legal entity needed yet)

You do not need an LLC, a business bank account, or a contract to run a waitlist. Keep doing outreach (`SALES_SCRIPT.md`) while the items below happen in parallel.

## Phase 1 — Before you take your first paying customer

- [ ] **Form an LLC.** Cheapest path is your state's Secretary of State site directly (usually $50–$300) or a formation service (Stripe Atlas, Northwest Registered Agent, LegalZoom) if you want it handled for you. This separates your personal assets from anything the business does.
- [ ] **Get an EIN** (free, directly from IRS.gov — never pay a third party for this step).
- [ ] **Open a business bank account** under the LLC. Don't run this through your personal account — it muddies your books and your liability protection.
- [ ] **Write Terms of Service and a Privacy Policy.** You're collecting emails, names, and referral data between agents and their network — you need a privacy policy that says what you do with it. A generator (Termly, Rocket Lawyer) is fine for launch; have a real attorney review before you're handling real transaction data.
- [ ] **Talk to a real estate attorney about the referral structure** — see `PRICING.md`'s RESPA note. This is the one compliance item that's specific to this business (real estate referrals involving lenders/title), not generic startup boilerplate.
- [ ] **Get basic business insurance** (a general liability + E&O policy) once you're handling real transactions between paying customers — not needed for the waitlist phase.

## Phase 2 — Tools to actually run the business day to day

You don't need custom software to start. Use what's already connected in this workspace:

| Job | Tool | What it's for |
|---|---|---|
| Waitlist capture | Netlify Forms | Already wired up in `index.html` — free, no setup beyond deploying |
| Email outreach + follow-up | Gmail / AgentMail | Send the sales-script emails, manage replies |
| Booking calls with interested agents/partners | Calendly | Let people on the waitlist grab 15 minutes with you directly from a link |
| Connecting the waitlist to everything else | Zapier | e.g. "new Netlify form submission → add row to a spreadsheet → send welcome email → notify you on Slack" |
| Scheduling / demos | Google Calendar | Track calls booked through Calendly |

See `AUTOMATION.md` for how to wire these together into an actual working pipeline before you write a line of product code.

## Phase 3 — Payments (only once you're past beta)

- [ ] Set up **Stripe** (or similar) under the LLC, connected to the business bank account.
- [ ] Don't build custom billing code — use Stripe Checkout or Payment Links for the tiers in `PRICING.md` until you have a real product to gate access with.
- [ ] Decide your refund/cancellation policy before the first invoice goes out, and put it in the Terms of Service.

## What NOT to do yet

- Don't incorporate before you have any signups — get the waitlist moving first, form the LLC once you're within a few weeks of charging anyone.
- Don't build custom lead-routing software before you've manually routed a handful of real referrals yourself. Do it by hand (texts, a spreadsheet) for your first 10–20 referrals so you know exactly what the automation needs to do.
- Don't sign any revenue-share or referral-fee agreement with a lender or title company without attorney review — see the RESPA note in `PRICING.md`.
