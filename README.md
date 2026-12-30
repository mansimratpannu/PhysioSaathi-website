# Physio Saathi — Website

The marketing website for the [Physio Saathi](https://github.com/mansimratpannu/PhysioSaathi) physiotherapy companion app. This is a separate repository from the Android app.

## Files

- `index.html` — the complete one-page website (hero, about, features, how it works, app showcase, patient/doctor/family, story, download). Screenshots and the logo are embedded in the file, so there are no image folders to manage and no external dependencies.
- `privacy.html` — Privacy Policy page (**draft placeholder** — publish the final policy here).
- `terms.html` — Terms and Conditions page (**draft placeholder** — publish the final terms here).

## Publish with GitHub Pages

1. Push this repository to GitHub.
2. Open the repository on GitHub → **Settings** → **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/ (root)`**, then **Save**.
5. After a minute or two, the site is live at `https://<username>.github.io/<repository-name>/`.

## Download button

All Download buttons (and the QR code in the download section) currently point to the latest Android APK from the app repository:

```
https://github.com/mansimratpannu/PhysioSaathi/releases/download/latest-debug/PhysioSaathi-debug.apk
```

When the app is published on Google Play:

1. In `index.html`, replace every occurrence of the APK URL above with the Play Store listing URL.
2. Regenerate the QR code so it encodes the new URL (the QR is an inline SVG in the download section — any QR generator that outputs SVG works), or remove the QR block.
3. Update the button label from "Download Android APK" to "Get it on Google Play" and remove the "allow installation" note.

## Updating screenshots

Screenshots are embedded as base64 WebP data URIs inside `index.html` (search for `data:image/webp;base64,`). To swap one, resize the new screenshot to about 520 px wide, convert it to WebP at quality ~72, base64-encode it, and replace the old data URI. Keep the total file size reasonable (currently under 1 MB).

## Contact

kmansimrat16@gmail.com
