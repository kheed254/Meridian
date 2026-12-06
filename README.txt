MERIDIAN APP PACKAGE (installable web app + APK route)

1) HOST IT: upload everything in this folder to any HTTPS host
   (Netlify, Cloudflare Pages, Vercel, your own domain). HTTPS is required.
2) INSTALL AS AN APP (no APK needed): open the hosted link in Chrome on Android,
   menu > "Install app" / "Add to Home screen". It opens full screen like an app.
3) MAKE A REAL APK: go to pwabuilder.com, paste your hosted link, choose Android,
   download the package, sign it, and install the APK (or upload the AAB to Google Play).
4) Edit start_url / name in manifest.webmanifest if your domain or brand changes.
