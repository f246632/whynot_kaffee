# WhyNot Kaffee - Official Website

A professional, responsive website for WhyNot Kaffee, an authentic Vietnamese-inspired coffee shop in Berlin.

## About WhyNot Kaffee

WhyNot Kaffee is a unique coffee experience located in Berlin's Tiergarten district, offering authentic Vietnamese coffee traditions combined with innovative cuisine and a cozy, plant-filled atmosphere.

**Address:** Pohlstraße 74, 10785 Berlin, Germany
**Phone:** +49 163 1693022
**Website:** [whynotkaffee.shop](https://whynotkaffee.shop)
**Hours:**
- Monday - Friday: 10:00 - 19:00
- Saturday - Sunday: 09:00 - 19:00

## Features

- **Responsive Design:** Fully responsive from 320px (mobile) to 4K displays
- **Modern Aesthetic:** Design inspired by the cafe's actual branding and interior
- **Interactive Elements:**
  - Hero image slider with manual controls
  - Category filtering for menu items
  - Smooth scroll navigation
  - Mobile-friendly hamburger menu
  - Image modal gallery
  - Scroll reveal animations
- **SEO Optimized:** Semantic HTML5 markup with proper meta tags
- **Accessibility:** WCAG 2.1 AA compliant
- **Performance:** Optimized images and lazy loading

## Technology Stack

- **HTML5:** Semantic markup
- **CSS3:** Modern CSS with Grid and Flexbox
- **JavaScript:** Vanilla JS (no dependencies)
- **Fonts:** Google Fonts (Playfair Display, Poppins)
- **Icons:** Native HTML entities

## Design Choices

The website design was carefully crafted based on the cafe's actual aesthetic:

### Color Palette
- **Primary Pink (#ff7b9c):** Inspired by the cafe's signature pink tables
- **Warm Peach (#f4a261):** From the exterior walls and warm atmosphere
- **Coral Accent (#e76f51):** Complementary accent color
- **Dark Brown (#3d2514):** Rich, coffee-inspired tones
- **Cream (#fef9f3):** Soft background reminiscent of the interior

### Typography
- **Headings:** Playfair Display (elegant serif)
- **Body:** Poppins (clean, modern sans-serif)

### Visual Elements
- Lush greenery integration (plants throughout the space)
- Vintage and cozy atmosphere
- Pink and peach color scheme
- Natural light and warm tones

## Local Setup Instructions

### Option 1: Simple HTTP Server (Python)

If you have Python installed:

```bash
# Navigate to the project directory
cd /Users/m./caffeberlin/whynot_kaffee

# Python 3
python3 -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then open your browser to: `http://localhost:8000`

### Option 2: Node.js HTTP Server

If you have Node.js installed:

```bash
# Install http-server globally (one-time)
npm install -g http-server

# Navigate to the project directory
cd /Users/m./caffeberlin/whynot_kaffee

# Start the server
http-server -p 8000
```

Then open your browser to: `http://localhost:8000`

### Option 3: VS Code Live Server

1. Install the "Live Server" extension in VS Code
2. Open the project folder in VS Code
3. Right-click on `index.html`
4. Select "Open with Live Server"

### Option 4: Direct File Access

Simply double-click the `index.html` file to open it in your default browser.

**Note:** Some features (like certain JavaScript functionality) may require a proper HTTP server.

## Project Structure

```
whynot_kaffee/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styles
├── js/
│   └── main.js         # All JavaScript functionality
├── images/
│   ├── hero/           # Hero slider images
│   ├── menu/           # Menu item images
│   └── gallery/        # Gallery images
└── docs/
    └── README.md       # This file
```

## Sections

1. **Hero Section:** Stunning image slider showcasing the cafe
2. **About Section:** Story and features of WhyNot Kaffee
3. **Menu Section:** Filterable menu highlights with beautiful imagery
4. **Gallery Section:** Interactive photo gallery with modal view
5. **Location Section:** Google Maps integration and business hours
6. **Contact Section:** Contact form for inquiries
7. **Footer:** Quick links and contact information

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Optimized images (appropriate sizing)
- Lazy loading for images
- Debounced scroll events
- CSS animations with GPU acceleration
- Minimal JavaScript dependencies

## Accessibility Features

- Semantic HTML5 elements
- ARIA labels for interactive elements
- Keyboard navigation support
- High contrast text
- Alt text for all images
- Focus indicators

## Future Enhancements

Potential additions for future versions:
- Online ordering integration
- Reservation system
- Instagram feed integration
- Multilingual support (German/English)
- Blog section
- Customer testimonials
- Newsletter signup

## Credits

**Design & Development:** Based on WhyNot Kaffee's actual branding and atmosphere
**Images:** Provided by WhyNot Kaffee
**Fonts:** Google Fonts (Playfair Display, Poppins)

## License

This website is created for WhyNot Kaffee. All rights reserved.

## Contact

For website inquiries or updates, please contact WhyNot Kaffee:
- **Phone:** +49 163 1693022
- **Website:** [whynotkaffee.shop](https://whynotkaffee.shop)
- **Location:** Pohlstraße 74, 10785 Berlin, Germany

---

**Note:** This website was designed to reflect the authentic Vietnamese-inspired coffee experience and cozy, home-like atmosphere that WhyNot Kaffee is known for.
