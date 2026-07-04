# Data Science Portfolio 🚀

A modern, responsive personal portfolio website designed for data scientists to showcase their projects, skills, and experience.

![Portfolio Preview](https://via.placeholder.com/1200x600/667eea/ffffff?text=Data+Science+Portfolio)

## ✨ Features

- **Responsive Design** - Works perfectly on desktop, tablet, and mobile devices
- **Modern UI/UX** - Clean, professional design with smooth animations
- **Interactive Elements** - Animated skill bars, scroll effects, and dynamic navigation
- **Project Showcase** - Grid layout to display your data science projects
- **Contact Form** - Functional contact form with validation
- **Social Links** - Easy integration with GitHub, LinkedIn, Kaggle, and email
- **SEO Optimized** - Meta tags and semantic HTML for better search visibility

## 🎨 Sections

1. **Hero/Home** - Eye-catching introduction with your name and role
2. **About** - Professional bio and key statistics
3. **Skills** - Visual representation of your technical skills with progress bars
4. **Projects** - Showcase of 6 data science projects with descriptions
5. **Contact** - Contact form and links to reach you
6. **Footer** - Social media links and copyright

## 🛠️ Technologies Used

- HTML5
- CSS3 (with CSS Variables and Flexbox/Grid)
- Vanilla JavaScript (ES6+)
- Font Awesome Icons

## 📁 Project Structure

```
DS Portfolio/
├── index.html          # Main HTML file
├── styles.css          # All CSS styling
├── script.js           # JavaScript functionality
├── assets/
│   ├── images/         # Portfolio images
│   │   ├── profile.jpg
│   │   ├── project1-6.jpg
│   │   └── README.md
│   ├── resume.pdf      # Your resume (add this)
│   └── README.md
└── README.md           # This file
```

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A text editor (VS Code, Sublime Text, etc.)
- Basic knowledge of HTML, CSS, and JavaScript

### Installation

1. **Clone or download this repository**
   ```bash
   cd "d:\project5\DS Porfolio"
   ```

2. **Customize the content** (see Customization section below)

3. **Add your images**
   - Add your profile photo to `assets/images/profile.jpg`
   - Add project images to `assets/images/project1.jpg` through `project6.jpg`
   - Add your resume PDF to `assets/resume.pdf`

4. **Open in browser**
   - Simply double-click `index.html` or
   - Use a local server (recommended):
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Node.js (if you have http-server installed)
     npx http-server
     ```
   - Navigate to `http://localhost:8000`

## 🎨 Customization Guide

### 1. Personal Information

**Edit `index.html`:**

- **Line 32-34**: Update your name
  ```html
  <span class="name">Your Name</span>
  ```

- **Line 35**: Update your title/role
  ```html
  <p class="hero-subtitle">Data Scientist | Machine Learning Engineer</p>
  ```

- **Lines 44-55**: Update social media links
  ```html
  <a href="https://github.com/YOUR_USERNAME" target="_blank">
  <a href="https://linkedin.com/in/YOUR_USERNAME" target="_blank">
  ```

### 2. About Section

**Edit `index.html` (Lines 78-114):**

- Update the bio paragraphs with your story
- Modify statistics (years of experience, projects completed, etc.)
- Update location and contact details

### 3. Skills

**Edit `index.html` (Lines 118-274):**

- Modify skill names and percentages
- Add or remove skill categories
- Adjust progress bar widths:
  ```html
  <div class="skill-progress" style="width: 95%"></div>
  ```

### 4. Projects

**Edit `index.html` (Lines 278-450):**

For each project, update:
- Project title
- Description
- Technologies/tags
- GitHub and demo links
- Project image

Example:
```html
<div class="project-card">
    <div class="project-image">
        <img src="assets/images/project1.jpg" alt="Your Project Name">
        <div class="project-overlay">
            <a href="https://github.com/yourusername/project" class="project-link">
                <i class="fab fa-github"></i>
            </a>
        </div>
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Project description...</p>
        <div class="project-tags">
            <span class="tag">Python</span>
            <span class="tag">ML</span>
        </div>
    </div>
</div>
```

### 5. Contact Information

**Edit `index.html` (Lines 454-520):**

- Update email addresses
- Update location
- Update social media links

### 6. Color Scheme

**Edit `styles.css` (Lines 2-11):**

```css
:root {
    --primary-color: #2563eb;      /* Main brand color */
    --secondary-color: #10b981;    /* Accent color */
    --dark-bg: #0f172a;            /* Dark backgrounds */
    --light-bg: #f8fafc;           /* Light backgrounds */
    /* ... */
}
```

### 7. Fonts

Currently using Inter font (from system). To use Google Fonts:

Add to `<head>` in `index.html`:
```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
```

Update in `styles.css`:
```css
body {
    font-family: 'Poppins', sans-serif;
}
```

## 📱 Responsive Design

The portfolio is fully responsive with breakpoints at:
- **Desktop**: > 768px
- **Tablet**: 768px
- **Mobile**: < 480px

## 🔧 Advanced Customization

### Adding New Sections

1. Add HTML section in `index.html`:
   ```html
   <section id="newsection" class="newsection">
       <div class="container">
           <h2 class="section-title">New Section</h2>
           <!-- Your content -->
       </div>
   </section>
   ```

2. Add navigation link:
   ```html
   <li><a href="#newsection" class="nav-link">New Section</a></li>
   ```

3. Add styles in `styles.css`:
   ```css
   .newsection {
       padding: 100px 20px;
       background-color: var(--light-bg);
   }
   ```

### Integrating Contact Form Backend

The contact form currently shows a success message. To make it functional:

**Option 1: FormSpree**
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

**Option 2: Netlify Forms** (if hosting on Netlify)
```html
<form name="contact" method="POST" data-netlify="true">
```

**Option 3: Custom Backend**
Modify `script.js` to send data to your API endpoint.

## 🌐 Deployment

### GitHub Pages (Free)

1. Create a GitHub repository
2. Push your code:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/USERNAME/REPO.git
   git push -u origin main
   ```
3. Go to Settings → Pages
4. Select main branch
5. Your site will be at `https://USERNAME.github.io/REPO`

### Netlify (Free)

1. Create account at [netlify.com](https://netlify.com)
2. Drag and drop your project folder
3. Done! You'll get a URL like `yourname.netlify.app`

### Vercel (Free)

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in your project folder
3. Follow the prompts

## 📊 Adding Analytics

### Google Analytics

Add before `</head>` in `index.html`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

## 🐛 Troubleshooting

### Images Not Loading
- Check file paths are correct
- Ensure images are in `assets/images/` folder
- Verify image file extensions match HTML references

### Animations Not Working
- Make sure `script.js` is loading correctly
- Check browser console for JavaScript errors (F12)
- Ensure you're viewing over HTTP (not file://)

### Mobile Menu Not Opening
- Verify JavaScript is enabled
- Check that nav IDs match between HTML and JS
- Clear browser cache

## 📝 To-Do Checklist

Before launching your portfolio:

- [ ] Replace "Your Name" with your actual name
- [ ] Update all social media links
- [ ] Add your profile photo
- [ ] Add project images (or use placeholders)
- [ ] Update project descriptions and links
- [ ] Modify skills and percentages
- [ ] Update about section with your bio
- [ ] Add your resume PDF
- [ ] Update contact information
- [ ] Test on mobile devices
- [ ] Test all links
- [ ] Add Google Analytics (optional)
- [ ] Deploy to hosting platform

## 🤝 Contributing

This is a personal portfolio template. Feel free to fork and customize it for your own use!

## 📄 License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).

## 💡 Tips for Success

1. **Keep it Updated** - Regularly add new projects and skills
2. **Quality Over Quantity** - Showcase your best 5-6 projects
3. **Tell a Story** - In your about section, explain your journey
4. **Make it Personal** - Add your unique personality and style
5. **Test Everything** - Check all links and forms before sharing
6. **Get Feedback** - Ask peers to review your portfolio
7. **SEO Matters** - Use descriptive titles and meta tags

## 📧 Support

If you have questions or need help customizing your portfolio, feel free to reach out!

---

**Made with ❤️ for Data Scientists**

*Good luck with your data science journey!* 🎓📊🤖
#   M y - P o r t f o l i o  
 