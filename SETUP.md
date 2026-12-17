# TripMate — upgraded project

## Project structure

- `index.html` — existing TripMate app, improved with announcements and an admin console.
- `manifest.webmanifest` — install metadata for Android/desktop browsers.
- `sw.js` — basic same-origin app-shell caching for repeat visits. It does not cache live Firebase data or guarantee full offline operation.
- `firestore.rules` — public read / admin-only write rules for announcements.

## Enable admin-to-all-users announcements (Firebase free tier)

1. Create a Firebase project at https://console.firebase.google.com/ .
2. Add a Web App and copy its Firebase config.
3. In Authentication → Sign-in method, enable **Email/Password**.
4. In Authentication → Users, create your admin user and copy its **User UID**. Keep the password private.
5. In Firestore Database, create the database. Open Rules and paste `firestore.rules`; replace `YOUR_ADMIN_USER_UID` with the UID from step 4, then publish.
6. Open `index.html`. In the `FIREBASE_CONFIG` object, replace every `YOUR_...` value with the values from Firebase Project settings. Replace `ADMIN_UID` with the same admin UID.
7. Commit the complete folder contents to your GitHub repository (keep `index.html`, `manifest.webmanifest`, `sw.js` and `firestore.rules` together). Enable GitHub Pages from the `main` branch / root folder.
8. Open the GitHub Pages URL, tap **Admin**, sign in, and publish a test announcement. Open the same URL in another browser/device to confirm it appears.

## Important security notes

- The UID check in the page is only a user-interface check. **Firestore Security Rules are the real security boundary**; do not skip step 5.
- Never put a service-account key or private server secret in this website. The Firebase web config is public by design; the Firestore rules protect writes.
- The public app can read announcements, but only the configured Firebase Auth UID can create, update or delete them.
- Admin announcements are visible to all users of the shared link. Do not include private student details, phone numbers, passwords, or sensitive information.
- This is an announcement feed inside the website, not guaranteed background push notifications. Visitors see updates while the page is open; people who visit later see the latest post. True background push needs additional Firebase Cloud Messaging setup and browser permission.
- Expense entries, checklist state and saved contacts in the original app remain local to each device/browser. They are not shared between users.
- The service worker provides basic shell caching only; some features still need internet access.

## Preview before Firebase setup

Open `index.html` locally or deploy it to GitHub Pages. The full existing TripMate UI and Admin panel will render. The admin console clearly reports that Firebase must be configured before real cross-device broadcasting works.
