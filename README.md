# Stránka pozvánek (GitHub Pages)

Obsah repozitáře `mystorie-app.github.io` (zdroj je tady v `pozvanky_web/`).
Pozvánka do události vede na `https://mystorie-app.github.io/p/KÓD`.

- `.well-known/assetlinks.json`: Android App Links. Otisky SHA-256: podpis Google Play
  a upload klíč (`android/upload-keystore.jks`).
- `.well-known/apple-app-site-association`: iOS Universal Links (Team ID 4GDAWN754A).
- `404.html`: každá cesta `/p/KÓD` (GitHub Pages pro neexistující cestu vrací 404.html).
- `.nojekyll`: jinak GitHub Pages složku `.well-known` nezveřejní.
