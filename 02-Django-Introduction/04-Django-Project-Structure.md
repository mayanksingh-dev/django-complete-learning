# Chapter 04: Django Project Structure

## 1. Introduction

After creating a Django project, Django automatically generates several important files and folders.

These files help manage the application, configuration, URLs, and server communication.

## 2. Project Structure

```text
django_learning/
│
├── .venv/
├── manage.py
│
└── myproject/
    ├── __init__.py
    ├── settings.py
    ├── urls.py
    ├── asgi.py
    └── wsgi.py
```

## 3. Explanation of Files

### manage.py

This file is used to execute Django management commands.

Example:

```bash
python manage.py runserver
```

### settings.py

This file contains project configuration.

Examples:
- Database settings
- Installed applications
- Middleware
- Templates
- Security settings

### urls.py

This file manages URL routing.

It connects website URLs to their corresponding Views.

### __init__.py

This file identifies the directory as a Python package.

### wsgi.py

It provides the WSGI application entry point for synchronous web server deployments.

### asgi.py

It provides the ASGI application entry point for asynchronous web server deployments.

## 4. Important Django Commands

| Command | Purpose |
|---|---|
| `python manage.py runserver` | Start development server |
| `python manage.py check` | Check project configuration |
| `python manage.py help` | Show available commands |

## 5. Practice Questions

1. What is the purpose of manage.py?
2. What do we configure in settings.py?
3. What is URL routing?
4. What is the difference between WSGI and ASGI?
5. Why is __init__.py used?

## 6. What I Learned Today

- Django project structure
- Purpose of manage.py
- Settings configuration
- URL routing
- WSGI and ASGI

---

**Next Chapter:** Running Your First Django Server.

**Learning Path:** Python Full Stack Development
