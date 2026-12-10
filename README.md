# baby-joey-site

The public website for the Baby Joey iOS app, at **https://babyjoey.app**, served by GitHub Pages from `main` (custom domain set, HTTPS enforced). The app's code is in the private `hexsecs/baby-joey` repo.

- `index.html`: the landing page. Every claim on it matches the App Store listing (`docs/app-store/listing.md` in the app repo), which is checked against the code.
- `privacy.md`: the privacy policy. Keep it in step with the App Store privacy label ("Data Not Collected") and the app's `PrivacyInfo.xcprivacy`. App Store Connect links to `https://babyjoey.app/privacy`, and so do the paywall and the Your data screen.
- `support.md`: contact and FAQ. Its menu paths follow the app's current screens; recheck them whenever navigation changes, and before each App Store submission.
- `_layouts/default.html` and `assets/site.css`: the one layout, in Dusk Pastel with light and dark. System fonts only: the site loads nothing from any other host and sets no cookies. Keep it that way.

`support@babyjoey.app` forwards through Namecheap email forwarding.

Preview locally with Jekyll (`bundle exec jekyll serve`, or any Jekyll 3.x as GitHub Pages uses).
