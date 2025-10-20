# Woolway Website Clone

This is a complete recreation of the Woolway website (https://woolway.am/about/) using HTML, CSS, and JavaScript.

## Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, minimalistic design following modern web standards
- **Interactive Elements**: 
  - Mobile menu with smooth animations
  - Language selector (English, Armenian, Russian)
  - Smooth scrolling navigation
  - Scroll-triggered animations
  - Notification system
- **Accessibility**: Keyboard navigation support and proper focus states
- **Performance Optimized**: Lazy loading images and debounced scroll events

## File Structure

```
htmlcss/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and responsive design
├── script.js           # JavaScript functionality
└── README.md           # Project documentation
```

## Sections Included

1. **Header**: Navigation menu with dropdown and language selector
2. **Hero Section**: Main "About Us" title
3. **Mission**: Company mission statement
4. **Business Scope**: Detailed business description
5. **Production Methods**: Step-by-step production process with images
6. **Made-to-Order**: Custom rug production information
7. **Team Approach**: Company philosophy
8. **Commitment**: Client and environment commitments
9. **Big Picture**: Company vision
10. **Footer**: Contact information and social links

## Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (ES6+)**: Interactive functionality
- **Font Awesome**: Icons
- **Google Fonts**: Inter font family

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Installation & Usage

1. Clone or download the project files
2. Open `index.html` in a web browser
3. No build process or dependencies required

## Customization

### Colors
The main brand color is `#8B4513` (saddle brown). You can change this in the CSS variables or by replacing the color values throughout the stylesheet.

### Content
All text content can be easily modified in the HTML file. The structure is semantic and well-organized.

### Images
Currently using placeholder images. Replace the placeholder URLs in the HTML with actual images:
```html
<img src="your-image-url.jpg" alt="Description">
```

## Features Implemented

### Mobile Menu
- Hamburger menu for mobile devices
- Smooth slide-in animation
- Click outside to close functionality

### Language Selector
- Dropdown for language selection
- Placeholder for translation functionality
- Works on both desktop and mobile

### Scroll Effects
- Header background changes on scroll
- Hide/show header based on scroll direction
- Intersection Observer for section animations

### Responsive Design
- Mobile-first approach
- Breakpoints at 768px and 480px
- Flexible grid layouts
- Optimized typography scaling

## Future Enhancements

- [ ] Multi-language content implementation
- [ ] Contact form with validation
- [ ] Image gallery for production process
- [ ] Blog/news section
- [ ] E-commerce integration
- [ ] SEO optimization
- [ ] Progressive Web App (PWA) features

## Performance Notes

- Images are optimized with lazy loading
- CSS and JavaScript are minified-ready
- Smooth animations use CSS transforms for better performance
- Debounced scroll events to prevent performance issues

## Accessibility

- Semantic HTML structure
- Proper heading hierarchy
- Alt text for images
- Keyboard navigation support
- Focus indicators
- Screen reader friendly

## Browser Testing

Tested on:
- Chrome 120+
- Firefox 120+
- Safari 17+
- Edge 120+
- Mobile Safari (iOS 17+)
- Chrome Mobile (Android 14+)

## License

This project is created for educational purposes. The original design belongs to Woolway (https://woolway.am/).

## Contact

For questions or improvements, please refer to the original Woolway website or contact the development team.
