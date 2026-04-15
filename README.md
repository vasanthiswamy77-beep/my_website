# Personal Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript. Perfect for showcasing your projects, skills, experience, and blog posts!

## 📁 Project Structure

```
portfolio/
├── index.html          # Main portfolio page
├── css/
│   └── styles.css      # Complete styling
├── js/
│   └── script.js       # Interactive features
├── blog/
│   ├── post-1.html     # Sample blog post 1
│   └── post-2.html     # Sample blog post 2
└── README.md           # This file
```

## ✨ Features

- **Responsive Design** - Works perfectly on desktop, tablet, and mobile
- **Modern UI** - Beautiful gradients, smooth animations, and clean layout
- **Hero Section** - Eye-catching introduction with call-to-action buttons
- **About Section** - Tell your story with stats and description
- **Skills Section** - Showcase your technical skills organized by category
- **Experience Section** - Timeline of your professional experience
- **Projects Section** - Display your best work with descriptions and links
- **Blog Section** - Share your knowledge with detailed blog posts
- **Contact Section** - Multiple ways for visitors to reach you
- **Smooth Animations** - Engaging transitions and parallax effects
- **Fast Loading** - Optimized CSS and minimal JavaScript

## 🎨 Customization Guide

### 1. **Personal Information**
Edit `index.html` and replace:
- `Your Name` - Your actual name
- `your.email@example.com` - Your email address
- `+1 (234) 567-890` - Your phone number
- `Your City, Your Country` - Your location

### 2. **About Section**
Update the about text and statistics:
```html
<p>Update your bio here...</p>
```

Modify the stats numbers:
```html
<h3>5+</h3>  <!-- Change these numbers -->
```

### 3. **Skills**
Add or modify skill categories and skills in the skills section. Each category has:
```html
<div class="skill-category">
    <h3>Your Skill Area</h3>
    <ul>
        <li>Skill 1</li>
        <li>Skill 2</li>
    </ul>
</div>
```

### 4. **Experience**
Update your work experience in the timeline:
```html
<div class="timeline-item">
    <div class="timeline-dot"></div>
    <div class="timeline-content">
        <h3>Your Job Title</h3>
        <p class="company">Company Name | Year - Year</p>
        <p>Description of your responsibilities...</p>
    </div>
</div>
```

### 5. **Projects**
Replace project information:
- Update project titles and descriptions
- Add your GitHub links and live demo URLs
- Modify project tags based on technologies used
- Change the gradient colors if desired

```html
<a href="your-github-link" target="_blank">Code</a>
<a href="your-live-demo-link" target="_blank">Live</a>
```

### 6. **Blog Posts**
- **Create new posts**: Copy `blog/post-1.html` and create `post-2.html`, `post-3.html`, etc.
- **Add blog entries**: Update the blog section in `index.html` with new blog cards
- **Link properly**: Ensure the `href` in blog cards points to the correct post file

### 7. **Social Links**
Update your social media profiles:
```html
<a href="https://github.com/yourusername" target="_blank">
    <i class="fab fa-github"></i>
</a>
```

Supported icons (via Font Awesome):
- `fa-github` - GitHub
- `fa-linkedin` - LinkedIn
- `fa-twitter` - Twitter
- `fa-instagram` - Instagram

### 8. **Colors & Styling**
The portfolio uses CSS variables for easy theming. Edit `css/styles.css`:

```css
:root {
    --primary-color: #667eea;      /* Main color */
    --secondary-color: #764ba2;    /* Secondary color */
    --accent-color: #f093fb;       /* Accent color */
    --text-dark: #1a1a1a;
    --text-light: #666;
    --bg-light: #f8f9fa;
}
```

Change these values to customize your portfolio's color scheme.

## 🚀 How to Use

1. **Open in Browser**: Simply double-click `index.html` to open it in your default browser
2. **Live Server** (Better): If you have VS Code:
   - Install "Live Server" extension
   - Right-click `index.html` → "Open with Live Server"
   - Your portfolio will open and auto-reload on changes

3. **Deploy Online**:
   - Upload to GitHub Pages (free)
   - Use Netlify (free)
   - Use Vercel (free)
   - Or any web hosting service

## 📝 Content Tips

- **Keep it concise** - Use clear, brief descriptions
- **Use action verbs** - In project and experience descriptions
- **Show your personality** - Let your unique voice shine through
- **Update regularly** - Keep your portfolio current with recent work
- **Include live demos** - Link to live projects when possible
- **Add visuals** - Consider adding screenshots for projects

## 🔧 Advanced Customization

### Add Contact Form Backend
Currently, the contact form shows an alert. To actually send emails:
1. Use Formspree (https://formspree.io) - Easy setup
2. Or connect to your own backend API

### Add More Sections
Follow the same structure and add new sections:
```html
<section id="section-name" class="section-class">
    <div class="container">
        <!-- Your content -->
    </div>
</section>
```

### Mobile Menu
The mobile menu is already implemented! It automatically appears on small screens.

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📦 Dependencies

This portfolio uses:
- **Font Awesome Icons** - Via CDN (no installation needed)
- **Native CSS & JavaScript** - No frameworks required!

## 🎓 Learning Resources

If you want to deepen your understanding of the code:
- [HTML Basics](https://developer.mozilla.org/en-US/docs/Learn/HTML)
- [CSS Guide](https://developer.mozilla.org/en-US/docs/Learn/CSS)
- [JavaScript Tutorials](https://developer.mozilla.org/en-US/docs/Learn/JavaScript)
- [Font Awesome Icons](https://fontawesome.com/icons)

## 📞 Need Help?

- Check the comments in the code
- Review the structure of existing sections
- Copy and modify existing patterns
- Test changes in your browser (F12 for DevTools)

## 🎯 Next Steps

1. ✏️ Fill in all your personal information
2. 🎨 Customize the colors to match your brand
3. 📸 Add project details and links
4. 📝 Write your first blog post
5. 🚀 Deploy your portfolio online
6. 📢 Share it with the world!

## 📄 License

Feel free to use this portfolio template for your personal use. Enjoy! 🎉

---

**Created with ❤️ for developers who want to showcase their work.**
