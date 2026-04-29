# 🚀 Deployment Guide

## Your code is now on GitHub!
Repository: https://github.com/karan-singh05_nagarro/blog-app

---

## Deployment Options

### ⚡ Option 1: Vercel (Recommended - Free & Easy)

**Steps:**
1. Go to [vercel.com](https://vercel.com)
2. Sign up with your GitHub account
3. Click "New Project"
4. Import your repository: `karan-singh05_nagarro/blog-app`
5. Vercel will auto-detect Vite settings
6. Click "Deploy"
7. Your site will be live in ~2 minutes! 🎉

**Features:**
- ✅ Free hosting
- ✅ Automatic deployments on every push
- ✅ Custom domain support
- ✅ Fast global CDN
- ✅ HTTPS included

---

### 🌐 Option 2: Netlify (Also Great)

**Steps:**
1. Go to [netlify.com](https://netlify.com)
2. Sign up with GitHub
3. Click "Add new site" → "Import an existing project"
4. Choose GitHub and select your repository
5. Build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
6. Click "Deploy"

---

### 📄 Option 3: GitHub Pages

**Steps:**
1. Run these commands in your terminal:
   ```bash
   npm run build
   git add dist -f
   git commit -m "Add build folder for GitHub Pages"
   git subtree push --prefix dist origin gh-pages
   ```

2. Go to your GitHub repository settings
3. Navigate to Pages → Source → Select `gh-pages` branch
4. Your site will be live at: `https://karan-singh05_nagarro.github.io/blog-app/`

**Note:** You'll need to update `vite.config.js` base path for GitHub Pages.

---

## 🎯 Recommended: Vercel

Vercel is the easiest and best option for React/Vite apps. It takes literally 2 minutes to deploy!

### Quick Vercel Deploy:
1. Visit: https://vercel.com/new
2. Import: `karan-singh05_nagarro/blog-app`
3. Click Deploy
4. Done! ✨

---

## 📝 Future Updates

After deployment, whenever you make changes:
```bash
git add .
git commit -m "Your update message"
git push
```

Your site will automatically redeploy! 🚀

---

## 🔗 Useful Links

- **Vercel Docs**: https://vercel.com/docs
- **Netlify Docs**: https://docs.netlify.com/
- **Vite Deployment**: https://vitejs.dev/guide/static-deploy.html
