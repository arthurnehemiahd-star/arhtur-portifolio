# Arthur Waliggo Nehemiah — Portfolio

Static portfolio for Vercel with Firebase Authentication and Cloud Firestore. It uses Firebase Spark/free-plan features only; no Cloud Functions, Firebase Storage, paid AI API, or paid hosting add-on is required by this code.

## Files
- `index.html` — public portfolio; only approved projects are displayed.
- `admin.html` — owner dashboard at `/admin`; it is not linked in public navigation.
- `firebase-config.js` — shared Firebase Web App configuration.
- `firestore.rules` — server-enforced access control using the existing owner UID and verified-email claim.
- `vercel.json` — clean `/admin` route.

## Firebase setup already applied
This project is prefilled for Firebase project `arthur-waliggo-nehemiah`. The owner UID is `I2P8J7jBixduLPGMn86FSv4v1vT2`, matching the owner account already created in Firebase Authentication. Do not create another owner account.

## 1. Publish Firestore rules
1. Open Firebase Console → Firestore Database → Rules.
2. Replace the rules with the contents of `firestore.rules`.
3. Click **Publish**.

Public visitors can read the profile, approved projects and news, submit guestbook comments and contact messages. Only the verified owner UID can edit content, moderate projects, and read contact messages. Pending/rejected projects remain private.

## 2. Verify the existing owner account
1. Deploy the site, then add your Vercel domain in Firebase Console → Authentication → Settings → Authorized domains.
2. Open `https://YOUR-DOMAIN.vercel.app/admin`.
3. Enter the same email and portfolio password used for the owner account already created in Firebase Authentication. Never put your Gmail password in code.
4. Choose **Sign in**. If email verification is pending, the page requests a verification email. Open the link from your inbox, then return and sign in again.
5. If you do not know the portfolio password, use Firebase's password-reset flow; do not share it in chat.

## 3. Deploy to Vercel
1. Upload the contents of this folder to a GitHub repository, keeping all files at its root.
2. In Vercel choose **Add New → Project**, import the repository, and deploy as a static site. No build command is required.
3. Add the deployed Vercel domain to Firebase Authentication → Settings → Authorized domains.

## 4. Dashboard features
- Edit homepage introduction, biography, acting profile, skills and homepage portrait URL. The selected portrait is used only on the homepage; other section photos can be added separately later.
- Add projects as pending. Approve explicitly before they appear publicly. GitHub discovery also adds projects as pending only.
- Publish news updates, moderate guestbook comments, and read contact messages.

The homepage portrait file itself is not embedded in this archive. The dashboard accepts an HTTPS image URL. Firebase Storage is not used because it may require a billing upgrade.

## Notes
- Hiding `/admin` from navigation is not security; Firebase Authentication and Firestore Rules enforce access.
- Never add Gmail passwords, service-account keys, or private API secrets to these files.
- Contact messages are stored in Firestore and shown only in the owner dashboard; this static setup does not email them automatically.
- Quantum is a curated local FAQ helper, not a generative AI service.
