# Bar Stock Exchange - Food Market

## Description

The Bar Stock Exchange is a dine-in ordering web application for mobile devices which helps people to order food or drinks in a club/restaurant. This software implements a stock market theme for ordering drinks where prices fluctuate based on demand.

## Available Pages

- `/` - Landing Page
- `/stock/` - Stock Exchange View
- `/register/` - Registration/Login Page
- `/home/1/` - Main Ordering Interface (requires login)
- `/home/order/` - View Your Orders (requires login)
- `/menu/<cuisine>` - Food Menu by Cuisine
- `/barmenu/<drinktype>` - Bar Menu by Drink Type
- `/vv21/admin/` - Admin Panel

## Tech Stack

- **Backend:** Django 3.1.7
- **Frontend:** HTML, CSS, JavaScript, jQuery, AJAX
- **Database:** SQLite (development)
- **Key Features:** NLTK Chatbot, Dynamic Pricing, Real-time Stock Updates

# Setup Instructions

## 1. Setting up Environment:

```bash
# Create virtual environment
python -m venv myenv

# Activate virtual environment
# On Windows:
myenv\Scripts\activate
# On macOS/Linux:
source myenv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run migrations
python manage.py migrate

# Create superuser (for admin access)
python manage.py createsuperuser

# Run development server
python manage.py runserver
```

## 2. Environment Variables (Optional for Production):

Create a `.env` file or set environment variables:

```
BSE_SECRET_KEY=your-secret-key-here
DEBUG=False
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com
```

## 3. Access the Application:

Open your browser and navigate to `http://127.0.0.1:8000/`

### Quick Links (Local Development):

- [Landing Page](http://127.0.0.1:8000/) - `http://127.0.0.1:8000/`
- [Stock Exchange](http://127.0.0.1:8000/stock/) - `http://127.0.0.1:8000/stock/`
- [Login/Register](http://127.0.0.1:8000/register/) - `http://127.0.0.1:8000/register/`
- [Main App](http://127.0.0.1:8000/home/1/) - `http://127.0.0.1:8000/home/1/` (requires login)
- [View Orders](http://127.0.0.1:8000/home/order/) - `http://127.0.0.1:8000/home/order/` (requires login)
- [Admin Panel](http://127.0.0.1:8000/vv21/admin/) - `http://127.0.0.1:8000/vv21/admin/`

## Features

- Dynamic drink pricing based on stock market principles
- Chatbot-powered ordering system
- Real-time price updates
- Food and bar menu management
- Order tracking
- Responsive design for mobile devices

## Default Test User

After registration, you can create your own account with custom password.
