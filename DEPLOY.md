# 🚀 Deployment Guide

A walkthrough to get your portfolio live on **GitHub** and **Vercel** in about 10 minutes.

---

## 📋 Before you start

Make sure you have:
- A [GitHub account](https://github.com) (you already have `divyansh4424` ✓)
- A [Vercel account](https://vercel.com/signup) (sign up with GitHub for the easiest flow)
- Git installed on your computer ([download here](https://git-scm.com/downloads))

---

## STEP 1️⃣ — Push to GitHub

### Option A: Using GitHub Desktop (easiest)

1. Download [GitHub Desktop](https://desktop.github.com/)
2. Click **File → Add Local Repository** and select this folder
3. Click **Publish repository**
4. Name it `portfolio` (or anything you like)
5. Uncheck "Keep this code private" if you want it visible on your profile
6. Click **Publish repository**

### Option B: Using the command line

Open a terminal **inside this `portfolio` folder** and run:

```bash
# Initialize git
git init
git add .
git commit -m "Initial portfolio commit"

# Set the main branch
git branch -M main

# Add your GitHub repo as the remote
# (Create an empty repo first at: https://github.com/new — name it "portfolio")
git remote add origin https://github.com/divyansh4424/portfolio.git

# Push it up
git push -u origin main
```

✅ Your code is now on GitHub at: `https://github.com/divyansh4424/portfolio`

---

## STEP 2️⃣ — Deploy to Vercel

1. Go to [**vercel.com/new**](https://vercel.com/new)
2. Sign in with GitHub if you haven't already
3. Click **Import** next to your `portfolio` repo
4. Vercel will auto-detect the project — leave all settings as default
5. Click **Deploy**
6. Wait ~30 seconds ⏳

✅ Done! You'll get a URL like `https://portfolio-xyz.vercel.app`

---

## STEP 3️⃣ — Get a cleaner URL (optional)

In your Vercel dashboard:

1. Open your project → **Settings → Domains**
2. Add a clean subdomain like `divyansh.vercel.app` or `divyansh-tyagi.vercel.app`
3. Or buy a custom domain (e.g., `divyansh.dev`) and connect it

---

## STEP 4️⃣ — Update the meta tags

Once you know your live URL, open `index.html` and replace **all** instances of `your-url-here.vercel.app` with your actual URL. Also update the same in:

- `robots.txt`
- `sitemap.xml`
- `README.md`

Then commit and push:

```bash
git add .
git commit -m "Update URLs for production"
git push
```

Vercel will redeploy automatically.

---

## 🎉 You're live!

Now share your URL on:
- LinkedIn (add it to your profile)
- Your GitHub bio
- Resume / CV
- Twitter / Instagram bios

---

## 🔄 Future updates

Anytime you want to update the site:

```bash
# Make your changes to index.html
git add .
git commit -m "Describe what changed"
git push
```

Vercel auto-deploys every push to `main`. No clicks needed.

---

## 🆘 Troubleshooting

**The site shows "404" on Vercel:**
- Make sure the file is named `index.html` (not `portfolio.html` or anything else)

**Custom cursor doesn't work:**
- It's intentionally disabled on screens under 900px wide

**Fonts look wrong on first load:**
- Google Fonts can be slow on first visit — they cache after that

**Want to add a custom domain?**
- Vercel → Project → Settings → Domains → Add domain → follow DNS instructions

---

Good luck! 🚀
