# 🌸 Blossom Gradebook

A soft, customizable gradebook built for a kindergarten teacher. It runs as one file (`index.html`) on any device: phone, iPad, laptop or school computer.

## What it does
- **Printable PDF pages** laid out the way she asked: a wide name column, big Subject and Standard boxes at the top, a tall first row for the assessment name, then a Date row, a Points row, and lots of grade boxes. You can print it blank or with names and grades filled in. Every size can be changed with a slider, and the preview updates as you go. Use **Download PDF**, **Share / Email** (opens the iPhone/iPad share sheet so she can Mail it to herself), or **Print**.
- **Trimester pen colors.** Each trimester has its own ink color. Grades show in that color on screen and on paper.
- **Gradebooks** for each subject and standard. Each one has an emoji, a cover color and a trimester. You can add, rename, hide and reorder header rows, add your own rows (like "Standard" or "Type"), move columns, fill blank boxes with one tap, copy a gradebook to the next trimester, and export it to CSV.
- **Quick grade:** grade one kid at a time, with their photo and one-tap score buttons. It moves to the next student on its own.
- **Students** with photos (camera or photo library), grown-up contact info, tags, dated notes and observations, and a "moved away" option that keeps their records.
- **Records:** a report for each student across trimesters, stats for each assessment (average, low, high, how many are graded), and a searchable history of every change, which can be exported to CSV.
- **Themes:** 8 presets (Petal Pink is the default). She can change every color, the font, the roundness, the spacing and the background pattern, save her own themes, and copy or paste theme code. Animations can be turned off.
- **AI Helper:** step-by-step prompts she can copy into ChatGPT, Claude or Gemini to make themes, gradebooks from a standard, extra assessments, cleaned-up class lists, print layouts, notes home and rubrics. She pastes the answer back and taps **Apply**.
- **Privacy:** everything stays on the device. She can add an optional 4-digit passcode (it locks again after 5 minutes in the background), download a backup, and restore it.
- **Google sign-in sync** (optional, needs the setup below). Data is stored privately under her Google account, and only she can read it.

---

## 1. Put it online (GitHub Pages)
1. Go to github.com → **New repository** → name it `Blossom` → **Public** → **Create repository**.
2. Click **uploading an existing file** → drag in `index.html` (and this README) → **Commit changes**.
3. Go to **Settings** → **Pages** → under *Branch*, pick `main` and `/ (root)` → **Save**.
4. Wait about 1 minute. Your link is `https://frenchbear1.github.io/Blossom/`.
5. On her iPhone or iPad: open the link in Safari → **Share** → **Add to Home Screen**. It opens like an app.

The app works right away without sync. Everything is saved on whichever device she uses.

## 2. Turn on Google sign-in sync (Firebase, free)
1. Go to **console.firebase.google.com** → **Create a project** → name it `blossom-gradebook` → Google Analytics can be turned off → **Create**.
2. In the left menu: **Build → Authentication** → **Get started** → **Google** → turn on **Enable** → pick a support email → **Save**.
3. Still in Authentication: **Settings** tab → **Authorized domains** → **Add domain** → `frenchbear1.github.io` → **Add**.
4. Left menu: **Build → Firestore Database** → **Create database** → pick a location near you → **Start in production mode** → **Create**.
5. In Firestore, open the **Rules** tab, replace everything with the rules below, then click **Publish**:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{uid}/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```
   These rules make sure each Google account can only see its own class.
6. Click the ⚙️ gear (top left) → **Project settings** → scroll to **Your apps** → click the **</>** (Web) icon → nickname `web` → **Register app**.
7. Copy the `firebaseConfig = { ... }` object it shows you.
8. Open `index.html` and find this line near the top of the `<script>`:
   ```js
   const FIREBASE_CONFIG = null;
   ```
   Replace `null` with the object you copied, for example:
   ```js
   const FIREBASE_CONFIG = { apiKey:"AIza...", authDomain:"blossom-gradebook.firebaseapp.com", projectId:"blossom-gradebook", storageBucket:"...", messagingSenderId:"...", appId:"..." };
   ```
   (The Firebase web config is meant to be public. The rules from step 5 are what keep her data private.)
9. Commit the change on GitHub. Then open the app and go to **Settings → Sync** → **Sign in with Google**. After she signs in on each device, everything stays in sync.

How sync works: the newest save wins. If she grades on two devices at the exact same moment, the most recent change replaces the other one. **Settings → Backup** is always there as a safety net.

## 3. End-to-end encryption (optional, recommended)
In the app: **Settings → Sync across devices → Turn on encryption**.
- A random key (AES-GCM-256) encrypts the whole class and every photo on the device *before* upload. Firebase only ever stores scrambled data, so neither Google nor the project owner can read it.
- That key is locked two ways: by her password and by a 16-character recovery key (`XXXX-XXXX-XXXX-XXXX`), both stretched with PBKDF2-SHA256 (400k rounds).
- Each device asks for the password once, then stays unlocked. Forgot the password? Use the recovery key, then set a new password. Devices that are already unlocked keep working.
- She is only locked out for good if she loses the password **and** the recovery key **and** every unlocked device **and** every backup.
- Backups can also be downloaded encrypted (Settings → Backup).

## Student photos
Photos are stored **only on each device** (full size, in the browser's local storage), never uploaded to Google.
To copy them to another device: open Blossom on both (same Wi-Fi, signed in to the same Google account) →
**Settings → Student photos → Send photos to another device** → pick the device → tap **Accept** on the other one.
The photos go straight between the two devices over the local network (WebRTC with no relay servers). Google is only used
for the two devices to say hello. Backups include small copies of the photos.
