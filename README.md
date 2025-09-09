# Veloura E-commerce Platform

A modern, responsive e-commerce platform built with HTML, CSS, JavaScript, and Tailwind CSS. Features both user and admin interfaces with a clean MVC architecture.

## Features

### User Features
- **Product Browsing**: Browse and search through products with filtering and sorting
- **Shopping Cart**: Add, remove, and manage items in your cart
- **User Authentication**: Register and login system
- **Product Details**: Detailed product view with image gallery
- **Responsive Design**: Mobile-first responsive design
- **Search Functionality**: Real-time product search
- **Category Filtering**: Filter products by category
- **Price Sorting**: Sort products by price (low to high, high to low)

### Admin Features
- **Dashboard**: Overview of products, orders, users, and revenue
- **Product Management**: Add, edit, delete, and manage products
- **Order Management**: View and manage customer orders
- **User Management**: Manage user accounts and roles
- **Category Management**: Create and manage product categories
- **Analytics**: View sales and performance metrics
- **Inventory Management**: Track product stock levels

## Project Structure

```
veloura-ecommerce/
├── index.html              # Main user interface
├── admin.html              # Admin panel interface
├── styles/
│   ├── main.css           # Main application styles
│   └── admin.css          # Admin panel styles
├── js/
│   ├── models/            # Data models
│   │   ├── Product.js
│   │   ├── User.js
│   │   ├── Cart.js
│   │   ├── Order.js
│   │   └── Category.js
│   ├── controllers/       # Business logic
│   │   ├── ProductController.js
│   │   ├── UserController.js
│   │   ├── CartController.js
│   │   └── AdminController.js
│   ├── views/             # UI components
│   │   ├── ProductView.js
│   │   ├── UserView.js
│   │   └── CartView.js
│   ├── app.js             # Main application
│   └── admin.js           # Admin application
└── README.md
```

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No server required - runs entirely in the browser

### Installation
1. Clone or download the project
2. Open `index.html` in your web browser
3. For admin access, open `admin.html`

### Default Admin Credentials
- **Email**: admin@veloura.com
- **Password**: admin123

## Usage

### User Interface
1. **Browse Products**: Navigate through the product catalog
2. **Search**: Use the search bar to find specific products
3. **Add to Cart**: Click "Add to Cart" on any product
4. **View Cart**: Click the cart icon to see your items
5. **Checkout**: Proceed to checkout (requires login)
6. **Register/Login**: Create an account or login to place orders

### Admin Interface
1. **Access Admin**: Open `admin.html` and login with admin credentials
2. **Dashboard**: View overview statistics
3. **Manage Products**: Add, edit, or delete products
4. **Manage Orders**: View and update order status
5. **Manage Users**: View and manage user accounts
6. **Manage Categories**: Create and manage product categories

## Technical Details

### Architecture
- **MVC Pattern**: Clean separation of concerns
- **Local Storage**: Data persistence using browser's localStorage
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Modular JavaScript**: Organized into models, controllers, and views

### Technologies Used
- **HTML5**: Semantic markup
- **CSS3**: Styling with custom properties
- **JavaScript (ES6+)**: Modern JavaScript features
- **Tailwind CSS**: Utility-first CSS framework
- **Font Awesome**: Icons

### Data Models
- **Product**: Name, description, price, category, image, stock, status
- **User**: Name, email, password, role, profile information
- **Cart**: User ID, items, quantities, totals
- **Order**: User ID, items, shipping address, payment method, status
- **Category**: Name, description, parent category, product count

### Key Features
- **Real-time Search**: Instant product search as you type
- **Shopping Cart**: Persistent cart across sessions
- **User Authentication**: Secure login/logout system
- **Admin Panel**: Comprehensive management interface
- **Responsive Design**: Works on all device sizes
- **Data Persistence**: All data saved in browser storage

## Customization

### Adding New Products
1. Access the admin panel
2. Go to Products section
3. Click "Add Product"
4. Fill in product details
5. Save the product

### Modifying Categories
1. Access the admin panel
2. Go to Categories section
3. Add, edit, or delete categories
4. Categories will be available for product assignment

### Styling Changes
- Modify `styles/main.css` for user interface styles
- Modify `styles/admin.css` for admin panel styles
- Use Tailwind CSS classes for quick styling changes

## Browser Compatibility
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Future Enhancements
- Payment gateway integration
- Email notifications
- Advanced analytics
- Multi-language support
- Product reviews and ratings
- Wishlist functionality
- Order tracking
- Inventory alerts
- Bulk product import/export

## License
This project is open source and available under the MIT License.

## Support
For support or questions, please contact the development team.

---

**Veloura E-commerce Platform** - Built with ❤️ using modern web technologies.

