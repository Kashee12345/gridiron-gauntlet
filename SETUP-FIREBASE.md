# 🏈 Gridiron Gauntlet — Turn On Live Online Play

Right now the game works on **one device** (and across two browser tabs). To let your
friends join the draft from **their own phones and laptops, live**, you connect a free
Google **Firebase** database. It's free forever at your scale (a handful of friends),
takes about **10 minutes**, and you only do it **once**.

You do not need to know any code. You're just copying and pasting one block of text.

---

## What you'll end up doing
1. Make a free Firebase project.
2. Turn on its "Realtime Database."
3. Copy a little settings block Firebase gives you.
4. Paste that block into `index.html` (one spot, clearly marked).
5. Re-upload to GitHub.

That's it. After that, anyone who opens your GitHub Pages link is in the same live leagues.

---

## Step 1 — Create the Firebase project
1. Go to **https://console.firebase.google.com** and sign in with any Google account.
2. Click **Add project** (or **Create a project**).
3. Give it a name like `gridiron-gauntlet`. Click **Continue**.
4. On the Google Analytics screen, you can switch it **off** (not needed). Click **Create project**.
5. Wait a few seconds, then click **Continue**.

## Step 2 — Turn on the Realtime Database
1. In the left menu, click **Build → Realtime Database**.
2. Click **Create Database**.
3. Pick the location closest to you, click **Next**.
4. Choose **Start in test mode**, click **Enable**.
5. You'll land on a page showing a URL like
   `https://gridiron-gauntlet-default-rtdb.firebaseio.com/` — good, that means it's on.

> **Note:** "Test mode" lets anyone read/write for 30 days. Step 5 below replaces that
> with a simple permanent rule so it keeps working. This is a casual private game — the
> 4-letter league code is a light gate, not bank-grade security. Don't store anything
> sensitive in it.

## Step 3 — Get your settings block
1. Click the **gear icon** (top-left, next to "Project Overview") → **Project settings**.
2. Scroll down to **Your apps**. Click the **web icon** `</>`.
3. Give it a nickname like `web`, click **Register app** (skip "Firebase Hosting").
4. Firebase shows a chunk of text. The part you want looks like this:

   ```js
   const firebaseConfig = {
     apiKey: "AIza............",
     authDomain: "gridiron-gauntlet.firebaseapp.com",
     databaseURL: "https://gridiron-gauntlet-default-rtdb.firebaseio.com",
     projectId: "gridiron-gauntlet",
     storageBucket: "gridiron-gauntlet.appspot.com",
     messagingSenderId: "1234567890",
     appId: "1:1234567890:web:abcdef123456"
   };
   ```
5. **Copy the `{ ... }` part** (everything from `{` to `}`).

   ✅ Make sure it has a **`databaseURL`** line. If it's missing, copy that URL from the
   Realtime Database page (Step 2.5) and add it in yourself.

## Step 4 — Paste it into the game
1. Open `index.html` in any text editor (even Notepad).
2. Near the top, find this line (it's just a few lines into the script):

   ```js
   const FIREBASE_CONFIG = null; // Phase 3: paste your firebaseConfig object here
   ```
3. Replace `null` with the `{ ... }` block you copied, so it reads:

   ```js
   const FIREBASE_CONFIG = {
     apiKey: "AIza............",
     authDomain: "gridiron-gauntlet.firebaseapp.com",
     databaseURL: "https://gridiron-gauntlet-default-rtdb.firebaseio.com",
     projectId: "gridiron-gauntlet",
     storageBucket: "gridiron-gauntlet.appspot.com",
     messagingSenderId: "1234567890",
     appId: "1:1234567890:web:abcdef123456"
   };
   ```
   (Keep the semicolon at the end. Don't touch anything else.)
4. Save the file.

## Step 5 — Set a simple permanent rule (so it doesn't expire)
1. Back in Firebase: **Build → Realtime Database → Rules** tab.
2. Replace what's there with exactly this, then click **Publish**:

   ```json
   {
     "rules": {
       "leagues": {
         "$code": {
           ".read": true,
           ".write": true
         }
       }
     }
   }
   ```

## Step 6 — Upload and play
1. Put the updated `index.html` in your GitHub repo (replace the old one).
2. Open your GitHub Pages link. The title screen should now say
   **"● ONLINE MODE — synced live via Firebase."**
3. Create a league, share the 4-letter **code**, and your friends join from their own
   devices. The draft, picks, clock, scores — everything syncs live.

---

## Troubleshooting
- **Still says LOCAL MODE?** The config didn't load. Re-check Step 4 (a missing comma or
  brace). The game safely falls back to local mode if the config is wrong, so it never breaks.
- **"Permission denied" in the browser console?** Re-do Step 5 (the Rules) and Publish.
- **No `databaseURL`?** You skipped Step 2 (create the Realtime Database) before getting
  the config. Create it, then add the URL line to your config.
- **Want to wipe everything and start fresh?** In Realtime Database → Data, delete the
  `leagues` node.

You can always tap **🌐 ONLINE SETUP** on the title screen for the short version.
