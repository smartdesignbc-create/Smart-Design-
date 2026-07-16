# Smart Design Business Operations — Website

A single self-contained file: `index.html`. No build step, no dependencies, no server required — open it in a browser and it works.

---

## ✅ Status: Complete

Your WhatsApp number (`086 987 1999`) and business phone number are both live throughout the site — every WhatsApp button, the contact card, and the footer link are all wired up correctly. Nothing is a placeholder anymore.

**One thing still worth doing on your end:** you mentioned WhatsApp Business isn't fully set up yet and you'll test it once it is. Once that's done, click a "WhatsApp Us" button on the live site yourself to confirm the chat opens correctly with your number before telling anyone else the site is live.

---

## How to publish this site

Full step-by-step instructions are in the separate **VERCEL-DEPLOY.md** file included alongside this one — covers deleting the old project, creating the new one, and testing it once live.

Quick summary: you're redeploying as a new Vercel project named "smart-design-operations." Vercel's free plan is technically for non-commercial use only, but you've made an informed decision to accept that risk for now rather than pay before you have paying clients — see VERCEL-DEPLOY.md for the full reasoning and fallback options (Netlify, Cloudflare Pages) if it's ever needed.

---

## Your plan going forward (for reference)

- **Vercel** — for your own site, accepted informally for now, free
- **Cloudflare Pages** — the platform to actually use for client dashboard/website deployments once you have paying work, since it explicitly allows commercial use for free
- **Cloudflare Registrar** — for buying a domain on a client's behalf once they specifically need one (not before — no reason to spend money before there's a paying job attached to it)

You don't need any of this set up until you actually have a paying client asking for it. No point paying or configuring ahead of need.

---

## What's in the site

- **One page, single-page-app style navigation** — Home, About, Solutions, Industries, Resources, Case Studies, Contact, plus Privacy Policy and Terms, all inside one file. The nav switches between sections without reloading the page.
- **No contact form** — by design. All enquiries route through WhatsApp.
- **Top banner:** "We Build Dashboards & Websites. Smart, Simple, Professional." — brand blue, matches your logo color.
- **Problem/Solution section** (first thing on the page): pain-point stickies → spreadsheet-to-dashboard showcase → 5 priced tools → website offer, all with scroll animations.
- **Reactive message bubbles:** short encouraging lines pop up as someone scrolls through 9 key moments on the page. Fully automatic, no action needed.
- **Privacy Policy:** honest and short — no forms, no tracking, WhatsApp conversations governed by WhatsApp's own policy.

---

## If you want to change something later

Everything — colors, text, prices, the toast messages — lives in this one HTML file. You can either:
- Bring it back to me here and describe the change, or
- Hand it to a developer — it's plain HTML/CSS/JavaScript, no framework, so any web developer can read and edit it directly.

Key things to know if editing directly:
- Colors are defined once at the top of the file under `:root` — change a color there and it updates everywhere that uses it.
- The 5 tool prices and the website price are plain text inside `<div class="sol-price">` and `<div class="web-price">` tags — easy to find and edit.
- The 9 toast messages are all together in one place in the JavaScript, in a section labelled `toastMap`.

---

## Support

Questions about this file, or want changes made — just come back here with the file and your request.
