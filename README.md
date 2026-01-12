# PAHIRAN - Ecommerce Website

A complete, modern ecommerce website built with HTML, CSS (Tailwind), and JavaScript. PAHIRAN means "clothing" in Nepali.

## Features

✅ **Home Page**
- Hero banner with call-to-action
- Featured products showcase
- Product categories grid
- Newsletter signup form

✅ **Products Listing Page**
- Search functionality
- Filters (category, price range, rating)
- Sort options (price, rating, name)
- Pagination
- Responsive product grid

✅ **Product Detail Page**
- Image gallery with thumbnails
- Product information (title, price, description)
- Size and color variant selection
- Customer reviews
- Related products
- Add to cart functionality

✅ **Shopping Cart Page**
- Cart items with quantities
- Update/remove items
- Subtotal and shipping calculation
- Discount code entry
- Order summary
- Checkout button

✅ **Checkout Page**
- Shipping address form
- Payment method selection (Card, PayPal, Cash on Delivery)
- Order summary
- Form validation
- Order confirmation modal

✅ **Additional Features**
- Fully responsive design (mobile, tablet, desktop)
- LocalStorage cart persistence
- Toast notifications
- Accessible navigation
- SEO meta tags
- Modern, clean UI inspired by endclothing.com

## Project Structure

```
Pahiran/
├── index.html              # Home page
├── products.html           # Products listing page
├── product-detail.html     # Product detail page
├── cart.html               # Shopping cart page
├── checkout.html           # Checkout page
├── styles.css              # Custom CSS styles
├── js/
│   ├── data.js            # Product data and helper functions
│   ├── cart.js            # Shopping cart management
│   ├── common.js          # Common utility functions
│   ├── home.js            # Home page functionality
│   ├── products.js        # Products listing functionality
│   ├── product-detail.js  # Product detail functionality
│   ├── cart-page.js       # Cart page functionality
│   └── checkout.js        # Checkout functionality
├── README.md              # This file
└── CHECKLIST.md           # Development checklist
```

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, but recommended)

### Installation

1. **Clone or download this repository**
   ```bash
   cd Pahiran
   ```

2. **Option 1: Open directly in browser**
   - Simply open `index.html` in your web browser
   - Note: Some features may not work due to CORS restrictions with localStorage

3. **Option 2: Use a local web server (Recommended)**

   **Using Python:**
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Python 2
   python -m SimpleHTTPServer 8000
   ```

   **Using Node.js (http-server):**
   ```bash
   npx http-server -p 8000
   ```

   **Using PHP:**
   ```bash
   php -S localhost:8000
   ```

   Then open `http://localhost:8000` in your browser.

4. **Using VS Code Live Server:**
   - Install the "Live Server" extension in VS Code
   - Right-click on `index.html` and select "Open with Live Server"

## Usage

1. **Browse Products:**
   - Navigate to the Products page
   - Use search, filters, and sort options to find products

2. **View Product Details:**
   - Click on any product to see details
   - Select size and color variants
   - Read reviews
   - Add to cart

3. **Shopping Cart:**
   - View cart items
   - Update quantities
   - Apply discount codes (WELCOME10, SAVE20, SUMMER25)
   - Proceed to checkout

4. **Checkout:**
   - Fill in shipping information
   - Select payment method
   - Place order

## Discount Codes

- `WELCOME10` - 10% off
- `SAVE20` - 20% off
- `SUMMER25` - 25% off

## Technologies Used

- **HTML5** - Structure
- **Tailwind CSS** - Styling (via CDN)
- **JavaScript (ES6+)** - Functionality
- **Font Awesome** - Icons (via CDN)
- **LocalStorage** - Cart persistence

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Customization

### Adding Products

Edit `js/data.js` and add products to the `products` array:

```javascript
{
    id: 13,
    name: "Product Name",
    price: 49.99,
    category: "men",
    rating: 4.5,
    reviews: 50,
    image: "image-url.jpg",
    images: ["image1.jpg", "image2.jpg"],
    description: "Product description",
    sizes: ["S", "M", "L"],
    colors: ["Red", "Blue"],
    inStock: true,
    featured: false
}
```

### Changing Colors/Branding

Edit `styles.css` and update Tailwind classes in HTML files.

### Modifying Shipping

Edit the `getShipping()` method in `js/cart.js`:

```javascript
getShipping() {
    const subtotal = this.getSubtotal();
    if (subtotal >= 100) return 0; // Free shipping threshold
    return 10; // Shipping cost
}
```

## Performance Notes

- Images are loaded from Unsplash (external CDN)
- For production, consider hosting images locally
- Tailwind CSS is loaded via CDN (consider building locally for production)

## Accessibility

- Semantic HTML5 elements
- ARIA labels where appropriate
- Keyboard navigation support
- Screen reader friendly

## Future Enhancements

- User authentication
- Product reviews submission
- Wishlist functionality
- Order history
- Backend integration
- Payment gateway integration
- Admin panel

## License

This project is open source and available for educational purposes.

## Contact

For questions or support, please refer to the project documentation.

---

**PAHIRAN** - Premium Clothing & Fashion
