# 🚀 GitHub + Vercel Deployment Guide

Complete step-by-step instructions to deploy your AURA bag store online.

## Part 1: Setup GitHub Repository

### Step 1.1: Create GitHub Account
1. Go to **github.com**
2. Click **"Sign up"**
3. Enter your email and create password
4. Verify your email
5. Done! ✅

### Step 1.2: Create New Repository
1. Click the **"+"** icon (top right)
2. Select **"New repository"**
3. Fill in:
   - Repository name: `bag-store`
   - Description: "AURA Bags - E-commerce Store" (optional)
   - Choose **Public** (free option)
   - ✅ Initialize with README (uncheck - we have one)
4. Click **"Create repository"**

### Step 1.3: Push Code to GitHub

**If you have Git installed:**

```bash
# Navigate to your bag-store folder
cd path/to/bag-store

# Initialize git
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit - AURA bag store"

# Rename branch to main
git branch -M main

# Add remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/bag-store.git

# Push to GitHub
git push -u origin main
```

**If you don't have Git installed:**
1. Download: git-scm.com
2. Install it
3. Run the commands above

**Alternative: GitHub Desktop (No Command Line)**
1. Download: desktop.github.com
2. Sign in with GitHub account
3. Click **"Add"** → **"Create New Repository"**
4. Name: `bag-store`
5. Create where your files are
6. Copy your files into the folder
7. Click **"Publish repository"**

---

## Part 2: Deploy to Vercel

### Step 2.1: Create Vercel Account

1. Go to **vercel.com**
2. Click **"Sign up"**
3. Choose **"Continue with GitHub"**
4. GitHub will ask permission - click **"Authorize Vercel"**
5. Done! ✅

### Step 2.2: Import Project

1. Click **"New Project"** (or + button)
2. Click **"Import Git Repository"**
3. Select **"bag-store"** from your repositories
4. Click **"Import"**

### Step 2.3: Configure & Deploy

1. Keep default settings (all should be fine)
2. Click **"Deploy"**
3. Wait 1-2 minutes...
4. See **"Congratulations! Your project has been successfully deployed"** ✅

### Step 2.4: Get Your Live URL

After deployment:
- You'll see a URL like: `https://bag-store.vercel.app`
- This is your live website!
- Share this link anywhere 🌐

---

## Part 3: Making Updates (After Deployment)

### Update Your Website

Every time you make changes:

```bash
# Make changes to your files

# Commit changes
git add .
git commit -m "Update products and colors"

# Push to GitHub
git push

# Vercel automatically deploys! (1-2 minutes)
```

Vercel automatically rebuilds and deploys when you push to GitHub. **No extra steps needed!**

---

## Common Issues & Fixes

### "Repository not found"
- Make sure your repository is PUBLIC
- Check GitHub repository name matches

### "Build failed"
- Make sure `index.html` is in root folder
- Check all file paths (css/, js/) are correct

### Images not showing
- Use HTTPS image URLs (not HTTP)
- Check image URL is valid
- Test in browser console: F12 → Console

### Want custom domain?
1. Buy domain (namecheap.com, godaddy.com)
2. In Vercel: Settings → Domains
3. Add your domain
4. Follow DNS instructions from your domain provider

---

## Quick Reference

### GitHub Commands
```bash
git init                    # Initialize git
git add .                   # Add all files
git commit -m "message"     # Create checkpoint
git push                    # Upload to GitHub
git pull                    # Download latest
```

### Folder Structure (IMPORTANT)
```
bag-store/
├── index.html              ← In ROOT
├── css/
│   └── style.css
├── js/
│   └── app.js
├── .gitignore
└── README.md
```

### Vercel Environment
- Automatically detects HTML static site
- No configuration needed
- Works with any HTML/CSS/JS
- Free tier: 100 deployments/month

---

## After Deployment Checklist

- ✅ Repository is on GitHub
- ✅ Website is live on Vercel
- ✅ Domain/URL is working
- ✅ All images load correctly
- ✅ Cart works properly
- ✅ Responsive on mobile (test with F12)

---

## Getting Help

### GitHub Issues
- Search existing issues
- Create new issue with details
- GitHub community is super helpful

### Vercel Support
- Check Vercel docs: vercel.com/docs
- Community: vercel.com/support

### Git Help
- Use: `git help COMMAND`
- Or Google: "how to git [your issue]"

---

## Success! 🎉

You now have:
- ✅ Code on GitHub
- ✅ Live website on Vercel
- ✅ Automatic deployments
- ✅ Professional setup

Share your URL: `https://bag-store.vercel.app`

Happy selling! 🛍️
