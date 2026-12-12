# Time Finder

A single-file timezone converter for Singapore, Jakarta, India, UK and San Francisco (Pacific).
No sign-in, no server, no data leaves your browser.

## Use it

- **GitHub Pages (once enabled):** open the Pages URL, then bookmark it or
  pin the tab in Chrome so it's always one click away while you work in
  Gmail, Calendar or chat.
- **Or locally:** download `index.html` and open it in Chrome, then pin
  the tab or bookmark it.

## What it does

- Live clocks for all five zones.
- Convert a date/time from any of the five zones, with tomorrow/yesterday
  flagged when the date rolls over, and a Daytime / Edge / Night flag
  per zone.
- Best times on that date: the top 3 Singapore-anchored hours, ranked by
  how many zones land in daytime. No hour puts all five in 9–5, because
  Singapore and San Francisco are 15–16 hours apart — the winner is usually
  around 5pm Singapore (afternoon India, morning UK, very late night /
  early morning San Francisco).
- Copy a paste-ready summary for WhatsApp / email, plus a Discord
  `<t:…:F>` timestamp.
- San Francisco is optional: untick "Include San Francisco" to rank just
  SG / India / UK.

UK (GMT ↔ BST) and San Francisco (PST ↔ PDT) daylight saving are handled by the
browser's built-in timezone data — there is no hard-coded offset table.

## Install it as an app

The repo now ships a web app manifest (`manifest.webmanifest`), app icons
and a small service worker (`sw.js`), so Time Finder can be installed on
your phone's home screen and opened like an app — no address bar, blue
theme colour, and it works offline after the first visit.

- **Android (Chrome):** open the Pages link, tap ⋮ → **Install app** (or
  **Add to Home Screen**).
- **iPhone (Safari):** open the Pages link, tap Share → **Add to Home
  Screen**.
- **Desktop (Chrome):** open the Pages link, click the install icon in
  the address bar.

Install only works over https, so this needs GitHub Pages enabled first
(see above). The icon is a single SVG (`icon.svg`, blue clock) because
GitHub's file-push route rejects binary PNGs; the PNG versions
(`icon-192.png` / `icon-512.png`) exist locally if you ever want them
uploaded as well.
