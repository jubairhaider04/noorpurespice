# Noor Pure Spice - E-Commerce Website

A modern, responsive e-commerce website for selling premium spices and spice blends. Built with HTML, CSS, and vanilla JavaScript.

## 🌟 Features

### User Interface
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern Navigation**: Sticky header with smooth scrolling navigation
- **Search Functionality**: Real-time search through products by name and description
- **Product Filtering**: Filter products by category (All, Spices, Blends, Herbs)
- **Shopping Cart**: Add/remove items with quantity control

### Product Features
- **12 Premium Products**: Pre-loaded with authentic spices and blends
- **Product Details Modal**: View full product information before purchase
- **Star Ratings**: Each product has customer ratings
- **Category Organization**: Organized by type for easy navigation

### Additional Features
- **Contact Form**: Get in touch with the business
- **About Section**: Learn about the company and its commitment to quality
- **Toast Notifications**: Visual feedback for user actions
- **Social Links**: Connect on various platforms
- **Professional Branding**: Custom logo integration and color scheme

## 📁 File Structure

```
noorpurespice/
├── index.html      # Main HTML structure
├── styles.css      # All styling and responsive design
├── script.js       # JavaScript functionality
├── logo.png        # Noor Pure Spice logo
└── README.md       # This file
```

## 🎨 Customization

### Color Scheme
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #E8A905;      /* Golden Yellow */
    --secondary-color: #8B2F1F;    /* Deep Red-Brown */
    --text-dark: #333333;
    --text-light: #666666;
    --background-light: #F8F8F8;
    --white: #FFFFFF;
    --border-color: #E0E0E0;
}
```

### Add/Edit Products
Modify the `products` array in `script.js`:
```javascript
{
    id: 1,
    name: "Product Name",
    category: "spices", // or "blends" or "herbs"
    price: 9.99,
    emoji: "🌶️",
    description: "Product description here",
    rating: "4.8 ★"
}
```

### Business Information
Update contact details in `index.html`:
- Address: Line 200
- Phone: Line 205
- Email: Line 210

## 🚀 Getting Started

1. **Clone or Download**: Get the files to your local machine
2. **Add Logo**: Place your `logo.png` in the same directory
3. **Open in Browser**: Simply open `index.html` in any web browser
4. **No Server Required**: Works as a static website

## 💻 Browser Compatibility

- Chrome (Latest)
- Firefox (Latest)
- Safari (Latest)
- Edge (Latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px to 1199px
- **Mobile**: Below 768px

## 🛒 Cart Functionality

- Click the shopping cart icon to view cart summary
- Click "View Details" on any product to see full information
- Adjust quantity using +/- buttons in the modal
- Click "Add to Cart" to purchase
- Cart count updates in real-time

## 🔍 Search Feature

- Use the search bar to find products by name or description
- Search is case-insensitive
- Results update instantly as you type
- Click "Search" button or press Enter

## 📧 Contact Form

- Fully functional form for customer inquiries
- Validates required fields
- Shows confirmation message on submission
- Can be connected to email service

## 🎯 Best Practices Implemented

✅ Semantic HTML5 structure
✅ Mobile-first responsive design
✅ Smooth animations and transitions
✅ Accessible navigation
✅ Clean, maintainable JavaScript code
✅ Professional UI/UX design
✅ Fast loading performance
✅ SEO-friendly structure

## 📄 License

This project is free to use and modify for your e-commerce spice business.

## 🤝 Support

For questions or issues with the website, please contact or review the code comments in the JavaScript file.

---

**Built with ❤️ for Noor Pure Spice**