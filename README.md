# ShopEase - E-Commerce Store 🛍️

A full-stack e-commerce web application built with Django (Python) and SQLite.

## Features

- 🛒 Product listings with categories and search
- 📦 Product detail pages
- 🛍️ Shopping cart (add, update, remove items)
- 💳 Order processing and checkout
- 👤 User registration and login
- 📋 Order history and tracking
- 🔐 Secure authentication system
- 🖥️ Admin panel to manage products, orders, users

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Django 4.2 (Python)
- **Database:** SQLite
- **Icons:** Font Awesome

## Project Structure

```
ecommerce/
├── ecommerce_project/     # Django project settings
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── store/                 # Main app
│   ├── models.py          # Database models
│   ├── views.py           # Business logic
│   ├── urls.py            # URL routing
│   └── admin.py           # Admin configuration
├── templates/store/       # HTML templates
├── static/                # CSS, JS, Images
├── manage.py
├── requirements.txt
└── README.md
```

## How to Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/ecommerce-store.git
cd ecommerce-store
```

### 2. Create virtual environment
```bash
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Create admin user
```bash
python manage.py createsuperuser
```

### 6. Start server
```bash
python manage.py runserver
```

### 7. Open browser
- Website: http://127.0.0.1:8000
- Admin Panel: http://127.0.0.1:8000/admin

## Adding Products

1. Go to http://127.0.0.1:8000/admin
2. Login with your superuser credentials
3. Add Categories first, then Products

## Pages

| Page | URL |
|------|-----|
| Home | / |
| All Products | /products/ |
| Product Detail | /product/slug/ |
| Cart | /cart/ |
| Checkout | /checkout/ |
| Orders | /orders/ |
| Profile | /profile/ |
| Login | /login/ |
| Register | /register/ |

## Screenshots

> Add screenshots of your running app here

---
Built with ❤️ using Django
