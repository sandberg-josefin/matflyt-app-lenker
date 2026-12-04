# app.matflyt.com

Lite nettsted som bare finnes for app-lenkene til matflyt. GitHub Pages,
domene app.matflyt.com (CNAME hos Loopia).

- `.well-known/assetlinks.json`: Android (SHA-256 for Play-signeringsnokkelen).
- `.well-known/apple-app-site-association`: iOS (Team ID + bundle ID).
- `index.html`, `404.html`, `no/last-ned/index.html`: sender nettleseren
  videre til samme sti pa matflyt.com, med sporringen (`?kode=...`) i behold.
- `.nojekyll`: uten den serverer ikke GitHub Pages `.well-known/`.

Har mottakeren appen, apner lenken appen. Ellers havner hun pa
matflyt.com/no/last-ned.
