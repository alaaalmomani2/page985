# AppSentra website (static, GitHub Pages)

Arabic (default, RTL) at `/`, English at `/en/`. Pages: home, privacy policy, data deletion, support.
No build step, no external scripts, fonts or trackers. Images are original SVG illustrations (not app screenshots).

## 1. Fill in the placeholders (highlighted yellow on the page)
Search the files for `[` ... `]` and replace: company name, email, date, company profile paragraph,
and the DNS resolver sentence in the privacy policy (must name the resolver the app really uses).
Quick way (Linux/Mac/Termux): `sed -i 's/\[اسم الشركة\]/YourCompany/g; s/\[Company name\]/YourCompany/g; s/\[البريد الإلكتروني\]/you@example.com/g; s/\[Email address\]/you@example.com/g' *.html en/*.html`

## 2. Upload to the repository
Repository: https://github.com/alaaalmomani2/page985 . Upload the CONTENTS of this folder to the repo root
(index.html must be at the root), including the hidden `.nojekyll` file if your uploader allows it (optional).

## 3. Turn on Pages
Repo -> Settings -> Pages -> Build and deployment -> Deploy from a branch -> `main` / `(root)` -> Save.
The address becomes https://alaaalmomani2.github.io/page985/ . Use `.../page985/privacy.html` as the Play Console privacy-policy URL.

## Keep it true
- Replace "Coming soon to Google Play" with a real link only after the app is published.
- Update the "Product status" note when the firewall feature is proven.
- The site says what the app does today; do not add claims such as "secure VPN", "hides your IP" or "unblocks sites".
