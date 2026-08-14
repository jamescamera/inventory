# Everything I Own

A photo-first inventory for your clothes and everything else you own.

**▶ Live: https://jamescamera.github.io/inventory/**

Or open `index.html` in any browser — one file, no install, no server, no account.

## How it works

**Snap first, sort later.** Photograph a rail, a shelf, or one thing at a time — every photo becomes an item straight away, no form to fill. They sit in a "needs details" queue until you get round to them.

Then fill them in whichever way suits you:

- **Review queue** — one item at a time, *Save & next* to move through the pile
- **✨ AI reading** (optional) — with an Anthropic API key, Claude looks at each photo and fills in the name, category, brand, colour, condition, a rough resale value and a Vinted search term. You check its work. Read the whole backlog in one go, or one photo at a time.

## Features

- 📷 Camera capture and bulk import from your photo library
- 🖼️ Photo-led grid — big tiles, name and price on the image
- 🔍 Search, category chips, sort by newest / A–Z / value / condition
- 💰 Stats bar: items, clothes, estimated worth, potential sale earnings
- ✨ Mark anything for sale and price-check it on Vinted in one tap (site and currency configurable)
- 🎲 Outfit shuffler — picks you something to wear from what you own
- 💾 Everything stored in your browser via IndexedDB, with a downloadable backup file (photos included)

## Notes

Your inventory lives in the browser you use it in — it doesn't sync between devices. Use **Settings → Download backup** to keep a copy or move it across.

The AI feature is entirely optional and off until you add a key. The key is stored in your browser's local storage only — never in this repository, and never sent anywhere except Anthropic's API.
