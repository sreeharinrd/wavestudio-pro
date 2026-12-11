WAVESTUDIO PRO — PRODUCT WEBSITE

Open index.html in a browser. No build process, external fonts, libraries, or network requests are needed.

1. Replace the illustrative app screenshots in assets/ with your real screenshots. The supplied sample SVGs are not screenshots of the shipping app. To use PNG or WebP, change each corresponding img src in index.html (recording.svg is used twice). The frames are designed around a 1:2 screen aspect ratio; other sizes are contained rather than stretched. Remove the placeholder labels and update the image alt text after replacing them. The waveform logo is a temporary website brand mark; replace the two brand mark SVGs with your official app logo if desired.
2. Once the Play listing is publicly available, set data-play-url on the link with id="play-link" in index.html to the verified listing URL (expected package: com.wavestudiopro.recorder). The final call to action currently opens an availability email and does not claim the app is published. Update the copyright year as needed.
3. privacy.html is an unchanged copy of your uploaded privacy policy. If it is already hosted at a different URL, update the two privacy.html links in index.html to the existing public URL. Do not inadvertently replace your existing Play Console privacy policy URL with the product landing page.
4. Upload the directory contents to your static web host. Keep assets/ alongside index.html. The site follows the device's color preference; the header theme button toggles light/dark and saves the selection locally where supported.

Verification: HTML anchor targets and local asset paths checked, SVG files parsed successfully, privacy policy copy checked byte-for-byte. Chromium screenshot generation timed out, so visual browser QA has not been completed. Check desktop and mobile layout with real screenshots before publishing.
