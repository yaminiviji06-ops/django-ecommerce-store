# django-ecommerce-store
A modern full-stack Django E-Commerce web application for electronics shopping. Features include user authentication, product categories, product details, shopping cart, secure checkout, order management, customer reviews, return requests, feedback system, responsive UI, and an admin dashboard for managing products and orders.
# Modern Electronics E-Commerce Platform

A modern full-stack Django-based e-commerce web application for electronics shopping. The platform provides a complete online shopping experience with user authentication, product browsing, shopping cart, secure checkout, order management, customer reviews, return requests, and a responsive user interface.

---

## Features

### User Authentication
- User Registration
- User Login
- User Logout
- User Profile Management

### Product Management
- Product Categories
- Product Details
- Product Search
- Related Products
- Responsive Product Display

### Shopping Cart
- Add to Cart
- Update Quantity
- Remove Products
- Session-Based Cart

### Checkout & Payments
- Secure Checkout
- Cash on Delivery (COD)
- Online Payment Option

### Order Management
- Place Orders
- Order History
- Order Status Tracking
- Order Cancellation
- Return Requests

### Customer Features
- Product Ratings
- Verified Purchase Reviews
- Customer Feedback

### Admin Features
- Product Management
- Category Management
- Order Management
- Review Management
- Return Request Management
- Feedback Management

### User Interface
- Responsive Design
- Modern Product Layout
- Clean Navigation
- Mobile Friendly

---

## Technology Stack

- Python
- Django
- HTML5
- CSS3
- JavaScript
- SQLite3
- Bootstrap

---

## Project Structure

```
ecommerce_project/
│
├── accounts/
├── cart/
├── orders/
├── products/
├── templates/
├── static/
├── media/
├── manage.py
├── db.sqlite3
└── requirements.txt
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/modern-django-ecommerce.git
```

### Navigate to the Project

```bash
cd modern-django-ecommerce
```

### Create a Virtual Environment

```bash
python -m venv venv
```

### Activate the Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Apply Database Migrations

```bash
python manage.py migrate
```

### Create a Superuser

```bash
python manage.py createsuperuser
```

### Run the Development Server

```bash
python manage.py runserver
```

Open the application:

```
http://127.0.0.1:8000/
```

Open the Django Admin Panel:

```
http://127.0.0.1:8000/admin/
```

---

## Screenshots

- Home Page
- Product Detail Page
- Shopping Cart
- Checkout
- Order History
- Customer Reviews
- Return Requests
- Admin Panel

(Add screenshots after deployment.)

---

## Future Enhancements

- Wishlist
- Product Comparison
- Newsletter Subscription
- Delivery Availability Checker
- Admin Analytics Dashboard
- Order Tracking Timeline
- Live Payment Gateway Integration
- Progressive Web App (PWA)

---

## Author

Yamini

This project was developed as a full-stack Django application for learning, portfolio, and internship purposes.

---

## License

This project is intended for educational and portfolio purposes.
