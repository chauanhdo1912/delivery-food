# Delivery Food - Food Ordering Web Application

A web application for online food ordering built with **Flask** using a modular **Blueprint** architecture, featuring role-based access control, an 
**Admin Order Management Dashboard**, real-time order status updates, and automated customer email notifications.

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
├── app/
│   ├── blueprints/
│   │   ├── admin/
│   │   ├── auth/
│   │   └── main/
│   ├── templates/
│   └── __init__.py
├── migrations/
├── config.py
├── requirements.txt
├── run.py
└── README.md
'''