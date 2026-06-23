# Wegio — GDS Flight Assistant
### Wego Travel Agency | Sabre Red · Galileo Travelport · AI-Powered

---

## 🚀 Deploy to Vercel (Free — takes 5 minutes)

### Step 1 — Get your Anthropic API Key
1. Go to https://console.anthropic.com
2. Sign up / log in
3. Click **API Keys** → **Create Key**
4. Copy the key (starts with `sk-ant-`)

### Step 2 — Put files on GitHub
1. Go to https://github.com → **New repository**
2. Name it `wegio`
3. Upload ALL 4 files from this folder:
   - `api/chat.js` (serverless proxy — hides your API key)
   - `public/index.html` (the full Wegio app)
   - `vercel.json` (Vercel configuration)
   - `README.md` (this file)
4. Click **Commit changes**

> ⚠️ **IMPORTANT:** Make sure `chat.js` is inside an `api/` folder, and `index.html` is inside a `public/` folder in your GitHub repo.

### Step 3 — Deploy on Vercel
1. Go to https://vercel.com → Sign up free with GitHub
2. Click **Add New Project** → Import your `wegio` repo
3. Click **Deploy** (don't change any settings)

### Step 4 — Add your API key (hidden from users)
1. In Vercel dashboard → your project → **Settings** → **Environment Variables**
2. Add:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** `sk-ant-...` (your key)
3. Click **Save**
4. Go to **Deployments** → click the latest → **Redeploy** (or just push a new commit)

### ✅ Done!
Your website is live at: `https://wegio.vercel.app` (or your custom domain)
Anyone can open it — no login, no API key prompt, just works!

---

## 🌐 Custom Domain (Optional)
In Vercel → Project → **Domains** → Add your domain (e.g. `wegio.wego.com`)

---

## 🔐 Learn Mode Password
`Wego123@gds`

## 📁 File Structure
```
wegio/
├── api/
│   └── chat.js          ← Serverless proxy (hides API key)
├── public/
│   └── index.html       ← Full Wegio app
├── vercel.json          ← Vercel config
└── README.md
```
