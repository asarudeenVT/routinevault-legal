# Hosted site templates

These pages are ready to host on GitHub Pages, Netlify, Cloudflare Pages or any static host.

## Before publishing

1. Replace:
   - `[APP STORE URL]` with the final App Store product URL.
   - `[SUPPORT EMAIL]`, `[PRIVACY EMAIL]` with real addresses.
   - `[SUPPORT URL]` with the hosted support page URL.
   - `[DATE]`, `[LEGAL ENTITY / DEVELOPER NAME]`, `[LEGAL ENTITY / ADDRESS]`,
     `[SUPPORT HOURS / SLA]`.
2. Have the Privacy Policy and Terms reviewed for your jurisdiction.
3. Remove the “Template for legal review” notes after review.
4. Use the hosted Privacy Policy and Support URLs in App Store Connect and the app’s review notes.
5. Keep `assets/icon.png` and `assets/home.png` alongside the pages, or replace them with final
   marketing screenshots.

## Local preview

```bash
cd docs/site
python3 -m http.server 8080
# open http://localhost:8080
```

## App Store Connect

- Privacy Policy URL → hosted `privacy.html`
- Support URL → hosted `support.html`
- Marketing URL → optional hosted `index.html`
