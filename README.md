# Employee Management System

Employee Management System is a web-based application developed using Python and Django. It helps manage employee records and department information in one place. I developed this project to get practical experience with Django, MySQL and web application development.

## Features

- **Dashboard:** Displays total employees, total departments, active employees and recently added employees.
- **Employee Management:** Add, view, update and delete employee records.
- **Department Management:** Create, update, view and delete department records.
- **Search:** Search employees using their first name, last name or email.
- **Filters:** Filter employees by department and employment status.
- **Pagination:** Display employee records across multiple pages.
- **Authentication:** Login and logout functionality using Django authentication.
- **Form Validation:** Handle employee and department data using Django ModelForms.

## Technologies Used

| Technology | Usage |
|---|---|
| Python | Backend programming |
| Django | Backend framework and application logic |
| MySQL | Relational database to store employee and department data |
| PyMySQL | MySQL database connectivity |
| HTML5 | Structure of web pages |
| CSS3 | Styling and page layout |
| JavaScript | Frontend interactions, where used |
| Django ORM | Database queries and operations |
| Git & GitHub | Version control and project management |

## Django Concepts Used

- **MVT Architecture:** Used Django's Model, View and Template structure to organize the application.
- **Models:** Created Employee and Department models to manage database records.
- **ForeignKey Relationship:** Connected employees with their respective departments.
- **ModelForms:** Used Django ModelForms for handling employee and department forms.
- **CRUD Operations:** Implemented Create, Read, Update and Delete functionality.
- **Authentication:** Used Django's built-in login and logout system.
- **ORM Queries:** Used Django ORM to retrieve and manage database records.
- **Q Objects:** Used for searching across multiple employee fields.
- **Filtering:** Applied filters to display employees based on department and status.
- **Pagination:** Used Django Paginator to divide employee records into pages.
- **URL Routing:** Connected application URLs with their respective views.
- **Admin Panel:** Used Django Admin to manage application records.

## Database

**MySQL** is used as the database for this project.

Two main models are used:

- **Department:** Stores department name, description and creation date.
- **Employee:** Stores employee name, email, phone, department, designation, salary, joining date and employment status.

A ForeignKey relationship connects the Employee model with the Department model. The `PROTECT` option prevents deleting a department while employees are assigned to it.

## Project Setup

1. Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
cd Employee-Management-System
```

2. Create and activate a virtual environment:

```bash
python -m venv venv
venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Create a MySQL database named `employee_db` and configure database credentials in the `.env` file.

5. Apply migrations:

```bash
python manage.py migrate
```

6. Start the development server:

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

## What I Learned

While building this project, I learned how to develop a Django application, connect it with MySQL, create database relationships, implement CRUD operations, work with Django ORM, handle forms, and use authentication and pagination.
