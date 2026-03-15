# Rangitoto College AI — Vercel Deployment Guide

## What's in this folder
```
rangitoto-ai/
├── api/
│   └── chat.js        ← Backend (keeps your API key secret)
├── public/
│   └── index.html     ← The app students will use
├── vercel.json        ← Vercel config
└── README.md          ← This file
```

---

## How to deploy (step by step)

### Step 1 — Make a GitHub account
Go to https://github.com and sign up for free.

### Step 2 — Upload this project to GitHub
1. Click the **+** button → **New repository**
2. Name it `rangitoto-ai`
3. Click **Create repository**
4. Upload all the files from this folder

### Step 3 — Make a Vercel account
Go to https://vercel.com and sign up with your GitHub account.

### Step 4 — Deploy on Vercel
1. Click **Add New Project**
2. Import your `rangitoto-ai` GitHub repo
3. Click **Deploy** — Vercel does the rest automatically!

### Step 5 — Add your API key (IMPORTANT)
This is how you keep your key secret:
1. In Vercel, go to your project → **Settings** → **Environment Variables**
2. Click **Add New**
3. Name: `ANTHROPIC_API_KEY`
4. Value: your API key (starts with `sk-ant-...`)
5. Click **Save**
6. Go to **Deployments** and click **Redeploy**

### Step 6 — Share it!
Vercel gives you a free URL like:
`https://rangitoto-ai.vercel.app`

Share that link with anyone — no sign-up needed for students!

---

## Getting an API key
1. Go to https://console.anthropic.com
2. Sign up for free
3. Go to **API Keys** → **Create Key**
4. Copy it and paste into Vercel (Step 5 above)

## Cost
- Anthropic gives free credits to start
- Each student message costs a fraction of a cent
- You can set spending limits in the Anthropic console
