# nettworks website

Static site for a vendor-neutral network analysis consultancy. Plain HTML and CSS: no build step, no JavaScript, no cookies, no external fonts or scripts.

- `index.html`: English home page
- `de/index.html`: German home page
- `legal.html`, `de/impressum.html`: legal notice and privacy (the German page is the binding one)
- `assets/`: stylesheet, favicon, images

## Before going public

Replace every placeholder (search for `CONTACT_EMAIL`, `VORNAME`, `FIRST NAME`, `todo`):

- contact email (both home pages and both legal pages)
- name and postal address in the Impressum (required for business sites in Germany, § 5 DDG)
- VAT ID line, or a note on the small-business rule (§ 19 UStG)
- date of the privacy statement

## Publishing

GitHub Pages: Settings > Pages > Deploy from a branch > `main` / root. `404.html` assumes the site lives at `/nettworks/`; adjust its links if the repo name or a custom domain changes this.
