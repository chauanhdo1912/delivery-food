# Delivery Food - Food Ordering Web Application

A web application for online food ordering built with **Flask** using a modular **Blueprint** architecture, featuring role-based access control, an 
**Admin Order Management Dashboard**, real-time order status updates, and automated customer email notifications.

![Food Delivery Storefront](docs/screenshots/home-menu.png)

## Screenshots

| Storefront & Search | Admin Order Dashboard |
| :---: | :---: |
| ![Featured Menu](docs/screenshots/home-menu.png) | ![Admin Dashboard](docs/screenshots/admin-dashboard.png) |
| **Order Cart & Summary** | **Sign In** |
| ![Order Cart](docs/screenshots/order-cart.png) | ![Sign In](docs/screenshots/auth-login.png) |

## Key Features

### Customer Flow
- Browse menu items, manage a shopping cart, and place orders.
- View order history and track order status ('Pending', 'Shipping', 'Completed')
- Received automated email notifications whenever order status changes

### Admin Dashboard (Role-Protected)
- Protected via '@login_required', '@admin_required' and role-aware navigation rendering
- KPI Overview: Track total (from completed orders) and order counts across `Pending`, `Shipping`, and `Completed` states
- Order Management: Filter orders by status, inspect full order details and item breakdowns in a modal, and update order statuses with instant submission and customer email alerts

## Tech Stack
- **Backend**: Python, Flask, Flask Blueprints, Flask-SQLAlchemy, Flask-Login, Flask-Mail
- **Frontend**: Jinja2, HTML5, Bootstrap 5
- **Data & Tooling**: SQLite (development), Git/ GitHub

## Project Structure

```text
delivery-food/
├── app/
│   ├── blueprints/
│   │   ├── admin/
│   │   │   └── __init__.py
│   │   ├── auth/
│   │   │   ├── __init__.py
│   │   │   ├── forms.py
│   │   │   └── routes.py
│   │   ├── main/
│   │   │   └── __init__.py
│   │   └── profiles/
│   │       ├── __init__.py
│   │       ├── forms.py
│   │       └── routes.py
│   ├── static/
│   │   └── dishes_uploads/
│   ├── templates/
│   │   ├── admin/
│   │   │   ├── add_food.html
│   │   │   ├── edit_food.html
│   │   │   └── orders.html
│   │   ├── auth/
│   │   │   ├── login.html
│   │   │   └── register.html
│   │   ├── main/
│   │   │   ├── food_detail.html
│   │   │   └── index.html
│   │   ├── base.html
│   │   ├── cart.html
│   │   ├── checkout.html
│   │   ├── my_orders.html
│   │   └── profile.html
│   ├── __init__.py
│   ├── extensions.py
│   ├── models.py
│   └── utils.py
├── migrations/
├── config.py
├── requirements.txt
├── run.py
├── seed_data.py
└── README.md
```