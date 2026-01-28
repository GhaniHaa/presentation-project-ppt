# Deploying to Vercel

This guide will help you deploy your Dynamix Code presentation to Vercel.

## Prerequisites

1. A GitHub account
2. A Vercel account (free tier is sufficient)
3. Git installed on your computer

## Method 1: Deploy via Vercel Dashboard (Easiest)

### Step 1: Push to GitHub

1. **Initialize Git repository** (if not already done):
   ```bash
   git init
   git add .
   git commit -m "Initial commit - Dynamix Code Presentation"
   ```

2. **Create a new repository on GitHub**:
   - Go to https://github.com/new
   - Name it: `dynamix-code-presentation` (or any name you prefer)
   - Don't initialize with README (you already have one)
   - Click "Create repository"

3. **Push your code to GitHub**:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/dynamix-code-presentation.git
   git branch -M main
   git push -u origin main
   ```

### Step 2: Deploy to Vercel

1. **Go to Vercel**: https://vercel.com
2. **Sign in** with your GitHub account
3. **Click "Add New Project"**
4. **Import your GitHub repository**:
   - Find `dynamix-code-presentation` in the list
   - Click "Import"
5. **Configure Project**:
   - **Project Name**: `dynamix-code-presentation` (or your preferred name)
   - **Framework Preset**: Leave as "Other" (it's a static HTML site)
   - **Root Directory**: `./` (leave as default)
   - **Build Command**: Leave empty (no build needed)
   - **Output Directory**: Leave empty (root directory)
6. **Click "Deploy"**
7. **Wait for deployment** (usually takes 30-60 seconds)
8. **Your presentation is live!** 🎉

Vercel will provide you with a URL like: `https://dynamix-code-presentation.vercel.app`

## Method 2: Deploy via Vercel CLI

### Step 1: Install Vercel CLI

```bash
npm install -g vercel
```

### Step 2: Login to Vercel

```bash
vercel login
```

### Step 3: Deploy

Navigate to your project directory and run:

```bash
vercel
```

Follow the prompts:
- **Set up and deploy**: Yes
- **Which scope**: Select your account
- **Link to existing project**: No
- **Project name**: `dynamix-code-presentation`
- **Directory**: `./` (press Enter)
- **Override settings**: No

For production deployment:

```bash
vercel --prod
```

## Method 3: Deploy via GitHub Integration (Automatic Deployments)

Once you've connected your GitHub repository to Vercel (Method 1), every time you push to GitHub:
- **Push to `main` branch** → Automatic production deployment
- **Push to other branches** → Automatic preview deployment

## Custom Domain (Optional)

After deployment, you can add a custom domain:

1. Go to your project on Vercel
2. Click "Settings" → "Domains"
3. Add your domain (e.g., `presentation.dynamixcode.com`)
4. Follow the DNS configuration instructions

## Environment Variables (If Needed)

If you need to add environment variables:

1. Go to your project on Vercel
2. Click "Settings" → "Environment Variables"
3. Add your variables

## Updating Your Deployment

### If using GitHub integration:
```bash
git add .
git commit -m "Update presentation"
git push
```

### If using Vercel CLI:
```bash
vercel --prod
```

## Troubleshooting

### Issue: Slides not loading
- **Solution**: Make sure all slide files (slide-1.html through slide-21.html) are in the root directory

### Issue: 404 errors
- **Solution**: Check that `vercel.json` is in the root directory and properly configured

### Issue: Fullscreen not working
- **Solution**: This is browser-dependent. The fullscreen API works on most modern browsers when served over HTTPS (which Vercel provides automatically)

## Project Structure

Your deployed project should have this structure:
```
/
├── index.html          # Main presentation controller
├── slide-1.html        # Cover slide
├── slide-2.html        # Overview
├── ...
├── slide-21.html       # Thank you page
├── README.md           # Documentation
├── vercel.json         # Vercel configuration
└── DEPLOYMENT.md       # This file
```

## Features Included

✅ Fullscreen presentation mode (F11-like behavior)
✅ Keyboard navigation (arrow keys, spacebar, etc.)
✅ Mouse navigation (click buttons)
✅ Responsive design (works on mobile, tablet, desktop)
✅ Progress tracking
✅ 21 professional slides
✅ Smooth transitions

## Support

For Vercel-specific issues, visit:
- Vercel Documentation: https://vercel.com/docs
- Vercel Support: https://vercel.com/support

## Your Deployment URL

After deployment, your presentation will be available at:
- **Production**: `https://your-project-name.vercel.app`
- **Custom Domain**: `https://your-custom-domain.com` (if configured)

---

**Created by Dynamix Code**
**Presentation System v1.0**
