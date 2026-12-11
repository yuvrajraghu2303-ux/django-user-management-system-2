# Django User Management System

A Django-based User Management System built with Python and MySQL. It lets you view, add, and inspect users through a simple web interface.

## Features
- View the list of all users
- Add a new user
- View details of a single user

## Tech Stack
- Python
- Django
- MySQL
- HTML (Django templates)

## Project Structure
```
new_project/   # Django project settings and URLs
userhub/       # Main app (models, views, templates)
manage.py
```

## Setup

1. Clone the repository
   ```
   git clone https://github.com/yuvrajraghu2303-ux/django-user-management-system-2.git
   cd django-user-management-system-2
   ```

2. Create and activate a virtual environment
   ```
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies
   ```
   pip install -r requirements.txt
   ```

4. Create a MySQL database, then copy the example env file and fill in your values
   ```
   cp .env.example .env
   ```

5. Run migrations
   ```
   python manage.py migrate
   ```

6. Start the server
   ```
   python manage.py runserver
   ```
   Open http://127.0.0.1:8000/ in your browser.

## Author
Yuvraj Raghu
GitHub: [yuvrajraghu2303-ux](https://github.com/yuvrajraghu2303-ux)
