# PCServices4Stack - IT Services Website

A dynamic, responsive website for IT services in Bucharest, Romania. This project showcases professional IT solutions including web development, cloud solutions, cybersecurity, and more.

## Features

### 🎯 Core Sections
- **Navigation Bar** - Sticky navigation with mobile hamburger menu
- **Hero Section** - Eye-catching landing area with call-to-action
- **Services** - Showcase of 6 main IT services
- **About** - Company information with statistics
- **Portfolio** - Recent projects showcase
- **Contact** - Contact form and information
- **Footer** - Social links and copyright

### 📱 Responsive Design
- Mobile-first approach
- Fully responsive on all devices (desktop, tablet, mobile)
- Hamburger menu for mobile navigation
- Optimized touch interactions

### ✨ Interactive Features
- Smooth scrolling navigation
- Fade-in animations for service cards
- Hover effects on interactive elements
- Contact form validation
- Active navigation link highlighting
- Counter animations for statistics
- Intersection Observer for performance

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS Grid and Flexbox
- **JavaScript (Vanilla)** - No dependencies, pure JavaScript
- **Font Awesome** - Icon library

## File Structure

```
.
├── index.html      # Main HTML file
├── styles.css      # CSS stylesheets
├── script.js       # JavaScript functionality
└── README.md       # This file
```

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools or dependencies required

### Installation

1. Clone the repository:
```bash
git clone https://github.com/pcservices4-stack/it.git
cd it
```

2. Open `index.html` in your browser:
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Or simply double-click index.html
```

3. Visit `http://localhost:8000` in your browser

## Usage

### Customization

Edit the following files to customize the website:

**HTML (index.html)**
- Update company information
- Add/remove service cards
- Modify portfolio projects
- Update contact information

**CSS (styles.css)**
- Modify color scheme (`:root` variables)
- Adjust typography
- Customize layout and spacing
- Update responsive breakpoints

**JavaScript (script.js)**
- Enhance form validation
- Add backend integration for form submission
- Add more interactive features
- Integrate analytics

## Color Scheme

- **Primary Color**: `#0066cc` (Blue)
- **Secondary Color**: `#00cc99` (Teal)
- **Dark Color**: `#1a1a1a` (Nearly Black)
- **Light Color**: `#f4f4f4` (Light Gray)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Optimized with Intersection Observer for animations
- Minimal CSS and JavaScript
- No external dependencies
- Fast loading times
- SEO-friendly structure

## Features Implementation Details

### Contact Form
- Client-side validation
- Email format checking
- Success message feedback
- Form reset after submission

Note: Currently demonstrates form handling. To make it fully functional, integrate with a backend service (e.g., EmailJS, Formspree, or your own API).

### Navigation
- Smooth scrolling to sections
- Active link highlighting while scrolling
- Mobile-responsive hamburger menu
- Auto-close menu on link click

### Animations
- Service cards fade in on scroll
- Portfolio items scale on hover
- Smooth transitions throughout
- Counter animation for statistics

## Deployment

### GitHub Pages
```bash
# Push to GitHub and enable Pages in settings
# Site will be available at: https://pcservices4-stack.github.io/it/
```

### Other Hosting
- Upload all files to your web hosting service
- Ensure `.htaccess` (if using Apache) allows HTML files
- Test all features after deployment

## Contact Form Backend Integration

To make the contact form fully functional, integrate with services like:

1. **EmailJS** - Email directly from JavaScript
2. **Formspree** - Simple form backend
3. **Firebase** - Full backend solution
4. **Your own API** - Custom backend

Example with Formspree (simple approach):
```javascript
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <!-- form fields -->
</form>
```

## SEO Optimization

The website includes:
- Semantic HTML structure
- Meta descriptions
- Proper heading hierarchy
- Mobile-friendly design
- Fast loading times
- Social media links

## Future Enhancements

- [ ] Blog section
- [ ] Client testimonials
- [ ] Live chat support
- [ ] Service request system
- [ ] Multi-language support
- [ ] Dark mode theme
- [ ] Advanced animations
- [ ] CRM integration

## License

This project is open source and available under the MIT License.

## Support

For questions or issues, please create an issue on GitHub or contact:
- Email: info@pcservices4stack.ro
- Phone: +40 (21) 123-4567
- Location: Bucharest, Romania

## Author

PCServices4Stack - IT Solutions in Bucharest

---

**Last Updated**: 2024
**Version**: 1.0.0
