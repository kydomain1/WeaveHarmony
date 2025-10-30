# WeaveHarmony - Quick Start Guide

## 🚀 Getting Started

Your WeaveHarmony static blog website is ready to use! Simply open `index.html` in any modern web browser to view the site.

## 📂 File Structure

```
WeaveHarmony/
├── index.html              # Main homepage (start here!)
├── about.html              # About page
├── contact.html            # Contact form page
├── privacy.html            # Privacy Policy page
├── README.md               # Full documentation
├── QUICKSTART.md          # This file
│
├── articles/              # Blog articles (6 total)
│   ├── sustainable-fashion-guide.html
│   ├── natural-skincare-routine.html
│   ├── minimalist-home-essentials.html
│   ├── boutique-hotels-2025.html
│   ├── smart-insurance-planning.html
│   └── specialty-coffee-guide.html
│
├── css/
│   └── style.css          # All styling (minimalist design)
│
└── js/
    └── main.js            # Interactive features
```

## ✨ Features You Can Use Right Away

### 🔍 Search
Type in the search bar on the homepage to filter articles in real-time.

### 🏷️ Category Filter
Click any of the 6 category cards to filter articles by:
- Fashion & Accessories
- Health & Beauty
- Home & Garden
- Travel & Accommodation
- Finance & Insurance
- Food & Beverage

### 📱 Mobile Responsive
The site automatically adapts to mobile devices. Try resizing your browser window!

### 🎨 Smooth Animations
Scroll down the page to see subtle fade-in effects on article cards.

## 📝 All 6 Articles

1. **Sustainable Fashion Guide** (Aug 2025) - Fashion & Accessories
2. **Natural Skincare Routine** (Jun 2025) - Health & Beauty
3. **Minimalist Home Essentials** (May 2025) - Home & Garden
4. **Boutique Hotels 2025** (Mar 2025) - Travel & Accommodation
5. **Smart Insurance Planning** (Feb 2025) - Finance & Insurance
6. **Specialty Coffee Guide** (Jan 2025) - Food & Beverage

Each article includes:
- Medium-length content (5-8 min read)
- High-quality images from Unsplash (3-5 per article)
- Product/service recommendations
- Detailed descriptions

## 🎨 Design Highlights

The site follows minimalist design principles:
- **Clean & Simple**: Lots of white space, minimal colors
- **Typography**: Inter font family for clarity
- **Colors**: Black (#000), Gray (#666), White (#FFF)
- **Layout**: Grid-based, spacious, breathable
- **No Clutter**: Only essential elements

## 🌐 Viewing Options

### Option 1: Direct Browser Open
1. Navigate to `D:\WeaveHarmony\`
2. Double-click `index.html`
3. Your default browser will open the site

### Option 2: Local Server (Recommended for Best Experience)
If you have Python installed:

```bash
# Navigate to the folder
cd D:\WeaveHarmony

# Python 3
python -m http.server 8000

# Then open: http://localhost:8000
```

Or if you have Node.js with `http-server`:
```bash
npx http-server -p 8000
```

### Option 3: Live Server (VS Code)
1. Open the folder in VS Code
2. Install "Live Server" extension
3. Right-click `index.html` → "Open with Live Server"

## 🔧 Customization Tips

### Change Colors
Edit `css/style.css` - look for the `:root` section at the top:
```css
:root {
    --primary-color: #000000;
    --secondary-color: #666666;
    --background-color: #FFFFFF;
    /* etc. */
}
```

### Add Your Logo
Replace "WeaveHarmony" text in the header with an image:
```html
<div class="logo">
    <a href="index.html">
        <img src="your-logo.png" alt="Your Logo">
    </a>
</div>
```

### Update Social Links
In the footer of any page, update the `href` attributes:
```html
<a href="https://twitter.com/yourhandle" target="_blank">
```

## 📧 Contact Form

The contact form currently shows an alert on submit. To make it functional:
1. Use a service like Formspree, Netlify Forms, or EmailJS
2. Update the form action in `contact.html`
3. Or add backend code to handle form submissions

## 🌍 Deployment Options

### GitHub Pages (Free)
1. Create a GitHub repository
2. Upload all files
3. Enable GitHub Pages in repository settings
4. Your site will be live at `username.github.io/repository-name`

### Netlify (Free)
1. Sign up at netlify.com
2. Drag and drop the `WeaveHarmony` folder
3. Your site goes live instantly with a custom URL

### Vercel (Free)
1. Sign up at vercel.com
2. Import your project
3. Deploy with one click

## 💡 Tips

- **Images**: All images use Unsplash CDN - they're free and high-quality
- **Performance**: The site is optimized with lazy loading for images
- **SEO**: All pages have proper meta tags and semantic HTML
- **Accessibility**: Proper ARIA labels and semantic structure

## 🐛 Troubleshooting

**Problem**: Images not loading
- **Solution**: Check your internet connection (images load from Unsplash)

**Problem**: Styles not applying
- **Solution**: Make sure `css/style.css` is in the correct folder

**Problem**: Search/filter not working
- **Solution**: Make sure `js/main.js` is in the correct folder

**Problem**: Mobile menu not opening
- **Solution**: Check browser console for JavaScript errors

## 📞 Need Help?

- Check `README.md` for full documentation
- All code is well-commented
- The structure is simple and easy to understand

## 🎉 You're All Set!

Open `index.html` and enjoy your minimalist blog website. All 6 articles are ready to read with beautiful images and product recommendations.

---

**WeaveHarmony** - Curating thoughtful content for modern living.

