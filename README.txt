CELEBRITY BOOKING STARTER — FIRST WEB VERSION

Files
- index.html: responsive website, Firebase email/password authentication, published talent profiles, booking requests, owner/admin dashboard, owner-only public site settings.
- firestore.rules: matching starting Firestore security rules.

IMPORTANT BEFORE PUBLISHING
1. The HTML contains the Firebase web configuration supplied in the chat and the known owner UID.
2. In Firebase Console > Firestore Database > Rules, review and publish firestore.rules.
3. The existing owner user document must be at users/{OWNER_UID} with role="owner" and email set correctly.
4. The app assumes the Email/Password provider is enabled.
5. The old accidental collection whose name is the owner UID is not used by this app; leave it until the correct users/{UID} record is verified, then remove it if desired.
6. Do not add private service-account keys to this website. The web config is client configuration, not a service-account credential.

ZERO-BUDGET LIMITATIONS
- Image upload is intentionally not included. Use only authorized HTTPS image URLs.
- Payments, messaging, email notifications, identity verification, and admin account creation are not included yet.
- Admin accounts should be provisioned through a secure owner-only flow. Do not let a browser client assign its own role.
- Booking submissions are requests only. They are not confirmed reservations and no payment is collected.

LOCAL PREVIEW
Firebase Authentication generally requires localhost or an authorized domain. Open a terminal in this folder and run a local static server, for example:
  python -m http.server 8000
Then visit:
  http://localhost:8000
Add localhost to Firebase Authentication > Settings > Authorized domains if it is not already listed.

PUBLISHING
The app can be deployed to Firebase Hosting on the Spark plan within the free tier limits. A deployment method (Firebase CLI or another supported workflow) still needs to be configured.
