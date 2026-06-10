# JewelSort 💎 — Build & Install Guide

AI-powered jewellery photo organiser by Mohana Jewels.

---

## What the app does

1. You pick your jewellery folder from your phone's gallery
2. AI (Gemini) looks at each photo and sorts them into:  
   Earrings · Rings · Necklaces · Bangles · Bracelets · Anklets · Maangtika · Sets · Other
3. Browse by category or search ("show me all earrings")
4. Tap any photo to manually fix the category if AI got it wrong

---

## Step 1 — Get a free Gemini API Key (2 mins)

1. Go to **https://aistudio.google.com**
2. Sign in with your Google account
3. Click **Get API Key** → **Create API Key**
4. Copy the key (starts with `AIza...`)
5. You'll paste this inside the app when you first sort

---

## Step 2 — Build the APK on Codemagic (free, no installs)

### 2a — Upload the project to GitHub

1. Go to **https://github.com** → Sign up / Log in (free)
2. Click **New repository** → Name it `jewelsort` → Click **Create**
3. Click **uploading an existing file**
4. Upload all the files from the `jewel_sort` zip
5. Click **Commit changes**

### 2b — Build on Codemagic

1. Go to **https://codemagic.io** → Sign in with GitHub
2. Click **Add application** → Select your `jewelsort` repo
3. Codemagic will detect `codemagic.yaml` automatically
4. Click **Start new build**
5. Wait ~10 minutes
6. Download `app-release.apk` from the build artifacts

---

## Step 3 — Install on your phone

1. Download the APK to your Android phone
2. Tap it → if prompted, enable **"Install from unknown sources"** for your browser
3. Tap **Install**
4. Open **JewelSort** 💎

---

## Step 4 — First use

1. App asks for photo permission → tap **Allow**
2. Tap **Select Jewellery Folder** → choose the folder with your jewellery pics
3. Tap **Start AI Sort**
4. Enter your Gemini API key when prompted
5. Watch it sort! Takes ~1-2 seconds per photo
6. Browse categories, search, or tap a photo to fix any wrong ones

---

## Tips

- Sort is saved — you don't need to re-sort every time
- If AI gets a category wrong, just tap the photo → Edit → pick correct category
- The gold ✓ badge on a photo means you manually confirmed it
- Search works by category name: try "earring", "ring", "necklace", "set"

---

## Categories supported

| Category | Also detects |
|---|---|
| 💎 Earrings | Jhumkas, studs, hoops, drops |
| 💍 Rings | Bands, cocktail rings |
| 📿 Necklaces | Chains, haars, pendants, malas |
| 🔮 Bangles | Kadas, churis |
| ✨ Bracelets | |
| 🌟 Anklets | Payals |
| 👑 Maangtika | Matha patti |
| 🎁 Sets | Bridal sets, combos |
| 🪙 Other | Non-jewellery photos |

---

Built with Flutter + Gemini AI  
By Mohana Jewels / SiteCraft
