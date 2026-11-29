# Level 3 · Build

Your dashboard, pages and site. Live and backed up.

## How it flows
Cream = you. Purple = Claude. Numbers = order.

![Why build in Claude](images/flow-3.1.png)

![Keys without fear](images/flow-3.2.png)

![Your website in one go](images/flow-3.3.png)

![Live, with forms into your CRM](images/flow-3.4.png)

![Your founder dashboard](images/flow-3.5.png)

## 1. Why
You own every file. Change anything by asking.

**Is this safe?**
- Everything stays on your computer. Claude saves as it goes, so anything can be undone.
- Nothing goes live until you say so.
- Your form key goes in Cloudflare's encrypted secrets, typed by you. Never in the chat or your files.

## 2. Set up
**Go live (Cloudflare)**
1. Make a free Cloudflare account. It puts your pages live.

**Your dashboard**
1. Say **build my dashboard**.
2. Answer Claude's questions: what to track, and which tools you use (CRM, Xero, Airtable). Claude connects them.
3. No CRM for client details? The dashboard keeps them for you, private.
4. Claude builds a private dashboard in your Claude account: one page per section (Finance, Sales, Marketing and the rest), live from your Level 2 tools. It only reads.
5. Click **Install app**. It sits on your computer like any other app.

**Your website and landing pages** (`site/`)
1. Say **build my website**.
2. Claude builds the whole site in one go, from your brain and design system.
3. Happy with it? Say **go live**. Claude puts it live on Cloudflare.
4. Your domain: say **connect my domain**. Claude adds it to Cloudflare and keeps your email working. You paste 2 nameservers into your domain company (Namecheap: **Domain List**, **Manage**, **Nameservers**, **Custom DNS**). Claude finishes the rest.

Claude uses the Founder OS site starter: plain Astro, optional templates in `site/templates/` (landscaping, trades, health and wellness, beauty, services), and a quote form that sends leads to GoHighLevel or any CRM.

Want more GoHighLevel page designs? Damn Good Funnels is free for your own business. Download it yourself (see `site/README.md`).

**Keys for your forms**
1. Say **help me with a key** (your forms need a GoHighLevel key).
2. Paste it in yourself. Never paste a key into the chat (see `library/Security.md`).

## Your dashboard: two ways
**In Claude (included).** A private page in your Claude account, reading your Level 2 connections. Live, no keys, nothing to host. For you.

![Your dashboard in Claude](images/dashboard-in-claude.png)

**A live app for your team (add-on).** Your own app on your own web address. Your team and crew log in and update it (job stages, who's on site). Numbers come in two ways:

- **Hourly, no keys:** a Claude agent copies in Xero, Stripe and calendar numbers every hour.

![Live app, updated hourly by a Claude agent](images/dashboard-live-app.png)

- **Fully live, with keys:** one key per tool, kept in Cloudflare secrets. Xero also needs a small developer app.

![Live app, fully live with keys](images/dashboard-live-app-keys.png)

It's on the web, so login and keys need care. Driven Young sets it up ($1,000 setup), or do it with Claude yourself. Most start in Claude and add the app when the team needs it.

## Your website
- **Rebuild it here (most people).** Say **rebuild my website from <your address>**. Claude keeps what works, rebuilds it on your brand and links it to your Founder OS. No more web developer bills.
- **Google search brings lots of work?** Talk to an SEO expert before you move.
- **Sell on Shopify?** Stay there. Use the Founder OS around it.

## 3. Make your own
Say **build a landing page for my main offer.**
Quick wins: job ad page, how-to from a video, client welcome pack.

## 4. Check
- [ ] Dashboard live, at least one module on real data
- [ ] Website built or rebuilt from your brain and design system
- [ ] One landing page live with a working form
- [ ] Form key stored safely (password manager + Cloudflare secret)

Next: Level 4 · Streamline.

---
Driven Young Founder OS · licensed to one business · see LICENSE.md
