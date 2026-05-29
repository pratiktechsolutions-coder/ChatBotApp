# Deployment Guide — TalkSpace Chat App

## Pre-flight Checklist ✅

All deployment files are ready:

| File | Purpose |
|---|---|
| `.gitignore` | Excludes node_modules, db.json, uploads |
| `nixpacks.toml` | Tells Railway how to build & start |
| `package.json` (root) | `build` + `start` scripts for production |
| `server/index.js` | Serves React build + API on one port |
| `client/src/App.tsx` | API URL auto-detects dev vs production |

The production build compiled successfully:
```
✓ 1503 modules transformed
dist/index.html    0.91 kB
dist/assets/*.css  19.45 kB
dist/assets/*.js   211.14 kB
✓ built in 6.92s
```

---

## Step 1 — Push to GitHub

You need a GitHub account. Go to [github.com/new](https://github.com/new) and create a **new empty repository** (no README, no .gitignore).

Then run these commands in your project folder:

```powershell
git remote add origin https://github.com/YOUR_USERNAME/talkspace-chat.git
git branch -M main
git push -u origin main
```

> Replace `YOUR_USERNAME` and `talkspace-chat` with your actual GitHub username and repo name.

---

## Option A — Railway (Recommended 🏆)

Railway gives you **$5 free credit/month** with no credit card needed. It auto-detects Node.js apps and supports Socket.io perfectly.

### Steps:

1. Go to **[railway.app](https://railway.app)** and sign in with GitHub
2. Click **"New Project"** → **"Deploy from GitHub repo"**
3. Select your `talkspace-chat` repository
4. Railway auto-reads `nixpacks.toml` — it will:
   - Run `npm install` + `npm run build --prefix client` (compiles React)
   - Start the app with `node server/index.js`
5. Click **"Generate Domain"** in the **Settings → Networking** tab
6. Your app is live at `https://talkspace-chat-production.up.railway.app` (or similar)!

> **That's it — no other configuration needed.**

---

## Option B — Render (Free Tier)

Render has a **completely free tier** but the app sleeps after 15 minutes of inactivity (first request takes ~30s to wake up).

### Steps:

1. Go to **[render.com](https://render.com)** and sign in with GitHub
2. Click **"New"** → **"Web Service"**
3. Connect your GitHub repo
4. Fill in the settings:

| Setting | Value |
|---|---|
| **Environment** | Node |
| **Build Command** | `npm install && npm run build` |
| **Start Command** | `node server/index.js` |
| **Instance Type** | Free |

5. Click **"Create Web Service"**
6. Render builds and deploys — your URL will be `https://talkspace-chat.onrender.com`

---

## Option C — VPS (Full Control)

If you want your own server (DigitalOcean, Linode, Hetzner — from ~$5/month):

```bash
# 1. SSH into your server
ssh root@YOUR_SERVER_IP

# 2. Install Node.js
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -
apt-get install -y nodejs

# 3. Clone your repo
git clone https://github.com/YOUR_USERNAME/talkspace-chat.git
cd talkspace-chat

# 4. Build everything
npm install
npm run build

# 5. Start with PM2 (keeps running after logout)
npm install -g pm2
pm2 start server/index.js --name talkspace-chat
pm2 save
pm2 startup

# 6. Your app runs on port 5000
# Use Nginx to reverse-proxy port 80 → 5000 for a clean URL
```

---

## ⚠️ Important Notes for Production

### Image Uploads Won't Persist on Railway/Render
Railway and Render use **ephemeral filesystems** — uploaded images are deleted on every redeploy. To fix this in the future, integrate **Cloudinary** (free tier) for image storage. For now, images work fine during a session.

### Database is Also Ephemeral
`server/db.json` (users, messages, groups) resets on redeploy. To make data permanent, migrate to **MongoDB Atlas** (free) or **Supabase** (free PostgreSQL).

### Socket.io Works Fine ✅
Railway and Render both support WebSocket connections natively — no extra configuration needed.

---

## After Deploying — Test It

1. Open your live URL in **two different browsers** (or incognito window)
2. Register as two different users
3. Send messages, create groups, test image sharing
4. Test notifications: minimize one tab and send from the other

Your app is now globally accessible to anyone! Share the URL with friends to test real multi-user chat.
