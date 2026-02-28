# 🔧 Maintenance & Support Guide

Regular maintenance ensures your website runs smoothly and securely.

## 📋 Table of Contents

1. [Regular Maintenance Tasks](#regular-maintenance-tasks)
2. [Updating Content](#updating-content)
3. [Monitoring Performance](#monitoring-performance)
4. [Security Checklist](#security-checklist)
5. [Backup & Recovery](#backup--recovery)
6. [Troubleshooting](#troubleshooting)
7. [Support Resources](#support-resources)

---

## 📅 Regular Maintenance Tasks

### Daily Tasks
- ✅ Monitor website is accessible
- ✅ Check for customer inquiries
- ✅ Review booking form submissions
- ✅ Respond to WhatsApp messages

### Weekly Tasks
- ✅ Check Google Analytics (if set up)
- ✅ Review any error logs
- ✅ Test all links are working
- ✅ Verify images are loading
- ✅ Check mobile responsiveness

### Monthly Tasks
- ✅ Update menu items/prices if needed
- ✅ Review gallery photos
- ✅ Update operation hours if changed
- ✅ Check contact information accuracy
- ✅ Test booking form functionality
- ✅ Review website performance

### Quarterly Tasks (Every 3 Months)
- ✅ Complete security audit
- ✅ Review and update testimonials
- ✅ Backup all files
- ✅ Update promotional content
- ✅ Check for any broken features
- ✅ Review and update documentation

### Annual Tasks
- ✅ Major content refresh
- ✅ Update hero image/gallery
- ✅ Review design and colors
- ✅ Plan next year updates
- ✅ Archive old changelog entries
- ✅ License/legal review

---

## 📝 Updating Content

### Quick Content Updates

#### Update Menu
**Time:** 5 minutes

1. Open `index.html` in text editor
2. Find Menu section (~line 180)
3. Update item names and prices
4. Save file
5. Refresh website

#### Update Hours
**Time:** 2 minutes

1. Find About section (~line 230)
2. Update hours of operation
3. Save file
4. Refresh website

#### Update Contact Info
**Time:** 3 minutes

1. Find Address section (~line 212)
2. Update phone, email, address
3. Save file
4. Refresh website

#### Add Gallery Photo
**Time:** 10 minutes

1. Find a photo (Unsplash, Pexels, etc.)
2. Copy image URL
3. Find Gallery section (~line 246)
4. Add new image object to array
5. Add caption
6. Save and test

### Content Update Tips

**Before You Update:**
- [ ] Backup current `index.html`
- [ ] Make one change at a time
- [ ] Test after each change
- [ ] Save changes frequently

**File Locations:**
- Menu: Lines ~180-200
- About/Hours: Lines ~220-231
- Contact Info: Lines ~212-218
- Gallery: Lines ~246-280

---

## 📊 Monitoring Performance

### Check Website Speed

**Using Google PageSpeed Insights:**

1. Go to [pagespeed.web.dev](https://pagespeed.web.dev)
2. Enter your website URL
3. Click **Analyze**
4. Review results
5. Note any suggestions

**Good Scores:**
- Desktop: >90
- Mobile: >80

**If Score is Low:**
- Optimize images
- Minify code
- Reduce external requests
- Use better hosting

### Monitor Uptime

**Using Uptime Monitor:**

1. Go to [uptimerobot.com](https://uptimerobot.com)
2. Create free account
3. Add your website URL
4. Set alert frequency
5. Monitor alerts

### Check Mobile Experience

**Test on Real Devices:**
- [ ] iPhone (Safari)
- [ ] Android phone (Chrome)
- [ ] Tablet (landscape and portrait)
- [ ] Different screen sizes

**Use Browser Tools:**
- Chrome DevTools (F12)
- Firefox Developer Tools (F12)
- Safari Web Inspector

### Analytics Setup (Optional)

**Add Google Analytics:**

1. Go to [google.com/analytics](https://google.com/analytics)
2. Create account
3. Get tracking ID
4. Add to website head
5. Monitor traffic

---

## 🔒 Security Checklist

### Monthly Security Review

- [ ] HTTPS is enabled (look for 🔒 in browser)
- [ ] No suspicious admin access patterns
- [ ] Backup files are secure
- [ ] No sensitive data on website
- [ ] All links point to legitimate sites

### Password Security

- ✅ Use strong password for hosting
- ✅ Use different password for GitHub
- ✅ Update passwords every 3 months
- ✅ Never share passwords
- ✅ Use password manager

### File Security

- ✅ Keep backups offline
- ✅ Don't commit sensitive data
- ✅ Use `.gitignore` properly
- ✅ Regularly audit file access
- ✅ Monitor for unauthorized changes

### Hosting Security

- [ ] Enable two-factor authentication (If available)
- [ ] Monitor login attempts
- [ ] Use SFTP instead of FTP
- [ ] Keep hosting account updated
- [ ] Review security logs monthly

### SSL/HTTPS

- [ ] Website uses HTTPS (starts with https://)
- [ ] SSL certificate is valid
- [ ] Certificate won't expire soon
- [ ] Mixed content warnings? (None should appear)

---

## 💾 Backup & Recovery

### Why Backups Matter

Protect against:
- Accidental deletions
- Malicious attacks
- Server failures
- Human errors
- Hosting provider issues

### How to Backup

#### Method 1: Manual Backup (Simple)

**Daily:**
```bash
# Copy your TASK 3 folder
# Save to external drive
# Or cloud storage (Google Drive, Dropbox, OneDrive)
```

**File location:** `c:\Users\HARSHITHA\OneDrive\Desktop\TASK 3\`

**Backup location suggestions:**
- External USB drive
- Google Drive
- Dropbox
- OneDrive (already using!)
- AWS S3

#### Method 2: GitHub Backup (Automatic)

```bash
# GitHub automatically backs up your code
# Every push = backup
# Can restore from GitHub anytime

git push origin main
```

#### Method 3: Hosting Backup (If Available)

Most hosting platforms provide:
- Automatic daily backups
- One-click restore
- Rollback to previous version

Check with your hosting provider.

### Backup Schedule

**Critical Files to Backup:**
- `index.html` (main website)
- All `.md` files (documentation)
- `.gitignore`, `LICENSE`, `package.json`

**Backup Frequency:**
- After major updates: Immediate
- Weekly: Regular backup
- Monthly: Archive backup

### Restore from Backup

**If something goes wrong:**

1. Create new folder
2. Download backup files
3. Replace current files
4. Test everything
5. Deploy updated files

---

## 🐛 Troubleshooting

### Problem: Website Not Showing

**Check:**
1. Is internet working?
2. Is domain pointing to right place?
3. Are DNS settings correct?
4. Is hosting turned on?
5. Did you deploy the latest version?

**Solution:**
- Wait 24 hours for DNS to update
- Clear browser cache (Ctrl+Shift+Delete)
- Try different browser
- Contact hosting support

### Problem: Images Not Loading

**Causes:**
- Broken URL
- Image deleted or moved
- No internet connection
- CORS issue

**Solutions:**
```html
<!-- Check image URL works directly -->
<!-- Copy image address in browser -->
<!-- Replace broken URL -->
```

### Problem: Form Not Working

**Check:**
1. Open browser DevTools (F12)
2. Check Console tab
3. Look for error messages
4. Phone number format correct?
5. Email format valid?

**Solutions:**
- Update phone number format
- Check email address
- Clear browser cache
- Try different browser

### Problem: Mobile Version Looks Bad

**Check:**
1. Did you test on actual phone?
2. What browser/device?
3. What specific issue?

**Solutions:**
- Check media queries in CSS
- Test at different zoom levels
- Use Chrome DevTools mobile view
- Test on actual devices

### Problem: Slow Website

**Causes:**
- Large images
- Slow hosting
- Too many external requests
- Unoptimized code

**Solutions:**
- Optimize images
- Use better hosting
- Minimize external calls
- Enable caching

### Problem: Data Loss/File Corruption

**Immediate Action:**
1. Stop working on file
2. Don't overwrite anything
3. Restore from backup immediately
4. Check git history if using GitHub

**Prevention:**
- Keep regular backups
- Use git commits
- Test before uploading
- Never force overwrite

---

## 📞 Support Resources

### Documentation
- 📖 README.md - Full documentation
- 🚀 QUICK_START.txt - Getting started
- 🎨 CUSTOMIZATION.md - How to customize
- 🌐 DEPLOYMENT.md - Deployment guide
- 🔧 MAINTENANCE.md - This file!

### Online Resources
- [MDN Web Docs](https://developer.mozilla.org/) - Web development
- [W3Schools](https://www.w3schools.com/) - HTML/CSS/JS
- [Stack Overflow](https://stackoverflow.com/) - Ask questions
- [GitHub Community](https://github.community/) - GitHub help

### Hosting Support

**GitHub Pages:**
- [Help Documentation](https://docs.github.com/en/pages)
- [Support Community](https://github.community/)

**Netlify:**
- [Netlify Docs](https://docs.netlify.com/)
- [Support Center](https://support.netlify.com/)

**Vercel:**
- [Vercel Docs](https://vercel.com/docs)
- [Support Chat](https://vercel.com/support)

**Firebase:**
- [Firebase Docs](https://firebase.google.com/docs)
- [Support](https://firebase.google.com/support)

### Expert Help

**If you get stuck:**
1. Check documentation again
2. Search online for error message
3. Ask on Stack Overflow
4. Contact company support
5. Hire freelance developer

---

## 📊 Maintenance Log Template

Keep track of changes:

```markdown
## 2024 Maintenance Log

### January 15
- Updated menu items
- Added new gallery photo
- Fixed broken WhatsApp link
- Status: ✅ All working

### January 20
- Optimized images
- Updated hours
- No issues found
- Status: ✅ All working

### February 1
- Monthly backup created
- Security audit passed
- Performance score: 95
- Status: ✅ Excellent
```

---

## 🔄 Update Workflow

### Best Practice Workflow

```
1. Create backup
   ↓
2. Make changes
   ↓
3. Test locally (if possible)
   ↓
4. Test on mobile
   ↓
5. Deploy/Upload
   ↓
6. Verify live website
   ↓
7. Announce update (if major)
   ↓
8. Log changes
```

### Change Tracking

**In GitHub:**
```bash
git add .
git commit -m "Update: Changed menu items"
git push origin main
```

**In Local Backup:**
- Create dated folder
- Example: `backup_2024-01-15`
- Store old `index.html`

---

## ⚡ Quick Reference

### File Locations

| Content | File | Line | Time |
|---------|------|------|------|
| Menu | index.html | 180-200 | 5 min |
| Colors | index.html | 22-29 | 3 min |
| Gallery | index.html | 246-280 | 10 min |
| Contact | index.html | 212-218 | 3 min |
| Hours | index.html | 230-231 | 2 min |
| Hero Image | index.html | 98 | 5 min |

### Common Commands

**GitHub:**
```bash
git add .
git commit -m "Update: description"
git push origin main
```

**Check status:**
```bash
git status
git log --oneline -5
```

**Undo changes:**
```bash
git checkout -- filename
```

---

## 🎯 Annual Maintenance Checklist

Every year, complete this checklist:

- [ ] Full content audit
- [ ] Design refresh assessment
- [ ] Security audit
- [ ] Performance optimization
- [ ] Update gallery
- [ ] Archive old testimonials
- [ ] Plan next year updates
- [ ] Update version number
- [ ] Archive old logs
- [ ] Review analytics
- [ ] Backup creation
- [ ] Update contributors list

---

## 📈 Success Metrics

Track website health:

### Performance
- Page load time: < 2 seconds
- Mobile score: > 80
- Desktop score: > 90
- Uptime: > 99.9%

### Traffic (Optional)
- Monthly visitors
- Page views
- Bounce rate
- Average time on site

### User Engagement
- Booking form submissions
- WhatsApp clicks
- Google Maps views
- Form completion rate

---

## 🆘 Emergency Procedures

### Website Down

**Immediate:**
1. Check if hosting is live
2. Check internet connection
3. Check domain DNS
4. Contact hosting support
5. Update status (if you have social media)

**Restore:**
1. Access backups
2. Restore latest version
3. Test thoroughly
4. Deploy
5. Verify live

### Data Loss

**Immediate:**
1. Stop all operations
2. Assess damage
3. Restore from latest backup
4. Verify integrity
5. Go live

### Security Breach

**Immediate:**
1. Assess scope
2. Take site offline (if needed)
3. Check logs
4. Remove malicious code
5. Update all passwords
6. Restore from clean backup
7. Strengthen security
8. Go live

---

## 📚 Additional Tips

### Stay Updated
- Follow hosting platform news
- Check for security announcements
- Review documentation updates
- Monitor technology changes

### Plan Ahead
- Schedule maintenance during low traffic
- Announce major changes
- Give users notice
- Have rollback plan

### Document Everything
- Keep maintenance logs
- Record all changes
- Document customizations
- Archive old versions

### Test First
- Test changes locally
- Test on multiple devices
- Test in different browsers
- Have backup before deploying

---

## 🎓 Learning Resources

Improve your website skills:

- **HTML/CSS:** [W3Schools](https://www.w3schools.com/)
- **JavaScript:** [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- **Git:** [Git Book](https://git-scm.com/book/en/v2)
- **Hosting:** Hosting provider documentation
- **Design:** [Design Guidelines](https://material.io/design)

---

## 📞 Contact & Support

**For this specific website:**
- 📧 hello@brewhavencafe.com
- 📱 +91 98765 43210
- 📍 4th Block, Jayanagar, Bengaluru 560041

**For technical issues:**
- GitHub Issues (if using GitHub)
- Hosting provider support
- Stack Overflow (for code questions)
- Freelance developer

---

## ✅ Maintenance Sign-Off

**Last Maintenance:** [Date]
**Performed By:** [Your Name]
**Status:** ✅ All Systems Operational

---

**Keep your website healthy and secure! 🚀☕**

Remember: Regular maintenance prevents major problems!
