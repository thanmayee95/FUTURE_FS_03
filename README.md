<<<<<<< HEAD
<<<<<<< HEAD
# Personal Professional Portfolio

This repo contains a full-stack personal portfolio.

Structure

- `/client` — Vite + React frontend (dark theme). Run with `npm run dev`.
- `/server` — Node.js + Express backend for contact form. Run with `npm start`.

Quick start

1. Create `.env` files from the `.env.example` files in each folder.
2. Start backend:

```bash
cd server
npm install
npm start
```

3. Start frontend:

```bash
cd client
npm install
npm run dev
```

Deployment

- Frontend: Vercel/Netlify (build output from Vite)
- Backend: Render/Railway/Heroku — configure environment variables for `MONGO_URI` and email credentials.

Local test

Start the server (from project root):

```bash
cd server
npm install
npm run dev
```

Start the client:

```bash
cd client
npm install
npm run dev
```

Test contact endpoint (server must be running):

```bash
node server/test-contact.js
```

Environment variables

- `server/.env` — set `MONGO_URI`, `EMAIL_HOST`, `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_TO`.
- `client/.env` — set `VITE_API_URL` to point at the running backend (default is http://localhost:5000).
=======
# Brew Haven Café - Website Project

## 📋 PROJECT OVERVIEW

**Business Name:** Brew Haven Café  
**Location:** 4th Block, Jayanagar, Bengaluru 560041  
**Project Type:** Complete Responsive Website for a Local Café  
**Target Audience:** Students, professionals, couples, friends  

---

## 🎯 BUSINESS DETAILS

### About the Café
Brew Haven Café is a cozy, welcoming coffee shop designed for students, professionals, and friends. The café offers:
- **Cozy ambience** with warm lighting and comfortable seating
- **Budget-friendly menu** with affordable prices
- **Free Wi-Fi** for all customers
- **Friendly staff** dedicated to customer satisfaction

### Special Features
✅ Cozy ambience perfect for relaxation  
✅ Budget-friendly menu (₹50-₹120)  
✅ Free Wi-Fi for students and professionals  
✅ Comfortable seating for study and work  
✅ Perfect for meetings and casual hangouts  

---

## 💻 WEBSITE FEATURES

### Homepage
- **Hero Section** with aesthetic nature view background
- **About & Ambience** descriptive content
- **Emotional Connection** messaging designed to attract customers

### Navigation Menu
1. **Home** - Homepage with about section
2. **Menu** - Complete café menu with prices
3. **Address & Location** - Address, hours, phone, and Google Maps
4. **Gallery** - 6 high-quality photos of café and food
5. **WhatsApp** - Direct WhatsApp contact button
6. **Book a Table** - Simple table reservation form

### Responsive Design
✅ Mobile-friendly layout (works on phones, tablets, desktops)  
✅ Touch-friendly buttons  
✅ Readable fonts and proper spacing  
✅ Fast load times  

---

## 🎨 DESIGN GUIDELINES

### Color Palette
- **Coffee Brown** (#6F4E37) - Primary color
- **Cream** (#FFF8E7) - Background
- **Warm Beige** (#D9B382) - Navigation background
- **Deep Green** (#355C4A) - Text and headings
- **Accent Orange** (#FFB347) - Buttons and highlights

### Typography
- **Headings:** Montserrat (bold, modern)
- **Body Text:** Open Sans (clean, readable)

### UI Style
- Modern, cozy, minimal design
- Rounded corners for friendly feel
- Soft shadows for depth
- Warm, inviting imagery

---

## 📝 CONTENT SPECIFICATIONS

### Menu Items & Prices (INR)

**Coffee:**
- Espresso - ₹60
- Cappuccino - ₹90
- Café Latte - ₹100
- Filter Coffee - ₹50
- Cold Coffee - ₹80

**Snacks:**
- Veg Sandwich - ₹70
- Cheese Garlic Bread - ₹80
- Masala Fries - ₹60
- Paneer Wrap - ₹90

**Desserts:**
- Chocolate Brownie - ₹60
- Muffin - ₹50
- Choco Lava Cake - ₹80

**Combos:**
- Coffee + Sandwich - ₹120
- Coffee + Brownie - ₹110

### Contact Information
- **Address:** Brew Haven Café, 4th Block, Jayanagar, Bengaluru 560041
- **Hours:** Mon–Sun: 8:00 AM – 9:00 PM
- **Phone:** +91 98765 43210
- **WhatsApp:** https://wa.me/919876543210
- **Google Maps:** Embedded in Address & Location section

### Gallery Photos (6 Images)
1. Café Interior - "A cozy corner for every mood"
2. Coffee Cup - "Freshly brewed happiness"
3. Friends at Café - "Perfect spot for friends and work"
4. Warm Lights - "Warm lights, warm hearts"
5. Latte Art - "Artistic latte designs you'll love"
6. Dessert - "Delectable desserts and sweet treats"

---

## 🚀 HOW TO RUN THE WEBSITE

### Method 1: Open in Browser
1. Locate `index.html` in the folder
2. Right-click the file
3. Select "Open with" → Choose your browser (Chrome, Firefox, etc.)

### Method 2: Use Live Server (VS Code)
1. Install "Live Server" extension in VS Code
2. Right-click `index.html`
3. Select "Open with Live Server"
4. Website will open with live reload enabled

### Method 3: Double-Click
1. Simply double-click `index.html`
2. It will open in your default browser

---

## 📱 MOBILE-FRIENDLY FEATURES

✅ Single-column layout on mobile screens  
✅ Touch-friendly buttons (minimum 44px height)  
✅ Responsive images that scale properly  
✅ Easy-to-read fonts on all devices  
✅ Proper spacing and padding for mobile  
✅ Fast loading times  

---

## 📊 TABLE BOOKING FEATURE

The website includes a simple table booking form with:
- **Name Field** - Customer's full name
- **Phone Field** - 10-digit Indian phone number
- **Guest Count** - 1-20 guests
- **Date & Time** - Reservation date and time
- **Confirmation Message** - "Thank you for booking your table! We look forward to welcoming you at Brew Haven Café."

---

## 📂 FOLDER STRUCTURE

```
TASK 3/
├── index.html          (Complete website code)
├── README.md           (This file - Project documentation)
└── Project Summary.txt (Project description)
```

---

## 🎓 SKILLS DEMONSTRATED

✅ **HTML5** - Semantic markup, form handling  
✅ **CSS3** - Responsive design, flexbox, media queries  
✅ **JavaScript** - Section navigation, form handling  
✅ **UI/UX Design** - Color theory, typography, layout  
✅ **Responsive Web Design** - Mobile-first approach  
✅ **Business Communication** - Content writing, client-focused messaging  
✅ **Web Performance** - Fast load times, optimized images  

---

## 💡 KEY FEATURES

### Hero Section
- Aesthetic nature view background image
- Overlay text box with café description
- Modern, inviting design

### Navigation
- Sticky navigation bar for easy access
- Smooth transitions on hover
- Clear button labels

### Menu Page
- Well-organized table format
- Categorized items (Coffee, Snacks, Desserts, Combos)
- Clear pricing in INR

### Gallery
- 6 high-quality images
- Photo captions describing ambience
- Responsive grid layout

### Address & Location
- Complete address and hours
- Clickable phone number
- Embedded Google Maps
- Easy to find the café

### WhatsApp Integration
- Direct messaging link
- Quick contact option
- Real-time communication

### Table Booking
- Simple, user-friendly form
- Date and time selection
- Confirmation on submission

---

## 🔧 CUSTOMIZATION GUIDE

### To Change Address:
1. Open `index.html`
2. Find "4th Block, Jayanagar, Bengaluru 560041"
3. Replace with new address
4. Update Google Maps URL in the Maps embed

### To Change Phone Number:
1. Find "+919876543210" in the code
2. Replace with new phone number
3. Both WhatsApp and call links will work with new number

### To Add/Remove Menu Items:
1. Navigate to Menu section
2. Add or remove `<tr>` table rows
3. Keep format consistent

### To Change Colors:
1. Find CSS `:root` section at the top
2. Edit color values (RGB hex codes)
3. Changes apply throughout the site

### To Update Gallery Images:
1. Find gallery section
2. Replace image URLs with new ones
3. Update captions as needed

---

## 📈 HOW THIS WEBSITE HELPS THE CAFÉ

### Professional Image
✅ Modern, professional online presence  
✅ High-quality design and layout  
✅ Brand consistency across sections  

### Customer Attraction
✅ Easy-to-find menu with prices  
✅ Clear location and directions  
✅ Photo gallery showcasing ambience  
✅ Simple booking system  

### Trust Building
✅ Complete business information  
✅ Professional presentation  
✅ Mobile-friendly (accessible to everyone)  
✅ WhatsApp contact for quick queries  

### Google Visibility
✅ Well-structured HTML for search engines  
✅ Mobile-responsive (required by Google)  
✅ Address and phone information  
✅ Google Maps integration  

---

## 🎯 PROJECT SUMMARY

**Business Problem:**  
Brew Haven Café needed an online presence to attract more customers and establish credibility.

**Solution:**  
A modern, responsive website that showcases the café's ambience, menu, location, and offers easy ways for customers to contact and book.

**Impact:**  
- Professional image for the café
- Increased customer reach
- Easy online reservations
- Better visibility on Google Search
- Direct customer communication via WhatsApp

---

## 📋 INTERNSHIP PROJECT CHECKLIST

✅ Business description and content  
✅ Complete responsive HTML code  
✅ CSS styling (color palette, fonts, layout)  
✅ JavaScript for navigation and form handling  
✅ Mobile-friendly design  
✅ Gallery with 6+ images  
✅ Menu with prices  
✅ Contact information and location  
✅ Table booking feature  
✅ WhatsApp integration  
✅ Google Maps embed  
✅ Professional design guidelines  

---

## 🚀 DEPLOYMENT OPTIONS

### Option 1: Free Hosting (Recommended for Café)
- **Netlify** (netlify.com) - Free, easy deployment
- **GitHub Pages** - Free, version control
- **Vercel** - Free, fast performance

### Option 2: Traditional Hosting
- Buy a domain (godaddy.com, namecheap.com)
- Get web hosting (bluehost.com, hostinger.com)
- Upload files via FTP

### Option 3: No Hosting
- Keep on local computer
- Share HTML file via email/USB
- Open directly in browser

---

## 📞 SUPPORT & MAINTENANCE

### To Update Content:
Simply edit `index.html` with any text editor and save.

### To Update Images:
Replace image URLs in the `<img>` tags with new image links.

### To Change Menu Prices:
Edit the price values in the Menu table section.

### Browser Compatibility:
✅ Chrome (all versions)  
✅ Firefox (all versions)  
✅ Safari (all versions)  
✅ Edge (all versions)  
✅ Mobile browsers (iOS Safari, Chrome Mobile)  

---

## 📄 FILE INFORMATION

- **File Name:** index.html
- **File Type:** HTML5 + CSS3 + JavaScript
- **Size:** Lightweight (~370 KB with inline styles)
- **Load Time:** <2 seconds on average internet
- **Last Updated:** February 20, 2026

---

## ✨ SPECIAL NOTES

- All images are from Unsplash (free, high-quality)
- No external libraries required
- No server-side processing needed
- Fully self-contained HTML file
- Easy to customize and maintain

---

**Created for:** Brew Haven Café Project  
**Project Type:** Internship Portfolio  
**Presented By:** [Your Name]  
**Date:** February 20, 2026  

---

Thank you for reviewing this project! The website is ready for presentation to the café owner. 🎉☕
>>>>>>> 2f31c8c (CAFE WEBSITE)
=======
# FUTURE_FS_01
>>>>>>> f1fda0c (Initial commit)
