# Leave Stacker 2027: launch checklist

## 1. Domain (10 min)
Buy a domain on Cloudflare (you already have an account). Ideas, availability unchecked:
leavestacker.co.uk, leavestacker.com, stackmyleave.co.uk, bookmyleave.co.uk.
Then find and replace `YOURDOMAIN` in every file with your domain (e.g. `leavestacker.co.uk`).
Files that contain it: index.html, bank-holidays-2027.html, about.html, privacy.html, robots.txt, sitemap.xml, CNAME.

## 2. Hosting on GitHub Pages (20 min)
1. Create a public repo, e.g. `Stigg86/leave-stacker`, and upload every file in this folder.
2. Repo Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Custom domain: enter your domain and tick "Enforce HTTPS" once it's available.
4. In Cloudflare DNS for a root domain, add four A records for `@` pointing to GitHub Pages:
   185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   and a CNAME record `www` -> `stigg86.github.io`. Set them to "DNS only" (grey cloud) until HTTPS works.

## 3. Google Search Console (10 min)
Add the domain at search.google.com/search-console, verify via Cloudflare DNS, and submit `sitemap.xml`.
This gets you into Google before the January rush.

## 4. AdSense (apply today, approval can take days or weeks)
1. Sign up at adsense.google.com with the site URL.
2. Put your publisher ID (ca-pub-...) into: the commented script in index.html `<head>` (then uncomment it),
   and ads.txt (`pub-...`, without the `ca-`).
3. In AdSense > Privacy & messaging, create a European regulations (GDPR) message for the site.
   This is Google's free consent banner, required for UK and EU visitors.
4. Once approved, create a display ad unit and paste its `<ins class="adsbygoogle">` code inside the two
   `<div class="ad">` boxes in index.html (replace the "Ad space" text).

## 5. Affiliate links
- Booking.com: booking.com/affiliate-program now routes you to sign up through CJ. Once approved, put your
  tracking deep link into `HOTEL_URL` in index.html, keeping `{in}` and `{out}` where the dates go.
- Skyscanner (flights) runs through Impact. Flight links can be added the same way later.

## 6. Launch push (first week of January)
- Post your own result with "Share my plan" in a few WhatsApp groups, on Reddit (r/UKPersonalFinance, r/AskUK,
  being upfront that you made it), and to the Tipsy X account.
- Each shared link opens the planner with the sharer's settings, and shows the preview image (og.png).
