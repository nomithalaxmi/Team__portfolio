# TECHIES Team Portfolio

## 🎯 Overview
TECHIES is a professional team portfolio website showcasing 5 talented developers and designers. The website features a dark theme with professional color coding, interactive elements, and smooth navigation to each team member's personal portfolio.

## 👥 Team Members

1. **Joshika Gangavaram** (Blue) - Full Stack Developer
   - Portfolio: https://joshikagangavaram.github.io/portfolio-website/

2. **Nomitha Laxmi** (Purple) - UI/UX Designer
   - Portfolio: https://nomithalaxmi.github.io/portfolio/

3. **Sreeshanth Munupally** (Cyan) - Backend Developer
   - Portfolio: https://sreeshanthmunupally-lang.github.io/portfolio/

4. **Pujari Vishnu Charan** (Green) - Frontend Developer
   - Portfolio: https://pujarivishnucharan24-sudo.github.io/PORTFOLIO/

5. **B. S. N Jayannth** (Orange) - DevOps & Cloud Engineer
   - Portfolio: https://bsnjayannth.github.io/portfoliowebsite/

## 🎨 Features

### Design & Styling
- **Dark Theme**: Professional dark background with carefully chosen color palette
- **Color Coding**: Each team member has a unique color identifier
  - Blue (#00d4ff) - Full Stack Development
  - Purple (#a855f7) - Design & UX
  - Cyan (#06b6d4) - Backend Development
  - Green (#10b981) - Frontend Development
  - Orange (#f97316) - DevOps & Cloud

### Interactive Elements
- Smooth navigation bar with active link highlighting
- Floating animated cards in hero section
- Member cards with hover effects and smooth transitions
- Parallax scrolling effects
- Responsive design for all devices
- Mobile-friendly hamburger menu

### Sections
1. **Navigation Bar** - Fixed navigation with sticky positioning
2. **Hero Section** - Eye-catching introduction with CTA button
3. **Team Overview** - Three key highlights about the team
4. **Team Members** - Individual member cards with portfolio links
5. **Footer** - Quick links and social media connections

## 📁 File Structure
```
team-portfolio/
├── index.html       # Main HTML file
├── styles.css       # Complete styling with dark theme
├── script.js        # Interactive JavaScript functionality
└── README.md        # Documentation
```

## 🚀 How to Use

### Option 1: Local Development
1. Download or clone the repository
2. Open `index.html` in your web browser
3. The website will load with all interactive features enabled

### Option 2: Deploy on GitHub Pages
1. Create a GitHub repository named `team-portfolio`
2. Push the three files (index.html, styles.css, script.js) to the repository
3. Go to repository Settings → Pages
4. Select "Deploy from a branch" and choose `main` branch
5. Your portfolio will be live at: `https://yourusername.github.io/team-portfolio`

### Option 3: Deploy on Other Hosting
- The website requires no backend or dependencies
- Simply upload the three files to any static hosting service (Netlify, Vercel, etc.)

## 🎯 Key Features in Detail

### Navigation
- Smooth scrolling to different sections
- Active link highlighting based on scroll position
- Mobile hamburger menu for small screens

### Hero Section
- Large, eye-catching title with gradient effect
- Animated floating cards
- Call-to-action button with hover effects
- Twinkling stars background animation

### Member Cards
- Color-coded cards for easy identification
- Hover effects with elevation animation
- Member role and professional bio
- Direct links to personal portfolios
- Smooth animations on page load

### Responsive Design
- Mobile-first approach
- Adapts to all screen sizes (desktop, tablet, mobile)
- Touch-friendly navigation and links

## 💻 Browser Support
- Chrome/Chromium (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🎨 Customization Guide

### Change Team Member Information
Edit the member cards in `index.html`:
```html
<div class="member-card member-1">
    <div class="member-header">
        <div class="member-icon">
            <i class="fas fa-user-circle"></i>
        </div>
        <div class="color-bar bar-blue"></div>
    </div>
    <div class="member-content">
        <h3>Name</h3>
        <p class="role">Role</p>
        <p class="bio">Description</p>
        <a href="PORTFOLIO_URL" target="_blank" class="member-link">
            <i class="fas fa-arrow-right"></i> View Portfolio
        </a>
    </div>
</div>
```

### Change Color Scheme
Modify CSS variables in `styles.css`:
```css
:root {
    --primary-blue: #00d4ff;
    --primary-purple: #a855f7;
    --primary-cyan: #06b6d4;
    --primary-green: #10b981;
    --primary-orange: #f97316;
}
```

### Modify Dark Theme
Adjust background colors in CSS variables:
```css
--dark-bg: #0f0f1e;
--darker-bg: #0a0a14;
--card-bg: #1a1a2e;
```

## 📝 Credits
- Icons by Font Awesome
- Dark theme design for professional appeal
- Responsive framework built from scratch
- Color-coded member identification system

## 📧 Contact & Support
For any updates or changes needed to the team portfolio, contact any team member through their personal portfolios linked in the website.

## 📄 License
This team portfolio website is created for the TECHIES team and is available for team use.

---

**Last Updated**: May 26, 2026  
**Website Version**: 1.0  
**Status**: Live & Interactive ✨
