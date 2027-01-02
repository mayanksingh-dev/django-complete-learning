# Chapter 05: Understanding Django Project Structure

## 1. Introduction

When we create a Django project, Django automatically generates some files and folders.

These files help us manage the project configuration, URL routing, application settings, and server communication.

Understanding the Django project structure is very important before starting development.

## 2. Django Project Structure

Our project name is `myproject`.

The project structure looks like this:

```text
django_learning/
│
├── .venv/
│
├── manage.py
│
└── myproject/
    │
    ├── __init__.py
    ├── settings.py
    ├── urls.py
    ├── asgi.py
    └── wsgi.py
```

## 3. Explanation of Important Files

### A. manage.py

`manage.py` is a command-line utility that helps us manage our Django project.

We use this file to execute different Django commands.

Examples:

```bash
python manage.py runserver
python manage.py check
python manage.py migrate
python manage.py createsuperuser
```

**Purpose:**
- Start the development server.
- Apply database migrations.
- Create an admin user.
- Check project configuration.
- Manage Django applications.

### B. settings.py

`settings.py` contains all the main configuration settings of our Django project.

Important configurations include:

1. DEBUG – Controls debug mode.
2. ALLOWED_HOSTS – Defines allowed hostnames.
3. INSTALLED_APPS – Lists installed Django applications.
4. MIDDLEWARE – Defines middleware components.
5. DATABASES – Database configuration.
6. TEMPLATES – Template configuration.
7. STATIC_URL – Static file URL configuration.

Example:

```python
DEBUG = True

ALLOWED_HOSTS = []

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
]
```

**Important:** `DEBUG = True` is useful during development. It should be disabled in production.

### C. urls.py

`urls.py` is used for URL routing.

It connects URLs to their corresponding views.

Example:

```python
from django.contrib import admin
from django.urls import path

urlpatterns = [
    path('admin/', admin.site.urls),
]
```

Here:

- `admin/` is the URL path.
- `admin.site.urls` connects the Django admin panel.

### D. __init__.py

This file tells Python that the directory can be treated as a Python package.

It can also contain package initialization code.

### E. wsgi.py

WSGI stands for Web Server Gateway Interface.

It provides an entry point for deploying Django applications using WSGI-compatible servers.

It is commonly used for traditional synchronous web deployments.

### F. asgi.py

ASGI stands for Asynchronous Server Gateway Interface.

It provides an entry point for ASGI-compatible servers.

It supports asynchronous application features.

## 4. Difference Between WSGI and ASGI

| WSGI | ASGI |
|---|---|
| Traditional server interface | Modern server interface |
| Primarily synchronous | Supports asynchronous execution |
| Used for traditional web apps | Useful for async features |
| Handles standard HTTP requests | Supports HTTP and WebSockets |

## 5. Understanding the .venv Folder

`.venv` is our Python Virtual Environment folder.

It contains an isolated Python environment and project-specific installed packages.

Why do we use it?

- Keeps dependencies separate.
- Avoids package conflicts.
- Helps manage package versions.
- Makes projects easier to maintain.

We should not upload the `.venv` folder to GitHub.

## 6. Understanding Project vs App

A Django Project is the complete website or application configuration.

A Django App is a specific module that performs a particular function.

Example:

An e-commerce project can contain:

- users app
- products app
- orders app
- payments app

One Django project can contain multiple Django apps.

## 7. Important Django Commands

| Command | Purpose |
|---|---|
| `python manage.py runserver` | Start development server |
| `python manage.py check` | Check project configuration |
| `python manage.py migrate` | Apply database migrations |
| `python manage.py createsuperuser` | Create admin user |
| `python manage.py help` | Display available commands |

## 8. Practical Exercise

Open your Django project in VS Code.

1. Open `manage.py`.
2. Open `myproject/settings.py`.
3. Find `INSTALLED_APPS`.
4. Open `myproject/urls.py`.
5. Read the code inside `wsgi.py`.
6. Read the code inside `asgi.py`.

Try to understand the purpose of each file.

## 9. Interview Questions

**Q1. What is manage.py?**

It is a command-line utility used to execute Django management commands.

**Q2. What is settings.py?**

It contains the configuration settings of a Django project.

**Q3. What is urls.py?**

It defines URL patterns and connects URLs to views.

**Q4. What is the purpose of __init__.py?**

It identifies a Python package and can contain initialization code.

**Q5. What is WSGI?**

WSGI is a standard interface between Python web applications and synchronous web servers.

**Q6. What is ASGI?**

ASGI is an interface that supports asynchronous Python web applications and protocols such as WebSockets.

**Q7. What is the difference between a Django Project and a Django App?**

A project is the complete website configuration, while an app is a module that handles a particular functionality.

## 10. What I Learned Today

- Understanding Django project structure.
- Purpose of manage.py.
- Understanding settings.py.
- Understanding URL routing.
- Purpose of __init__.py.
- Difference between WSGI and ASGI.
- Understanding Virtual Environment.
- Difference between Django Project and Django App.

---

**Current Project:** myproject

**Framework:** Django

**Next Chapter:** Creating Your First Django App.

**Learning Path:** Python Full Stack Development
