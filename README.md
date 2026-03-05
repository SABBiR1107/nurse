# 🏥 Nurse Personal Website

A beautiful personal website for a nurse, connected to Supabase.

## 📁 Project Structure

```
nurse-vercel/
├── public/
│   ├── index.html      ← Public website (your portfolio)
│   └── admin.html      ← Admin panel (manage content)
├── vercel.json         ← Vercel deployment config
├── package.json
└── README.md
```

## 🚀 Deploy to Vercel (Step-by-Step)

### Option A — Drag & Drop (Easiest, no coding)

1. Go to **https://vercel.com** and sign up / log in
2. Click **"Add New Project"**
3. Click **"Upload"** or drag the entire `nurse-vercel` folder
4. Click **Deploy** — done! ✅

### Option B — GitHub (Recommended for updates)

1. Go to **https://github.com** → New Repository → name it `nurse-website`
2. Upload all files in this folder to the repo
3. Go to **https://vercel.com** → Add New Project → Import from GitHub
4. Select your `nurse-website` repo → Click Deploy ✅
5. Every time you push to GitHub, Vercel auto-updates your site!

### Option C — Vercel CLI

```bash
npm install -g vercel
cd nurse-vercel
vercel login
vercel --prod
```

## 🌐 Your URLs after deploy

| Page | URL |
|------|-----|
| Public Website | `https://your-project.vercel.app/` |
| Admin Panel | `https://your-project.vercel.app/admin` |

## 🗄️ Supabase Setup (if not done yet)

1. Go to https://supabase.com → your project → SQL Editor
2. Run the contents of `supabase_setup.sql`
3. Go to Authentication → Users → Add User
   - Email: `mou@gmail.com`
   - Password: your password

## ✏️ Customizing Your Site

Log into the admin panel at `/admin` with your email & password to:
- Edit your name, bio, contact info
- Upload your profile photo
- Add/remove specialties, experience, education, skills
- Read contact form messages

## 🔒 Security Note

The admin panel is protected by Supabase Auth.
Only `mou@gmail.com` can log in and edit content.
