# Aasritha Thalamati - Portfolio Website

A modern, dark-themed personal portfolio website featuring interactive animations, smooth scrolling, and a professional tech-focused design.

## 🚀 Features

- **Dark Mode Design** with neon cyan and purple accents
- **Custom Cursor Trail** with glowing effects
- **Smooth Scroll Animations** and section transitions
- **Responsive Design** - works on all devices
- **Interactive Elements** - hover effects, tilt cards, floating animations
- **Contact Form** with validation and submission handling
- **Sticky Navigation** with active section highlighting
- **Mobile-Friendly** hamburger menu
- **Performance Optimized** with lazy loading and intersection observers

## 📁 File Structure

```
portfolio/
│
├── index.html          # Main HTML file
├── styles.css          # All styling and animations
├── script.js           # JavaScript functionality and interactions
└── README.md          # This file
```

## 🛠️ Setup Instructions

### Method 1: Simple Setup (No Server Required)

1. Create a new folder named `portfolio`
2. Create three files in this folder:
   - `index.html`
   - `styles.css`
   - `script.js`
3. Copy the provided code into each respective file
4. Double-click `index.html` to open in your browser

### Method 2: Using VS Code

1. Open VS Code
2. Create a new folder: `File > Open Folder > New Folder`
3. Create the three files mentioned above
4. Copy the code into each file
5. Right-click on `index.html` and select "Open with Live Server" (requires Live Server extension)

### Method 3: Using a Local Server

```bash
# If you have Python installed
cd portfolio
python -m http.server 8000

# Then open http://localhost:8000 in your browser
```

## 📝 Customization Guide

### Changing Colors

Edit the CSS variables in `styles.css`:

```css
:root {
    --cyan-primary: #00e5ff;      /* Main accent color */
    --purple-primary: #7c4dff;    /* Secondary accent */
    --bg-primary: #050509;        /* Background color */
}
```

### Adding Your Profile Picture

Replace the emoji in `index.html` at line ~52:

```html
<!-- Current -->
<div class="profile-emoji">👩‍💻</div>

<!-- Replace with image -->
<img src="your-photo.jpg" alt="Profile" style="width: 100%; height: 100%; object-fit: cover; border-radius: 50%;">
```

### Updating Projects

Edit the projects section in `index.html` (around line ~450). Each project follows this structure:

```html
<div class="project-card">
    <div class="project-image">
        <span class="project-emoji">🛍️</span>
    </div>
    <div class="project-content">
        <!-- Project details here -->
    </div>
</div>
```

### Adding Social Links

Update the contact section links in `index.html`:

```html
<a href="YOUR_LINKEDIN_URL" target="_blank">Your LinkedIn</a>
<a href="YOUR_GITHUB_URL" target="_blank">Your GitHub</a>
```

### Contact Form Integration

The contact form currently shows a demo submission. To connect it to a real backend:

**Option 1: Using Formspree**
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

**Option 2: Using EmailJS**
Update `script.js` to integrate EmailJS API.

**Option 3: Custom Backend**
Replace the setTimeout in `script.js` with your API call.

## 🎨 Color Schemes (Alternative Options)

### Blue Theme
```css
--cyan-primary: #3b82f6;
--purple-primary: #8b5cf6;
```

### Green Theme
```css
--cyan-primary: #10b981;
--purple-primary: #059669;
```

### Pink/Purple Theme
```css
--cyan-primary: #ec4899;
--purple-primary: #a855f7;
```

## 📱 Browser Compatibility

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Mobile browsers: ✅ Responsive design

## ⚡ Performance Tips

1. **Optimize Images**: Compress images before adding them
2. **Lazy Loading**: Already implemented for images with `data-src`
3. **Minify CSS/JS**: Use tools like cssnano and terser for production
4. **CDN**: Host on Netlify or Vercel for better performance

## 🚀 Deployment Options

### Netlify (Recommended)
1. Create account at netlify.com
2. Drag and drop your folder
3. Your site is live!

### Vercel
```bash
npm i -g vercel
vercel
```

### GitHub Pages
1. Create repository named `username.github.io`
2. Push your files
3. Access at `https://username.github.io`

### Alternative Hosts
- Render
- Firebase Hosting
- Cloudflare Pages
- AWS S3

## 🐛 Troubleshooting

### Animations not working
- Check browser console for errors
- Ensure JavaScript is enabled
- Clear browser cache

### Mobile menu not opening
- Verify hamburger event listener in `script.js`
- Check for JavaScript errors in console

### Cursor trail not showing
- Some browsers may block custom cursors
- Try in Chrome/Firefox for best experience

### Fonts not loading
- Ensure Google Fonts CDN link is present in HTML
- Check internet connection

## 📄 License

This portfolio template is free to use for personal projects. Feel free to customize it for your own portfolio!

## 🤝 Support

For issues or questions:
- Check the console for error messages
- Ensure all files are in the same directory
- Verify file names match exactly (case-sensitive)

## 🎯 Features Checklist

- [x] Responsive navigation with mobile menu
- [x] Smooth scroll to sections
- [x] Animated hero section
- [x] Skills showcase with tags
- [x] Services cards
- [x] Project portfolio
- [x] Experience timeline
- [x] Education section
- [x] Certifications grid
- [x] Contact form
- [x] Custom cursor trail
- [x] Scroll animations
- [x] Hover effects
- [x] Dark theme

## 💡 Tips for Customization

1. **Add New Sections**: Copy existing section structure and update content
2. **Change Animations**: Modify CSS keyframes in `styles.css`
3. **Update Timeline**: Add more experience items in the timeline section
4. **Add More Projects**: Duplicate project cards and update content
5. **Modify Layout**: Adjust grid columns in CSS for different layouts

## 🔧 Advanced Customization

### Adding a Blog Section
```html
<section id="blog" class="blog-section">
    <div class="container">
        <h2 class="section-title gradient-text">Blog</h2>
        <!-- Add blog posts here -->
    </div>
</section>
```

### Adding Testimonials
```html
<section id="testimonials" class="testimonials-section">
    <!-- Add testimonial cards -->
</section>
```

### Adding Stats Counter
Already styled! Just add to About section:
```html
<div class="stats">
    <div class="stat-item">
        <h3>50+</h3>
        <p>Projects Completed</p>
    </div>
</div>
```

## 📞 Contact Information

Update these in the contact section:
- **Email**: thalamatiaasritha@gmail.com
- **Phone**: +91 70109 00174
- **LinkedIn**: [Your Profile]
- **GitHub**: [Your Profile]

---

**Built with ❤️ for Aasritha Thalamati**

*Last Updated: 2025*