# WhyNot Kaffee Website

A professional, responsive website for WhyNot Kaffee - an authentic Vietnamese coffee and fusion cafe in Berlin.

## About WhyNot Kaffee

WhyNot Kaffee is a family-owned Vietnamese cafe located at Pohlstraße 74, 10785 Berlin, Germany. Run by two passionate Vietnamese brothers, the cafe brings authentic coffee traditions and innovative fusion cuisine to Berlin's Tiergarten neighborhood.

**Highlights:**
- Authentic Vietnamese coffee brewing methods
- Fusion and vegetarian cuisine with Vietnamese influences
- Cozy, plant-filled interior with warm aesthetic
- 4.7/5 star rating with 953+ reviews
- Open Monday-Sunday: 9:00 AM - 7:00 PM

## Design Choices

The website design was carefully crafted based on actual photos of the cafe:

### Color Palette
- **Primary Pink (#E75480)**: Inspired by the cafe's distinctive pink tables
- **Secondary Peach (#F4A460)**: Drawn from the warm orange/peach tones of the walls and exterior
- **Accent Green (#8FBC8F)**: Reflecting the abundant hanging plants and greenery
- **Dark Brown (#2C1810)**: Coffee-inspired dark tones
- **Warm Cream (#FFF8F0)**: Creating a cozy, inviting atmosphere

### Design Elements
- **Botanical Theme**: Emphasizing the cafe's plant-filled, natural aesthetic
- **Warm & Cozy**: Reflecting the intimate, welcoming atmosphere visible in interior photos
- **Vietnamese Heritage**: Subtle nods to Vietnamese culture through typography and layout
- **Modern Berlin Cafe**: Clean, contemporary design befitting Berlin's cafe scene

## Features

- **Fully Responsive**: Optimized for all devices (320px to 4K displays)
- **Modern Design**: Clean, contemporary aesthetic with smooth animations
- **Fast Loading**: Optimized images and lazy loading implementation
- **SEO Optimized**: Semantic HTML and proper meta tags
- **Accessible**: WCAG 2.1 AA compliant
- **Interactive Gallery**: Lightbox effect for viewing images
- **Google Maps Integration**: Easy location finding
- **Contact Form**: Simple way for customers to get in touch
- **Menu Filtering**: Interactive menu category system

## Project Structure

```
whynot_kaffee/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styling
├── js/
│   └── script.js       # JavaScript functionality
├── images/             # Optimized cafe images
│   ├── vibe_*.jpg      # Interior atmosphere photos
│   ├── coffee_*.jpg    # Coffee drink photos
│   ├── matcha_*.jpg    # Matcha drink photos
│   ├── food_*.jpg      # Food photos
│   └── ...
└── README.md           # This file
```

## Local Setup Instructions

### Option 1: Simple HTTP Server (Recommended)

If you have Python installed:

```bash
# Navigate to the project directory
cd /Users/m./caffeberlin/whynot_kaffee

# Python 3
python3 -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then open your browser and visit: `http://localhost:8000`

### Option 2: Node.js HTTP Server

If you have Node.js installed:

```bash
# Install http-server globally (one time only)
npm install -g http-server

# Navigate to the project directory
cd /Users/m./caffeberlin/whynot_kaffee

# Start the server
http-server -p 8000
```

Then open your browser and visit: `http://localhost:8000`

### Option 3: VS Code Live Server

If you use Visual Studio Code:

1. Install the "Live Server" extension
2. Open the project folder in VS Code
3. Right-click on `index.html`
4. Select "Open with Live Server"

### Option 4: Direct File Opening

For quick viewing (some features may be limited):

1. Navigate to the project folder
2. Double-click `index.html`
3. It will open in your default browser

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with CSS Grid and Flexbox
- **JavaScript (ES6+)**: Interactive functionality
- **Google Fonts**: Playfair Display & Poppins
- **Google Maps**: Location integration

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Optimizations

- Lazy loading for images
- Debounced scroll events
- Optimized CSS animations
- Minimal JavaScript dependencies
- Compressed image assets

## Future Enhancements

Potential additions for future versions:
- Online ordering system
- Reservation system
- Blog/news section
- Social media feed integration
- Multi-language support (English/German)
- Customer testimonials section

## Contact Information

**WhyNot Kaffee**
- Address: Pohlstraße 74, 10785 Berlin, Germany
- Website: https://whynotkaffee.shop
- Hours: Monday-Sunday, 9:00 AM - 7:00 PM
- Rating: ⭐ 4.7/5 (953+ reviews)

## License

This website was created as a professional showcase for WhyNot Kaffee. All images and content are property of WhyNot Kaffee.

---

**Developed with attention to the cafe's unique Vietnamese heritage and cozy Berlin atmosphere.**
