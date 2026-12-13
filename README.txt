FinRec - designed and developed by Dot & Dash Webcraft

SETUP (Firebase)
1. console.firebase.google.com > Add project > add a Web app.
2. Copy its settings into firebase-config.js.
3. Authentication > Sign-in method > turn on Email/Password.
4. Firestore Database > Create database (production mode).
5. Firestore > Rules > paste the contents of firestore.rules > Publish.
6. Upload all files in this folder to an https host (Firebase Hosting works).
   If the host is not Firebase, add its domain under Authentication > Settings > Authorized domains.

MAKE YOURSELF ADMIN (once)
1. Firebase console > Authentication > Users > Add user: your email and a strong password.
   (If you already signed up in the app with that email, skip this.)
2. Copy that user's "User UID".
3. Firestore > Start collection "admins" > Document ID = the UID > add field role = "owner".
4. In FinRec choose "I already have an account", sign in, set your PIN. The Admin tab appears.
Your password is never stored in these files. Never add it to the code.

DATABASE
admins/{uid}  who is admin (edit only in the console)
users/{uid}   name, email, joined, last active (readable by the admin)
vaults/{uid}  encrypted money data

The admin backup holds encrypted records, not logins. Logins stay in Firebase Authentication, so
restoring works in the same Firebase project.

MOVING YOUR OLD DATA
Old app: export the full Excel backup. FinRec: create an account, then Settings > Backup & email > Restore backup.

FILES
index.html          the whole app (search for "=====" to jump between sections)
firebase-config.js  your Firebase settings
firestore.rules     database security rules
logo.png            logo inside the app
icon-*.png          Chrome / phone app icon
manifest.json, sw.js  install as app, offline use

GOOD TO KNOW
- A password reset by email cannot decrypt old data. Change the password in Settings, and keep backups.
- There is no automatic monthly email. Send reports from Reports > Statements.
- Excel backups and PDFs are not encrypted.
- On phones without WebAuthn PRF support, the fingerprint only gates a key stored on the device.
- Five wrong PINs lock PIN entry until you sign in with the password.
