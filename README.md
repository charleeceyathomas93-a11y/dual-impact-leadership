# Dual Impact Dental Leadership Institute website

Static site for dualimpactdentalleadership.com, hosted on Vercel (project `dual-impact-leadership`). Every push to `main` publishes the site.

## Files

- `index.html`, `programs/`, `mentorship/`, `about/`, `contact/`, `404.html`: the pages
- `assets/site.css`: styles, matching the Dual Impact Dental Academy brand (navy `#1B3A6B`, gold `#C9A84C`, Georgia headings)
- `assets/layout.js`: the shared header, top banner and footer for every page, plus the Calendly booking link (`CAL`)
- `vercel.json`: redirects from the old WordPress addresses and cache settings

## Common edits

- **Booking link:** change `CAL` at the top of `assets/layout.js` and the "Choose a time" link in `contact/index.html`.
- **Top banner text:** the `ribbon` line in `assets/layout.js`.
- **Founder photo:** served from the academy site at `/images/director.jpg`.
