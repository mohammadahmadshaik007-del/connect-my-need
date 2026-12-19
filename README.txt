CONNECT MY NEED — Android/PWA preparation build 1.0

Included:
- index.html: responsive app frontend with Shopping + Medical hubs
- manifest.webmanifest: installable PWA metadata
- sw.js: basic offline shell cache
- icon-192.png and icon-512.png: app icons

Important current limitations:
This is a frontend/PWA preparation build, NOT a live marketplace backend and NOT a signed Android AAB.
Cart is stored locally in the browser. Sample catalogue entries are placeholders.
No live seller inventory, product pricing, checkout, payment gateway, shipping, order tracking,
pharmacy fulfilment, prescription OCR/validation, doctor booking or partner API is connected.
No partnership with Amazon, Flipkart, Blinkit, Meesho, Myntra or any other platform is implied.
Prescription-only medicines must be handled by a licensed pharmacy after valid prescription verification.

To preview:
1. Upload all files to a static HTTPS host (keep files together).
2. Open the HTTPS URL on Android Chrome.
3. Use Chrome menu > Add to Home screen / Install app.

For Play Store:
A native Android wrapper (e.g. Capacitor) or trusted PWA-to-Android packaging workflow,
Android signing key, signed AAB, privacy policy, data safety declarations, testing,
and Google Play Console account are still required. Do not upload this ZIP directly to Play Console.

Next engineering milestones:
1. Backend/API + database + authentication
2. Seller/admin APIs and moderation
3. Product catalogue, inventory, pricing and fulfilment integrations
4. Payment gateway and refund webhooks
5. Logistics integration and shipment status
6. Licensed pharmacy/provider onboarding and compliance
7. QA, security, accessibility, privacy and Play Store release
