# Vercel Deployment Guide - 3 Independent Dashboards

This guide explains how to deploy all 3 dashboards to Vercel as separate applications.

## Prerequisites

1. **Vercel Account** - Create free account at https://vercel.com
2. **GitHub Account** - Push your code to GitHub
3. **Git Initialized** - Already done ✓

## Step-by-Step Deployment

### 1. Push to GitHub

```bash
# Navigate to project root
cd "c:\Users\deves\OneDrive\Desktop\tet\Anusk\dashboard\goldsenti-compi"

# Create new GitHub repository (go to https://github.com/new)
# Then run:
git remote add origin https://github.com/YOUR-USERNAME/dashboard-goldsenti-compi.git
git branch -M main
git push -u origin main
```

### 2. Deploy Dashboard 1: Report Dashboard (Compi)

**On Vercel:**
1. Go to https://vercel.com/new
2. Import your GitHub repository
3. Select **report-dashboard** as root directory:
   - Framework: **Vite**
   - Root Directory: `report-dashboard`
   - Build Command: `npm run build`
   - Output Directory: `dist`

4. **Add Environment Variables:**
   - `VITE_SUPABASE_URL`: Your Supabase URL
   - `VITE_SUPABASE_ANON_KEY`: Your Supabase anon key

5. Click **Deploy**

**Result:** `https://YOUR-PROJECT-report.vercel.app`

---

### 3. Deploy Dashboard 2: Resort Dashboard

**On Vercel:**
1. Go to https://vercel.com/new
2. Import your GitHub repository
3. Select **resort-dashboard** as root directory:
   - Framework: **Vite**
   - Root Directory: `resort-dashboard`
   - Build Command: `npm run build`
   - Output Directory: `dist`

4. **Add Environment Variables:**
   - `VITE_SUPABASE_URL`: Your Supabase URL
   - `VITE_SUPABASE_ANON_KEY`: Your Supabase anon key

5. Click **Deploy**

**Result:** `https://YOUR-PROJECT-resort.vercel.app`

---

### 4. Deploy Dashboard 3: Gold Compi Dashboard

**On Vercel:**
1. Go to https://vercel.com/new
2. Import your GitHub repository
3. Select **gold-compi-dashboard** as root directory:
   - Framework: **Vite**
   - Root Directory: `gold-compi-dashboard`
   - Build Command: `npm run build`
   - Output Directory: `dist`

4. **Add Environment Variables:**
   - `VITE_SUPABASE_URL`: Your Supabase URL
   - `VITE_SUPABASE_ANON_KEY`: Your Supabase anon key

5. Click **Deploy**

**Result:** `https://YOUR-PROJECT-gold.vercel.app`

---

## Alternative: Monorepo Deployment (All in One)

If you want to deploy all 3 from a single Vercel project:

1. Create 3 separate projects (as shown above) - **RECOMMENDED**
   - Each dashboard is independent
   - Each has its own URL
   - Easy to manage separately

OR

2. Use Vercel monorepo setup (more complex)

---

## Environment Variables

Each dashboard needs these environment variables in Vercel:

```
VITE_SUPABASE_URL=https://cpprtoywvlxoumtlrjax.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Set in Vercel Dashboard:**
1. Go to Project Settings
2. Environment Variables
3. Add the variables
4. Redeploy

---

## After Deployment

### Update DNS (Optional)
If you have a domain, point it to your Vercel URLs:
- `compi.yourdomain.com` → Report Dashboard
- `resort.yourdomain.com` → Resort Dashboard
- `gold.yourdomain.com` → Gold Dashboard

### Automatic Deployments
Every time you push to GitHub, Vercel automatically:
1. Rebuilds your application
2. Runs tests (if configured)
3. Deploys to production

### Rollback
If needed, go to Vercel dashboard and rollback to a previous deployment.

---

## Troubleshooting

### Build Fails
- Check build logs in Vercel dashboard
- Ensure environment variables are set
- Verify `package.json` has correct build script

### Blank Page
- Check browser console for errors (F12)
- Verify Supabase credentials are correct
- Check network requests in DevTools

### CORS Issues
- Add Vercel domain to Supabase allowed origins
- In Supabase: Authentication → URL Configuration

---

## Summary

| Dashboard | URL | Command |
|-----------|-----|---------|
| **Report (Compi)** | `report.vercel.app` | `npm run build` |
| **Resort** | `resort.vercel.app` | `npm run build` |
| **Gold Compi** | `gold.vercel.app` | `npm run build` |

Each dashboard is **completely independent** and can be deployed separately! 🚀
