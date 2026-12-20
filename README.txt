DAYLIGHT AND EYE DIARY — HOME SCREEN APP

This folder is a Progressive Web App (PWA) package. It needs to be hosted on an HTTPS website before your mom can add it to her phone's home screen. Opening index.html directly as a file is not enough for installation, location permission, or offline app-shell support.

EASIEST PUBLISHING OPTION: NETLIFY DROP
1. On a computer, open https://app.netlify.com/drop
2. Drag the ENTIRE unzipped folder named daylight-eye-diary-pwa onto the page.
3. Netlify will publish it and give you an https://...netlify.app address.
4. Open that address on your mom's phone.

ADD TO IPHONE
1. Open the website in Safari.
2. Tap Share (the square with the upward arrow).
3. Choose Add to Home Screen.
4. Keep the suggested name and tap Add.

ADD TO ANDROID
1. Open the website in Chrome.
2. Tap the three-dot menu.
3. Choose Install app or Add to Home screen, then confirm.

IMPORTANT NOTES
- The diary and settings are stored in the browser on that phone. They do not automatically sync to another phone. Use Settings > Backup and delete > Copy backup periodically and keep the backup safe.
- Weather and place search need an internet connection. The app shell can open offline after its first successful visit, but live weather cannot update offline.
- The app uses MET Norway for weather and Open-Meteo geocoding for place search.
- This package adds the installable web-app shell and icons; it does not change the app's medical content or replace clinical advice.
