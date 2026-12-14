# Tint Book

A phone-first app for a side window tinting business: clients, jobs, photos, paid/unpaid, invoices (PDF, text, email) and backups.

## How it is built

- **One page app.** Everything is in `index.html` (HTML, CSS and JavaScript, no build step).
- **Data:** Firebase Firestore, project `tint-app-42e75`. All records live under `users/{uid}/…`:
  - `clients/{id}`: name, phone, email, address, source, notes, created
  - `jobs/{id}`: clientId, date (YYYY-MM-DD), vehicle, type, film, price, paid, paidDate, invoiceNo, notes, created
  - `photos/{id}`: jobId, clientId, data (JPEG data URL, under about 230 KB), created
  - `invoices/{id}`: no, clientId, jobIds, total, date, created
  - `settings/business`: name, phone, email, address, payNote, nextNo
- **Sign-in:** Firebase Authentication with Google.
- **Security:** `firestore.rules` (paste into Firebase console → Firestore → Rules). Each account sees only its own data.
- **Installable:** `manifest.json` + `sw.js` (network-first, so updates appear on next open).
- **PDF invoices:** jsPDF 2.5.1 loaded from cdnjs when needed.
- **Hosting:** GitHub Pages from the `main` branch root.

## Making changes

Edit `index.html` and commit to `main`. GitHub Pages republishes within a minute or two. If you change which files the app needs offline, bump `CACHE` in `sw.js`.

## Moving off Firebase

The in-app "Full backup with photos" button exports everything as JSON with the same shape as above, and "Restore from a backup file" imports it.
