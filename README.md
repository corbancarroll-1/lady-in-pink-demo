# Lady In Pink Grooming: demo site

2326 N Austin Ave, Georgetown TX 78626 · (512) 431-0131 · 4.8 Google (25)

No-build static site (HTML/CSS/JS). Open `index.html` through any static server to preview.

## Pain points it fixes
- Facebook page only: no prices, no way to request a time except calling
- Appointment-only shop with no hours posted
- Calm, no-kennel approach (its best selling point) isn't explained anywhere

## Look
Young Serif + Figtree. Plum, blush, deep pink, mint. Price-by-size tabs, how-a-visit-works steps, appointment request form.

## Owner edits
- Hours: `data/hours.json` (live open/closed pill and today's row work it out in Central Time).

## To confirm with the owner (tagged on the page)
- All prices by size
- Hours (placeholder Tue to Sat)
- Text-when-ready pickup
- Groomer's name (reviews mention Laura)
- Before/after photos from Facebook

## Built in
- Strict CSP (no inline JS/CSS, no third-party hosts), security headers in `_headers` and `vercel.json`, self-hosted OFL fonts.
- WCAG AA: semantic landmarks, skip link, keyboard tabs and menu, labelled forms with inline errors, axe-core: 0 violations. All motion off under `prefers-reduced-motion`.
- Forms are demo only (client-side checks + honeypot, nothing sent). Wire to a real endpoint and validate server-side before launch.
- Photos: none yet. Real photos from the business's Google/Facebook listing get added next.
