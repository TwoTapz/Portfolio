# Personal Portfolio Website

A modern, responsive portfolio website with a beautiful bluish/purpleish theme. This template is based on a split-layout design with smooth animations and interactive elements.

## Features

- **Modern Design**: Clean split-layout with gradient backgrounds
- **Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Interactive**: Smooth scrolling navigation and hover effects
- **Sections**: About, Projects, Achievements, Campus Involvement, and Contact
- **Customizable**: Easy to modify colors, content, and styling

## Color Theme

The website uses a beautiful bluish/purpleish color scheme:
- Primary Blue: `#667eea`
- Secondary Purple: `#764ba2`
- Light Background: `#f7fafc`
- Dark Text: `#2d3748`

## File Structure

```
Portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and responsive design
├── script.js           # JavaScript functionality
└── README.md           # This file
```

## Customization Guide

### 1. Personal Information

Edit `index.html` to update your personal information:

```html
<!-- Update your name -->
<div class="logo">YOUR NAME</div>
<h1 class="headline">Hello, my name is [Your Name]</h1>

<!-- Update your role -->
<div class="role">SOFTWARE ENGINEER</div>

<!-- Update your description -->
<p class="description">
    Your personal description here...
</p>
```

### 2. Profile Image

Replace the placeholder image in the right section:

```html
<div class="profile-image">
    <img src="path/to/your/image.jpg" alt="Your Name" />
</div>
```

### 3. Projects Section

Add your projects in the projects section:

```html
<div class="project-card">
    <h3>Your Project Name</h3>
    <p>Description of your project, technologies used, and outcomes.</p>
    <a href="project-link" target="_blank">View Project</a>
</div>
```

### 4. Achievements Section

Add your achievements:

```html
<div class="achievement-item">
    <h3>Achievement Title</h3>
    <p>Description of your achievement and when it was earned.</p>
</div>
```

### 5. Campus Involvement Section

Add your campus activities:

```html
<div class="campus-item">
    <h3>Organization Name</h3>
    <p>Your role, responsibilities, and impact in this organization.</p>
</div>
```

### 6. Contact Information

Update your contact details:

```html
<div class="contact-info">
    <p>Email: your.email@example.com</p>
    <p>LinkedIn: <a href="https://linkedin.com/in/yourprofile">linkedin.com/in/yourprofile</a></p>
    <p>GitHub: <a href="https://github.com/yourusername">github.com/yourusername</a></p>
</div>
```

### 7. LinkedIn Button

Update the LinkedIn button URL in `script.js`:

```javascript
if (linkedinBtn) {
    linkedinBtn.addEventListener('click', function() {
        window.open('https://linkedin.com/in/yourprofile', '_blank');
    });
}
```

## Color Customization

To change the color theme, edit the CSS variables in `styles.css`:

```css
/* Primary colors */
.btn-primary {
    background: linear-gradient(135deg, #your-blue 0%, #your-purple 100%);
}

.right-section {
    background: linear-gradient(135deg, #your-blue 0%, #your-purple 100%);
}

/* Text colors */
.role {
    color: #your-accent-color;
}
```

## Getting Started

1. **Download/Clone** the files to your local machine
2. **Customize** the content in `index.html` with your information
3. **Add** your profile image
4. **Update** contact information and social links
5. **Test** the website locally by opening `index.html` in a browser
6. **Deploy** to your preferred hosting service (GitHub Pages, Netlify, Vercel, etc.)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Technologies Used

- HTML5
- CSS3 (with Flexbox and Grid)
- Vanilla JavaScript
- Google Fonts (Inter & Playfair Display)

## License

This template is free to use for personal and commercial projects.

## Support

If you need help customizing this template, feel free to modify the code according to your needs. The code is well-commented and structured for easy customization.

---

**Happy coding! 🚀** 