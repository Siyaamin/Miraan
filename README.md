# MIRAAN Website

A timeless essential.

A simple, static website for MIRAAN. It is a single file (`index.html`) with the logo texture, product photos, fonts setup and all pages built in. No build step, no installs.

## Pages
Home · Collection · Care & FAQ · Contact · About, plus a page for each available product.

## Files
- `index.html` the whole website
- `.nojekyll` tells GitHub Pages to serve the file as-is
- `README.md` this guide

## Editing
Near the bottom of `index.html`, find the `CONFIG` block:
- `tagline`: the brand tagline
- `email`: your contact email (shown once filled in)
- `pay` (on each product): that piece’s Stripe payment link
- `instagram`: Instagram username (no @)
- `reviews`: customer reviews (`text`, `name`, `stars`)
- `products`: each piece (`cat`, `name`, `soon`, `oos`, photos, `details`)
  - `soon:true` shows a Coming Soon pop-up (add `oos:true` for Out of Stock + waitlist); `soon:false` opens the product page
  - `details` holds the Materials / Sizing / Details lines

Photos are stored inside the file, so the easiest way to add or change them is to ask Claude to update the file and replace `index.html` with the new version.

## Hosting

### GitHub Pages (free)
1. Create a new repository and upload these files.
2. Go to Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Your site appears at `https://<username>.github.io/<repo>/`.
4. Custom domain: in Settings → Pages, enter your domain, then add the DNS records GitHub lists in your GoDaddy DNS settings.

### Netlify or Cloudflare Pages (free)
1. Connect this repository (or drag the folder in).
2. No build command; publish directory is the repository root.
3. Add your custom domain and copy the DNS records into GoDaddy DNS.

### GoDaddy hosting (cPanel)
Upload `index.html` into `public_html` using File Manager.

## One checkout for the whole cart
See `checkout-worker/SETUP.md`.
