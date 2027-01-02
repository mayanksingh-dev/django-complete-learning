# Chapter 04: Creating Your First Django Project

## 1. Introduction

After installing Django, the next step is to create our first Django project.

A Django project is a collection of settings and applications that work together to build a complete web application.

## 2. Create a Django Project

First, open Terminal and navigate to your project folder.

Make sure your Virtual Environment is activated.

Run this command:

```bash
django-admin startproject myproject .
```

### Explanation

- `django-admin` is Django's command-line utility.
- `startproject` creates a new Django project.
- `myproject` is the name of our project.
- `.` creates the project files in the current directory instead of creating an extra nested folder.

## 3. Project Structure

After running the command, Django creates the following files:

```text
django_learning/
│
├── .venv/
│
├── manage.py
│
└── myproject/
    ├── __init__.py
    ├── settings.py
    ├── urls.py
    ├── asgi.py
    └── wsgi.py
```

## 4. Start Django Development Server

To start the Django development server, run:

```bash
python manage.py runserver
```

After running the command, Django starts the local development server.

You will see an address similar to:

```text
http://127.0.0.1:8000/
```

## 5. Open Django Project in Browser

Open your browser and enter:

```text
http://127.0.0.1:8000/
```

If everything is working correctly, you will see the Django welcome page.

This means your first Django project is running successfully!

## 6. What is runserver?

`runserver` is a Django management command used to start the local development server.

It helps developers test their applications locally.

Important: The development server is not intended for production deployment.

## 7. How to Stop the Server

To stop the Django development server, go to Terminal and press:

```text
CTRL + C
```

## 8. Important Commands

| Command | Purpose |
|---|---|
| `django-admin startproject myproject .` | Create Django project |
| `python manage.py runserver` | Start development server |
| `python manage.py check` | Check project configuration |
| `CTRL + C` | Stop development server |

## 9. Practice Tasks

1. Create a Django project named `myproject`.
2. Identify the `manage.py` file.
3. Start the Django development server.
4. Open the project in your browser.
5. Stop the server using CTRL + C.

## 10. What I Learned Today

- How to create a Django project.
- Understanding the startproject command.
- Understanding basic project structure.
- How to start the Django development server.
- How to open Django locally in a browser.
- How to stop the development server.

---

**Project Name:** myproject

**Framework:** Django

**Next Chapter:** Understanding Django Project Structure.

**Learning Path:** Python Full Stack Development
