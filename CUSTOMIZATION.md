# 🎨 Customization Guide - Brew Haven Café Website

Complete guide to customize the Brew Haven Café website to match your café's unique brand.

## 📋 Table of Contents

1. [Basic Information](#basic-information)
2. [Colors & Design](#colors--design)
3. [Fonts & Typography](#fonts--typography)
4. [Images & Gallery](#images--gallery)
5. [Menu Items](#menu-items)
6. [Contact Information](#contact-information)
7. [Google Maps](#google-maps)
8. [Advanced Customization](#advanced-customization)

---

## 💼 Basic Information

Replace basic café information throughout the website.

### Café Name & Slogan

**File:** `index.html`

Find and replace all instances:

```html
<!-- In the <title> tag (line ~6) -->
<title>Brew Haven Café - Your Perfect Coffee Experience</title>

<!-- In navbar (line ~82) -->
<div class="navbar-brand">Brew Haven Café</div>

<!-- In hero section (line ~107) -->
<h1>Brew Haven Café</h1>
<p>Your cozy corner for perfect coffee & warm moments</p>
```

### Example:
```html
<title>Artisan Coffee Co. - Fresh Brew Daily</title>
<div class="navbar-brand">Artisan Coffee Co.</div>
<h1>Artisan Coffee Co.</h1>
<p>Premium specialty coffee in a relaxed atmosphere</p>
```

---

## 🎨 Colors & Design

The website uses CSS variables for easy color changes.

### CSS Variables Location

**File:** `index.html` → Lines 22-29 (inside `<style>`)

```css
:root {
    --brown: #6F4E37;        /* Primary brown */
    --cream: #FFF8E7;        /* Background cream */
    --beige: #D9B382;        /* Accent beige */
    --green: #355C4A;        /* Secondary green */
    --orange: #FFB347;       /* Highlight orange */
    --dark-brown: #4A3728;   /* Dark variant */
    --light-text: #333;      /* Text color */
}
```

### Change All Colors at Once

Simply edit the hex color codes:

**Brown (Primary):** `#6F4E37`
```css
--brown: #8B6F47;  /* Lighter brown */
/* or */
--brown: #5C4033;  /* Darker brown */
```

**Cream (Background):** `#FFF8E7`
```css
--cream: #FFFBF0;  /* Lighter cream */
/* or */
--cream: #F5EFE1;  /* Warmer cream */
```

**Beige (Accent):** `#D9B382`
```css
--beige: #E8C4A0;  /* Lighter beige */
/* or */
--beige: #C99A6E;  /* Darker beige */
```

**Green (Secondary):** `#355C4A`
```css
--green: #2D5A52;  /* Darker green */
/* or */
--green: #4A7367;  /* Lighter green */
```

**Orange (Highlight):** `#FFB347`
```css
--orange: #FFA500;  /* Pure orange */
/* or */
--orange: #FF8C42;  /* Darker orange */
```

### Color Selection Tools

Use these online tools to pick colors:
- [Coolors.co](https://coolors.co) - Color palette generator
- [Color-hex.com](https://www.color-hex.com) - Color reference
- [Adobe Color](https://color.adobe.com) - Professional tool
- [Paletton](https://paletton.com) - Advanced color schemes

### Example Coffee Shop Color Schemes

**Traditional Warm:**
```css
--brown: #7B3F00;     /* Deep brown */
--cream: #FFF8DC;     /* Cornsilk */
--beige: #D2B48C;     /* Tan */
--green: #3D5A3D;     /* Dark green */
--orange: #FF9500;    /* Orange */
```

**Modern Minimalist:**
```css
--brown: #2C2C2C;     /* Dark gray */
--cream: #F9F9F9;     /* Off-white */
--beige: #E0E0E0;     /* Light gray */
--green: #4A4A4A;     /* Medium gray */
--orange: #FF6B35;    /* Vibrant orange */
```

**Vibrant Rainbow:**
```css
--brown: #8B4513;     /* Saddle brown */
--cream: #FEFEF5;     /* Almost white */
--beige: #F4A460;     /* Sandy brown */
--green: #2E8B57;     /* Sea green */
--orange: #FF4500;    /* Orange red */
```

---

## 🔤 Fonts & Typography

Change fonts to match your brand style.

### Font Variables

**File:** `index.html` → Lines 30-35

```css
body {
    font-family: 'Open Sans', sans-serif;
    /* Change this for body text */
}

h1, h2, h3, h4, h5, h6 {
    font-family: 'Montserrat', sans-serif;
    /* Change this for headings */
}
```

### Popular Font Combinations

#### Professional
```css
/* Google Fonts */
body { font-family: 'Lato', sans-serif; }
h1, h2, h3 { font-family: 'Playfair Display', serif; }
```

#### Modern Casual
```css
body { font-family: 'Inter', sans-serif; }
h1, h2, h3 { font-family: 'Poppins', sans-serif; }
```

#### Elegant Luxury
```css
body { font-family: 'Cormorant Garamond', serif; }
h1, h2, h3 { font-family: 'Cormorant Garamond', serif; }
```

#### Minimalist Dark
```css
body { font-family: 'IBM Plex Sans', sans-serif; }
h1, h2, h3 { font-family: 'IBM Plex Sans', sans-serif; }
```

### Steps to Change Fonts

1. Visit [Google Fonts](https://fonts.google.com)
2. Search for font name
3. Click **Select this font**
4. Copy the import code
5. Find the `<link>` tags in `index.html` (lines ~12-16)
6. Replace with new import code
7. Update CSS font-family properties

### Current Fonts Used

```html
<!-- In <head> section -->
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Open+Sans:wght@400;600&display=swap" rel="stylesheet">
```

---

## 🖼️ Images & Gallery

Replace hero image and gallery photos.

### Hero Background Image

**File:** `index.html` → Line ~98

```css
#home {
    background: url('https://images.unsplash.com/photo-1495474472639-4d71bcdd2085?w=1200&h=600&fit=crop') center/cover;
    /* Change this URL */
}
```

#### Find New Hero Images

Visit these free image sites:
1. **[Unsplash](https://unsplash.com)** - Search "café" or "coffee"
2. **[Pexels](https://www.pexels.com)** - High quality free images
3. **[Pixabay](https://pixabay.com)** - Royalty-free images
4. **[Freepik](https://www.freepik.com)** - Design resources

#### Steps to Replace Hero Image

1. Find a coffee/café image
2. Right-click → **Copy image address** (or similar)
3. Copy the URL
4. Replace URL in CSS above
5. Save and refresh browser

### Gallery Photos

**File:** `index.html` → Lines 246-280

Gallery images are in an array:

```javascript
const galleryImages = [
    {url: 'https://images.unsplash.com/...', caption: 'Cozy Interior'},
    {url: 'https://images.unsplash.com/...', caption: 'Coffee Art'},
    // ... more images
];
```

#### Replace Individual Gallery Photos

1. Find image URL (copy address from image site)
2. Replace the URL in the array
3. Update caption if desired
4. Save and refresh

#### Add More Gallery Photos

```javascript
// Add new image object
{url: 'https://images.unsplash.com/photo-YOUR-ID?w=400', caption: 'Your Caption'}
```

Maximum recommended: 6-8 images (for performance)

#### Gallery Photo Ideas

Professional coffee shop photos:
- Interior/seating area
- Coffee drinks/latte art
- Food/pastries
- People enjoying café
- Staff/barista
- Special events
- Outdoor seating
- Detailed coffee shots

---

## 🍽️ Menu Items

Update menu with your café's offerings.

### Menu Location

**File:** `index.html` → Lines ~180-200

```html
<table class="menu-table">
    <tr>
        <td>Item Name</td>
        <td>₹ Price</td>
    </tr>
    <!-- More items here -->
</table>
```

### Current Menu Structure

```html
<h3>☕ Coffees</h3>
<table class="menu-table">
    <tr><td>Espresso</td><td>₹80</td></tr>
    <tr><td>Double Espresso</td><td>₹120</td></tr>
    <!-- ... -->
</table>

<h3>🍰 Cakes & Pastries</h3>
<table class="menu-table">
    <!-- ... -->
</table>
```

### Replace Menu Item

**Old:**
```html
<tr><td>Espresso</td><td>₹80</td></tr>
```

**New:**
```html
<tr><td>Cold Brew Concentrate</td><td>₹95</td></tr>
```

### Add New Menu Item

```html
<!-- Add new <tr> inside a table -->
<tr><td>Your Item Name</td><td>₹Your Price</td></tr>
```

### Add New Category

```html
<!-- Add after existing menu tables -->
<h3>🍪 Your Category Name</h3>
<table class="menu-table">
    <tr><td>Item 1</td><td>₹Price1</td></tr>
    <tr><td>Item 2</td><td>₹Price2</td></tr>
</table>
```

### Menu Pricing Tips

- Common categories: Coffee, Tea, Smoothies, Pastries, Snacks
- Price in Indian Rupees (₹)
- Keep 8-15 items total
- Show specialty items
- Include price range

### Example Updated Menu

```html
<h3>☕ Specialty Coffee</h3>
<table class="menu-table">
    <tr><td>Signature Brew</td><td>₹150</td></tr>
    <tr><td>Irish Coffee</td><td>₹180</td></tr>
    <tr><td>Cold Brew</td><td>₹120</td></tr>
    <tr><td>Iced Latte</td><td>₹130</td></tr>
</table>

<h3>🫖 Traditional Tea</h3>
<table class="menu-table">
    <tr><td>Masala Chai</td><td>₹40</td></tr>
    <tr><td>Assam Tea</td><td>₹50</td></tr>
</table>

<h3>🍰 Desserts</h3>
<table class="menu-table">
    <tr><td>Chocolate Cake</td><td>₹80</td></tr>
    <tr><td>Cheesecake</td><td>₹100</td></tr>
</table>
```

---

## 📞 Contact Information

Update address, phone, and email.

### Location Section

**File:** `index.html` → Lines ~212-230

```html
<h3>📍 Our Location</h3>
<p><strong>Address:</strong> 4th Block, Jayanagar, Bengaluru 560041</p>
<p><strong>Phone:</strong> +91 98765 43210</p>
<p><strong>Email:</strong> hello@brewhavencafe.com</p>
```

### Update Your Address

```html
<!-- OLD -->
<p><strong>Address:</strong> 4th Block, Jayanagar, Bengaluru 560041</p>

<!-- NEW -->
<p><strong>Address:</strong> Your Street, Your City, State Pincode</p>
```

### Update Phone Number

```html
<!-- OLD -->
<p><strong>Phone:</strong> +91 98765 43210</p>

<!-- NEW -->
<p><strong>Phone:</strong> +91 YOUR-PHONE-NUMBER</p>
```

### Update Email

```html
<!-- OLD -->
<p><strong>Email:</strong> hello@brewhavencafe.com</p>

<!-- NEW -->
<p><strong>Email:</strong> your-email@yourdomain.com</p>
```

### Update Opening Hours

Find section ~Line 232:

```html
<h3>🕐 Hours of Operation</h3>
<p><strong>Monday - Friday:</strong> 7:00 AM - 10:00 PM</p>
<p><strong>Saturday - Sunday:</strong> 8:00 AM - 11:00 PM</p>
```

---

## 🗺️ Google Maps

Embed your café's location on the map.

### Find Your Map Embed Code

1. Go to [Google Maps](https://maps.google.com)
2. Search for your café address
3. Click **Share** (left side menu)
4. Click **Embed a map**
5. Copy the `<iframe>` code

### Update Map Location

**File:** `index.html` → Lines ~233-238

```html
<!-- OLD: This shows a default location -->
<iframe src="https://www.google.com/maps/embed?pb=..." width="100%" height="300" style="border:0;" allowfullscreen="" loading="lazy"></iframe>

<!-- NEW: Replace with your embed code -->
<iframe src="https://www.google.com/maps/embed?pb=YOUR-NEW-CODE" width="100%" height="300" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
```

### Steps

1. Get embed code from Google Maps (as above)
2. Find the section with `<iframe src=`
3. Replace the entire `src=""` value
4. Keep `width`, `height`, `style`, `allowfullscreen`, `loading` as they are
5. Save and refresh

---

## 🎯 Advanced Customization

### Modify Booking Form

**File:** `index.html` → Lines ~289-315

```html
<form id="bookingForm">
    <input type="text" placeholder="Your Name" required>
    <input type="email" placeholder="Your Email" required>
    <!-- More fields -->
    <button type="submit">Book Table</button>
</form>
```

### Add New Form Fields

```html
<!-- Add inside <form> -->
<input type="number" placeholder="Number of Guests" min="1" max="10" required>
<input type="time" placeholder="Preferred Time" required>
<textarea placeholder="Special Requests" rows="3"></textarea>
```

### Change Button Text

```html
<!-- Change from -->
<button type="submit">Book Table</button>

<!-- To -->
<button type="submit">Reserve Now</button>
```

### Modify Testimonials Section

**File:** `index.html` → Lines ~317-330

```html
<div class="testimonial">
    <p><em>"Great coffee and cozy ambiance!"</em></p>
    <strong>- Guest Name</strong>
</div>
```

Update with real testimonials:

```html
<div class="testimonial">
    <p><em>"Best cappuccino in the city!"</em></p>
    <strong>- Sarah Miller</strong>
</div>
```

### Change Navigation Items

Modify the navigation items (without breaking functionality):

```html
<!-- In navbar -->
<button onclick="showSection('home')">Home</button>
<button onclick="showSection('menu')">Menu</button>
<!-- Existing sections are: home, menu, address, gallery, booking, whatsapp -->
```

### Add New Section (Advanced)

1. Add button to navbar:
```html
<button onclick="showSection('newsection')">New Section</button>
```

2. Add section HTML:
```html
<section id="newsection">
    <h2>New Section Title</h2>
    <p>Your content here</p>
</section>
```

3. Add CSS styling (follow existing pattern):
```css
#newsection {
    background-color: var(--cream);
    padding: 40px 20px;
}
```

---

## 🔗 How to Keep Original Structure

Make changes **only** to:
- ✅ Text content (names, descriptions, menus)
- ✅ Color values (hex codes)
- ✅ Image URLs
- ✅ Phone/email/address
- ✅ Font selections

**Don't modify:**
- ❌ HTML structure/tags
- ❌ Class names
- ❌ JavaScript function names
- ❌ CSS selectors (unless you know CSS)

---

## ✅ Customization Checklist

Before launching:
- [ ] Updated café name
- [ ] Updated contact information
- [ ] Changed color scheme
- [ ] Replaced hero image
- [ ] Updated gallery photos
- [ ] Checked menu items and prices
- [ ] Updated address on map
- [ ] Verified all links work
- [ ] Tested on mobile device
- [ ] Checked all images display

---

## 🎨 Color Palette Inspiration

### Warm & Cozy (Traditional)
```css
--brown: #8B4513;
--cream: #FFFBF0;
--beige: #D2B48C;
--green: #556B2F;
--orange: #CD853F;
```

### Modern & Clean
```css
--brown: #424242;
--cream: #FAFAFA;
--beige: #E8E8E8;
--green: #558B4D;
--orange: #FF8C42;
```

### Bold & Vibrant
```css
--brown: #6B4423;
--cream: #FFF9E6;
--beige: #FFB347;
--green: #2D4E40;
--orange: #FF6B35;
```

---

## 📱 Mobile-First Tips

- Keep text short on mobile
- Test on actual mobile device
- Use larger font sizes (already optimized)
- Keep buttons large and clickable
- Images should compress well

---

## 🆘 Need Help?

- Check the main README.md
- Review the QUICK_START.md
- Look at your browser's Developer Tools (F12)
- Test changes in different browsers
- Use HTML color picker tools

---

**Your café website is now fully customizable! Make it uniquely yours! 🎨☕**
