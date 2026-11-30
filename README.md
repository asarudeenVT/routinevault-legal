# RoutineVault legal & support site

Hosted with GitHub Pages at:

- Landing: https://asarudeenvt.github.io/routinevault-legal/
- Privacy: https://asarudeenvt.github.io/routinevault-legal/privacy.html
- Terms: https://asarudeenvt.github.io/routinevault-legal/terms.html
- Support: https://asarudeenvt.github.io/routinevault-legal/support.html

These are the URLs used in App Store Connect and in the app's review notes.

## Update the site

```bash
cd docs/site
# edit the HTML
git add .
git commit -m "Update RoutineVault legal pages"
git push
```

The live site is deployed from the `main` branch of
`asarudeenVT/routinevault-legal`. The files in this folder are the source of
truth; copy them to that repository before pushing.

## Before publishing a change

1. Keep the effective date current.
2. Do not add medical claims, dosing guidance or unsupported feature claims.
3. Keep the support email `info@qshoppro.com` monitored.
4. Re-check the App Store privacy answers if data handling changes.

## Local preview

```bash
cd docs/site
python3 -m http.server 8080
# open http://localhost:8080
```

## App Store Connect

- Privacy Policy URL → `https://asarudeenvt.github.io/routinevault-legal/privacy.html`
- Support URL → `https://asarudeenvt.github.io/routinevault-legal/support.html`
- Marketing URL → `https://asarudeenvt.github.io/routinevault-legal/`
