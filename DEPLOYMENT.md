# 🚀 Deployment Guide - Brew Haven Café Website

Complete guide to deploy the Brew Haven Café website to various hosting platforms.

## 📋 Table of Contents

1. [GitHub Pages (Free)](#github-pages)
2. [Netlify (Free)](#netlify)
3. [Vercel (Free)](#vercel)
4. [Firebase Hosting (Free Tier)](#firebase-hosting)
5. [Own Server](#own-server)
6. [Domain Setup](#domain-setup)
7. [Troubleshooting](#troubleshooting)

---

## 🐙 GitHub Pages (Recommended for Beginners)

GitHub Pages is **completely free** and perfect for static websites.

### Prerequisites
- GitHub account
- Git installed on your computer
- Project cloned/forked

### Step-by-Step

#### 1. Initialize Git Repository (if not already done)
```bash
cd brew-haven-cafe
git init
git add .
git commit -m "Initial commit: Brew Haven Café website"
```

#### 2. Create a GitHub Repository
- Go to [github.com/new](https://github.com/new)
- Repository name: `brew-haven-cafe` (or your choice)
- Description: "Website for Brew Haven Café"
- Choose **Public** for GitHub Pages to work
- Click **Create repository**

#### 3. Add Remote and Push
```bash
# Add your GitHub repository as remote
git remote add origin https://github.com/YOUR-USERNAME/brew-haven-cafe.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

#### 4. Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Scroll to **Pages** section (left sidebar)
4. Under "Source", select:
   - Branch: **main**
   - Folder: **/ (root)**
5. Click **Save**

#### 5. Your Website is Live! 🎉
Your site will be available at:
```
https://YOUR-USERNAME.github.io/brew-haven-cafe
```

It may take 1-2 minutes to become active.

### Updating Your Website
```bash
# Make changes to index.html or other files

# Stage and commit changes
git add .
git commit -m "Update: Changed menu items"

# Push to GitHub
git push origin main
```

Changes will be live within 1-2 minutes!

---

## 🔗 Netlify

Easy drag-and-drop deployment with continuous updates.

### Method 1: Drag and Drop (Easiest)

#### 1. Prepare Your Folder
- Make sure `index.html` is in the root folder
- Make sure all other files are present

#### 2. Go to Netlify
- Visit [netlify.com](https://netlify.com)
- Sign up with GitHub, GitLab, Bitbucket, or email

#### 3. Deploy
1. Click **Add new site** → **Deploy manually**
2. Drag and drop your `TASK 3` folder
3. Your site is deployed! 🎉

Your URL will be something like:
```
https://admiring-lalande-1a2b3c.netlify.app
```

### Method 2: Connect GitHub Repository

#### 1. Create GitHub Repository (see GitHub Pages setup above)

#### 2. Connect to Netlify
1. Go to [netlify.com](https://netlify.com)
2. Sign in with GitHub
3. Click **New site from Git**
4. Select **GitHub**
5. Choose your `brew-haven-cafe` repository
6. Click **Deploy site**

#### 3. Automatic Updates
- Every push to GitHub automatically deploys!
- No manual work needed

### Custom Domain on Netlify
1. Go to your Netlify site settings
2. Under **Domain settings**, click **Add custom domain**
3. Enter your domain (e.g., `brewhavencafe.com`)
4. Follow DNS instructions
5. Set up SSL (automatic, free)

---

## ⚡ Vercel

Extremely fast deployment with excellent performance.

### Step-by-Step

#### 1. Prepare Repository
- Create GitHub repository with your code
- Make sure it's public

#### 2. Go to Vercel
- Visit [vercel.com](https://vercel.com)
- Click **Sign Up**
- Choose **Sign up with GitHub**

#### 3. Import Project
1. Click **Import Project**
2. Select **Import Git Repository**
3. Paste your GitHub repository URL
4. Click **Import**

#### 4. Deploy
1. Leave settings as default
2. Click **Deploy**
3. Your site is live! 🚀

Your URL will be:
```
https://brew-haven-cafe.vercel.app
```

### Custom Domain
1. Go to your project settings
2. Under **Domains**, add your custom domain
3. Update DNS settings as instructed
4. Free SSL certificate automatically issued

---

## 🔥 Firebase Hosting

Google's hosting platform with excellent reliability.

### Prerequisites
- Google account
- Firebase CLI installed:
```bash
npm install -g firebase-tools
```

### Step-by-Step

#### 1. Create Firebase Project
1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Click **Create Project**
3. Project name: `brew-haven-cafe`
4. Follow the wizard
5. Click **Create Project**

#### 2. Initialize Firebase
```bash
cd brew-haven-cafe
firebase login  # Sign in with Google
firebase init hosting
```

When prompted:
- Use existing project? **Yes** → Select your project
- Public directory? **.(current directory)**
- Configure as single-page app? **No**
- Set up automatic builds? **No**

#### 3. Deploy
```bash
firebase deploy
```

Your site is live at:
```
https://YOUR-PROJECT-ID.web.app
```

### Update Your Website
```bash
# Make changes to index.html

# Deploy again
firebase deploy
```

### Custom Domain
1. Go to Firebase Console → Hosting
2. Click **Add custom domain**
3. Enter your domain
4. Follow DNS instructions

---

## 🖥️ Your Own Server

If you have a web server (VPS, Shared Hosting, etc.)

### Requirements
- Web server (Apache, Nginx, etc.)
- FTP/SFTP access or SSH access
- Domain name (optional)

### Method 1: FTP (Easiest for Beginners)

#### 1. Get FTP Credentials
- Contact your hosting provider
- Get: FTP host, username, password

#### 2. Upload Files
- Download FTP client (e.g., FileZilla)
- Connect to your server
- Upload files to `public_html` folder
- Your site is live!

### Method 2: SSH / Terminal (Advanced)

```bash
# SSH into your server
ssh username@your-server.com

# Navigate to web directory
cd public_html

# Clone or copy files
git clone https://github.com/YOUR-USERNAME/brew-haven-cafe.git .

# Your website is live!
```

### Method 3: Control Panel (cPanel, Plesk, etc.)

1. Log into your hosting control panel
2. Go to **File Manager** or **FTP Manager**
3. Upload `index.html` and other files
4. Your website is live!

---

## 🌐 Domain Setup

### Buy a Domain
Popular registrars:
- [Namecheap](https://www.namecheap.com)
- [GoDaddy](https://www.godaddy.com)
- [Google Domains](https://domains.google)
- [Bluehost](https://www.bluehost.com)

### Point Domain to Your Hosting

#### For GitHub Pages
1. Go to your domain registrar
2. Find **DNS Settings** or **Name Servers**
3. Update to GitHub's nameservers:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`

Or add CNAME record: `YOUR-USERNAME.github.io`

#### For Netlify/Vercel/Firebase
- They provide specific DNS instructions
- Usually a CNAME record or nameserver change
- Follow their setup wizard (very clear)

#### For Custom Server
- Update nameservers to your server's nameservers
- Or set A record to your server's IP address

### Update Your Repository

Add domain to your GitHub repository:

#### For GitHub Pages
1. Go to your repository
2. Settings → Pages
3. Under "Custom domain", enter your domain
4. Click Save
5. Add CNAME file (GitHub usually does this automatically)

#### For Netlify/Vercel/Firebase
- Follow their custom domain instructions
- Usually automatic SSL/HTTPS

---

## 🔒 HTTPS/SSL Certificate

**Always use HTTPS** for security!

### GitHub Pages
✅ Automatic HTTPS included

### Netlify
✅ Automatic HTTPS included

### Vercel
✅ Automatic HTTPS included

### Firebase Hosting
✅ Automatic HTTPS included

### Your Own Server
Use Let's Encrypt (free):
```bash
# Install Certbot
sudo apt update
sudo apt install certbot python3-certbot-apache  # or -nginx

# Generate certificate
sudo certbot certonly --standalone -d yourdomain.com

# Set up auto-renewal
sudo systemctl enable certbot.timer
```

---

## 📊 Performance Tips

### 1. Minify Code (Optional)
Reduce file size:
- Remove comments
- Remove extra spaces
- Use online minifiers

### 2. Optimize Images
- Compress images before adding
- Use modern formats (WebP)
- Use responsive images

### 3. Cache Settings
- Let your hosting set cache headers
- Most platforms do this automatically

### 4. Content Delivery Network
- Netlify/Vercel/Firebase use CDN automatically
- For own server, consider Cloudflare (free tier)

### 5. Monitor Performance
- Use Google PageSpeed Insights
- Use WebPageTest
- Use GTmetrix

---

## 🐛 Troubleshooting

### Website Not Loading
- [ ] Check if you have internet connection
- [ ] Check if domain is pointing to correct server
- [ ] Check if HTTPS is required
- [ ] Clear browser cache (Ctrl+Shift+Delete)
- [ ] Try in incognito/private mode

### Images Not Showing
- [ ] Check Unsplash URLs are accessible
- [ ] Use absolute URLs (https://...)
- [ ] Check image permissions
- [ ] Open image URL in browser to verify

### Form Not Working
- [ ] Check browser console for errors
- [ ] Verify WhatsApp API format
- [ ] Check Phone number format
- [ ] Test in different browser

### 404 Errors
- [ ] Check file paths are correct
- [ ] Ensure index.html is in root
- [ ] Check folder structure
- [ ] Verify GitHub Pages branch is correct

### Site Very Slow
- [ ] Optimize images
- [ ] Check image file sizes
- [ ] Use different hosting (try Netlify/Vercel)
- [ ] Check DNS propagation time
- [ ] Monitor server resources

### Domain Not Resolving
- [ ] Wait 24-48 hours for DNS to propagate
- [ ] Check DNS records in registrar
- [ ] Use [WhatsMyDNS](https://www.whatsmydns.net)
- [ ] Clear browser DNS cache
- [ ] Contact hosting support

### SSL Certificate Errors
- [ ] Wait for automatic SSL (usually 24 hours)
- [ ] Force HTTPS in server settings
- [ ] Check certificate expiration
- [ ] For Let's Encrypt: check account email

---

## ✅ Pre-Deployment Checklist

Before deploying, verify:
- [ ] `index.html` opens correctly locally
- [ ] All links work
- [ ] All images load
- [ ] Mobile view looks good
- [ ] Form submission works
- [ ] No console errors
- [ ] GitHub repository is ready
- [ ] Domain name secured (if custom domain)
- [ ] DNS configured (if custom domain)

---

## 🎯 Recommended Setup

**For beginners:** GitHub Pages
- Free
- Simple to set up
- Great for learning
- GitHub included

**For professionals:** Netlify or Vercel
- Free tier great
- Easy deployment
- Good performance
- Excellent support

**For businesses:** Own server or dedicated hosting
- Full control
- Better for growth
- Custom configurations
- Higher cost

---

## 📚 Additional Resources

- [GitHub Pages Docs](https://pages.github.com/)
- [Netlify Docs](https://docs.netlify.com/)
- [Vercel Docs](https://vercel.com/docs)
- [Firebase Hosting Docs](https://firebase.google.com/docs/hosting)
- [Domain Registration Guide](https://www.namecheap.com/support/knowledgebase/)
- [DNS Explained](https://www.cloudflare.com/learning/dns/what-is-dns/)

---

## 🆘 Need Help?

- Check the README.md
- Read the QUICK_START.md
- Check platform-specific documentation
- Post on platform communities
- Contact platform support

---

**Your Brew Haven Café website is ready to go live! 🚀☕**

Choose your hosting platform and deploy today!
