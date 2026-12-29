# nbarumors-sitemap

A copy of https://nbarumors.cc/sitemap.xml, served from GitHub Pages at
https://sitemap.nbarumors.cc/sitemap.xml.

Why: since September 2026 Google Search Console has never read any sitemap
served from nbarumors.cc on Vercel ("Couldn't fetch", no Last read), although
every check of the file passes and pages are crawled normally. Other Vercel
sites report the same, and one found the identical file read within minutes
from another host. This repository tests that.

`.github/workflows/mirror.yml` fetches the live sitemap every hour, refuses a
copy with fewer than 1,000 URLs, commits it when it changed and deploys it.
The URLs inside still point at nbarumors.cc; only the sitemap file moves.

If Search Console reads this copy, keep it and submit it. If it does not,
the cause is not Vercel's hosting, and this repository can be deleted.
