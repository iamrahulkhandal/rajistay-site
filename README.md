# Rajistay site

Public pages for the Rajistay hotel check-in app, served at https://rajistay.aeorbit.com/ by nginx on the
Aeorbit-app server (from `/var/www/rajistay/site`; the API is at `/api`, the app's web build at `/admin`).
The old GitHub Pages copy (https://iamrahulkhandal.github.io/rajistay-site/) is what app 1.0.0 links to.

Deploy:

```bash
rsync -a --delete --exclude .git --exclude .gitignore --exclude README.md ./ Aeorbit-app:/var/www/rajistay/site/
```

- `index.html`: what Rajistay is, contact
- `privacy.html`: privacy policy (Play Store "Privacy policy" link)
- `terms.html`: terms of use
- `delete-account.html`: how to delete an account (Play Store "Delete account URL")
- `u.html`: the guest upload page for the links staff send (`/u/<token>`, nginx serves it for every `/u/` path).
  English and Hindi; card photos or the e-Aadhaar PDF go to `/api/v1/public/links/<token>`.

Plain HTML and one stylesheet, no build step and no trackers. The logo (`icon.svg`) is generated with the app
icon; Inter is self-hosted in `fonts/`. Keep the facts in sync with the API (retention years, code and link
expiry) when they change.
