# Expenso - Modern Expense Tracker

## About
A full-stack web application for tracking personal expenses with event-based budgeting, shared expense management, and AI-powered budget planning. Features user authentication, receipt uploads, payment tracking, and monthly analytics to help users manage their finances effectively.

## Technologies Used
- **Backend:** Flask (Python), SQLAlchemy ORM, Flask-Login
- **Frontend:** HTML, CSS, Bootstrap, Jinja2 templating
- **Database:** SQLite
- **Security:** Werkzeug password hashing, Flask-WTF CSRF protection

## Features
- User registration and authentication
- Add, edit, and delete expenses
- Event-based budgeting for trips/events
- Shared expense tracking with multiple participants
- Receipt upload (images/PDFs)
- Payment status monitoring
- Monthly expense analytics
- Budget planning chatbot
- Export expenses to JSON

---

## How to Run

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Step 1: Clone the Repository
```bash
git clone <repository-url>
cd Expenso-Modern-Expense-Tracker
```

### Step 2: Create a Virtual Environment
**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Run the Application
```bash
python app.py
```

The application will start at `http://localhost:5000`

### Step 5: Access the Application
Open your browser and navigate to:
```
http://localhost:5000
```

### Step 6: Create an Account and Start Tracking
1. Click "Register" to create a new account
2. Login with your credentials
3. Start adding and managing expenses

---

## Troubleshooting

**Module not found error:** Activate virtual environment and run `pip install -r requirements.txt`

**Database error:** Delete `expenses.db` and restart the application

**Port already in use:** Change port in `app.py` or stop the process using port 5000

---

## Deployment
For production deployment:
1. Set environment variable `SECRET_KEY`
2. Use a production WSGI server (Gunicorn)
3. Deploy to Render, Heroku, or Railway
