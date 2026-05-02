# ⚡ Quick Start Guide

Get your website running in 5 minutes!

---

## 🚀 Step 1: Open the Website Locally (1 minute)

### On Windows:

**Option A - Drag and Drop (Easiest)**
1. Drag `index.html` onto your browser window
2. Done! Website is running ✅

**Option B - Using Python** (Recommended)
```powershell
cd professional-agency-website
python -m http.server 8000
# Open browser → http://localhost:8000
```

**Option C - Using Node.js**
```bash
cd professional-agency-website
npx http-server
# Open browser → shown in terminal
```

### On Mac/Linux:

```bash
cd professional-agency-website
python3 -m http.server 8000
# Open browser → http://localhost:8000
```

---

## 🎨 Step 2: Customize Your Content (2 minutes)

### Edit Company Info

Open `index.html` in a text editor and find:

1. **Logo/Brand Name** (Line ~23)
```html
<span class="logo-text">Elevate</span>  <!-- Change "Elevate" to your name -->
```

2. **Hero Headline** (Line ~98)
```html
<h1 class="hero-title">We Transform Your<span class="gradient-text"> Vision</span><br>Into Digital Reality</h1>
<!-- Change this to your headline -->
```

3. **Services** (Around line ~200)
```html
<h3>UI/UX Design</h3>
<p>Beautiful, intuitive interfaces...</p>
<!-- Update service names and descriptions -->
```

4. **Contact Info** (Around line ~320)
```html
<p>hello@elevate.com</p>      <!-- Change email -->
<p>San Francisco, CA</p>      <!-- Change location -->
<p>+1 (555) 123-4567</p>      <!-- Change phone -->
```

---

## 🌈 Step 3: Change Colors (Optional - 1 minute)

Open `css/styles.css` and find the color variables (top of file):

```css
:root {
    --primary-color: #6366f1;      /* Purple - Change this */
    --secondary-color: #ec4899;    /* Pink - Change this */
    --accent-color: #14b8a6;       /* Teal - Change this */
}
```

**Popular Color Combinations:**

Blue Professional:
```css
--primary-color: #3b82f6;      /* Blue */
--secondary-color: #1e40af;    /* Dark Blue */
--accent-color: #0ea5e9;       /* Light Blue */
```

Orange Creative:
```css
--primary-color: #f97316;      /* Orange */
--secondary-color: #ea580c;    /* Dark Orange */
--accent-color: #fb923c;       /* Light Orange */
```

Green Tech:
```css
--primary-color: #10b981;      /* Green */
--secondary-color: #059669;    /* Dark Green */
--accent-color: #34d399;       /* Light Green */
```

---

## 📱 Step 4: Test on Mobile (Optional)

1. Press `F12` on keyboard (open DevTools)
2. Click the mobile device icon (top left)
3. Select different devices to test
4. Check responsiveness

---

## 🌐 Step 5: Deploy to Web (1 minute)

### Option A: Netlify (Super Easy)

1. Go to [netlify.com](https://netlify.com)
2. Drag your `professional-agency-website` folder onto the page
3. ✅ Done! Your site is live!

### Option B: Vercel (Also Easy)

1. Push to GitHub:
```bash
git init
git add .
git commit -m "My agency website"
git remote add origin https://github.com/YOUR_USERNAME/my-website.git
git push -u origin main
```

2. Go to [vercel.com](https://vercel.com)
3. Import your GitHub repository
4. Click Deploy
5. ✅ Your site is live!

### Option C: GitHub Pages (Free)

1. Push to GitHub (see steps above)
2. Go to repository settings
3. Scroll to "GitHub Pages"
4. Select "main" branch
5. ✅ Live at `github.com/YOUR_USERNAME/my-website`

---

## 🎯 Common Customizations

### Change Hero Background

In `css/styles.css`, find `.hero`:
```css
.hero {
    background: linear-gradient(135deg, rgba(243, 244, 246, 1) 0%, rgba(248, 250, 252, 1) 100%);
}
```

### Add Your Image

Replace any placeholder with your image:
```html
<img src="assets/images/your-image.png" alt="Description">
```

### Change Button Text

Find and replace:
```html
<button class="btn btn-primary">Get a Quote</button>
<!-- Change "Get a Quote" to your text -->
```

### Add More Service Cards

Copy this template and paste in services section:
```html
<div class="service-card">
    <div class="service-icon">🎯</div>
    <h3>Your Service Name</h3>
    <p>Your service description here</p>
    <a href="#" class="service-link">Learn More →</a>
</div>
```

---

## ✅ Final Checklist

- [ ] Website opens in browser
- [ ] Color scheme looks good
- [ ] Contact form works (try submitting test message)
- [ ] Dark mode toggle works (click moon icon)
- [ ] Navigation links scroll smoothly
- [ ] Looks good on mobile (press F12)
- [ ] Site is deployed online

---

## 🆘 Troubleshooting

### Website won't load
- Make sure you're in the right folder
- Try a different browser
- Check the file path is correct

### Changes not showing
- Press Ctrl+Shift+Del (clear cache)
- Try Ctrl+F5 (hard refresh)
- Try opening in private/incognito window

### Form not working
- Check browser console (F12)
- Make sure all fields have `id` attributes
- Form currently logs to console - it's working!

---

## 📚 Next Steps

1. **Customize everything** - Make it your own
2. **Add real images** - Replace placeholders
3. **Write your content** - Update all text
4. **Add a domain** - Point your domain to hosted site
5. **Setup analytics** - Track visitors

---

## 💡 Pro Tips

✨ **Use VS Code** - Free, great editor
- Download from [code.visualstudio.com](https://code.visualstudio.com)
- Open the project folder
- Edit files easily

✨ **Keyboard Shortcuts**
- Ctrl+S = Save
- Ctrl+Z = Undo
- Ctrl+F = Find & Replace
- Ctrl+/ = Comment code

✨ **Need more help?**
- Check README.md for full documentation
- Check FEATURES.md for customization guide
- Check DEPLOYMENT_GUIDE.md for deployment help

---

## 🎉 You're Done!

Your professional website is ready to impress clients!

**Next:** Start customizing it to match your brand.

---

**Questions?** Most solutions are in the documentation files included in the project.

Good luck! 🚀
