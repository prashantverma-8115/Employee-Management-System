# Employee Management System

A full-stack organizational and HR management web application built with **Python**, **Django**, **MySQL**, and **Bootstrap 5**. It enables administrators to manage company departments, maintain employee records, and monitor workforce statistics from a centralized dashboard.

## Features

- **Admin Dashboard:** Centralized overview displaying real-time workforce metrics, department summaries, and quick navigation.
- **Employee Management (CRUD):**
  - Add, view, update, and remove employee records with server-side Django Forms validation.
  - Interactive **Employee Directory** with search and filtering capabilities.
  - Confirmation prompts before deleting employee records to prevent accidental data loss.
- **Department Management (CRUD):**
  - Create, list, edit, and delete organizational departments.
  - Normalized relational mapping linking employees to their respective departments via Foreign Key constraints.
- **Authentication & Security:**
  - Protected administrative routes using Django's built-in authentication system.
  - CSRF protection and environment-based database credential management (`python-dotenv`).

## Tech Stack

- **Backend:** Python, Django (MVT Architecture)
- **Database:** MySQL (configured with `PyMySQL`)
- **Frontend:** HTML5, CSS3, Bootstrap 5
- **Environment & Tools:** `python-dotenv`, Git, GitHub

## Project Structure

Employee-Management-System/
├── config/                     # Project settings, URLs, WSGI/ASGI configuration
│   ├── __init__.py             # PyMySQL initialization
│   ├── settings.py
│   └── urls.py
├── employees/                  # Core HR & Employee management app
│   ├── migrations/             # Database schema migrations
│   ├── templates/
│   │   ├── employees/          # Dashboard, Employee & Department templates
│   │   └── registration/       # Login template
│   ├── admin.py                # Django admin configuration
│   ├── forms.py                # ModelForms for Employee and Department
│   ├── models.py               # Department and Employee relational models
│   ├── urls.py                 # App-level URL routing
│   └── views.py                # CRUD views and dashboard logic
├── .gitignore
├── manage.py
└── requirements.txt

## Local Setup & Installation

1. **Clone the repository:**
   git clone https://github.com
   cd Employee-Management-System

2. **Create and activate a virtual environment:**
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate

3. **Install dependencies:**
   pip install -r requirements.txt

4. **Configure environment variables:**
   Create a `.env` file in the root directory and add your MySQL credentials:
   DJANGO_SECRET_KEY=your-secret-key
   DB_NAME=employee_db
   DB_USER=root
   DB_PASSWORD=your-mysql-password
   DB_HOST=127.0.0.1
   DB_PORT=3306

5. **Run database migrations and start the server:**
   python manage.py makemigrations
   python manage.py migrate
   python manage.py runserver

6. Open your browser and visit http://127.0.0.
