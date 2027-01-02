# Chapter 06 – Creating Your First Django App

## 1. What is a Django App?

A Django app is a small component of a Django project that performs a specific task.

For example, a website can have multiple apps:

- `home` – Homepage functionality
- `accounts` – User login and registration
- `blog` – Blog posts
- `products` – Product management

A Django project can contain multiple apps.

## 2. Create a Django App

Run this command in the terminal:

```bash
python manage.py startapp home
```

This creates a folder named `home`.

## 3. Register the App

Open:

`myproject/settings.py`

Find `INSTALLED_APPS` and add `'home'`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    'home',
]
```

This tells Django that our app is part of the project.

## 4. Create the First View

Open `home/views.py` and write:

```python
from django.http import HttpResponse

def home(request):
    return HttpResponse("Hello Django! My first Django website.")
```

### What is a View?

A view is a Python function or class that receives a request and returns a response.

Here:
- `home` is the view function.
- `request` contains information about the user's request.
- `HttpResponse` sends a response to the browser.

## 5. Create App URLs

Inside the `home` folder, manually create a file named:

`urls.py`

Add this code:

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]
```

This connects the homepage URL to our `home` view.

## 6. Connect App URLs to Project URLs

Open:

`myproject/urls.py`

Add the following code:

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('home.urls')),
]
```

### Understanding include()

`include()` connects the URL configuration of an app with the main project URL configuration.

## 7. Run the Django Server

Run:

```bash
python manage.py runserver
```

Open this URL in your browser:

http://127.0.0.1:8000/

Expected output:

**Hello Django! My first Django website.**

## 8. Important Django Files

| File | Purpose |
|---|---|
| `admin.py` | Admin panel configuration |
| `apps.py` | App configuration |
| `models.py` | Database models |
| `tests.py` | Automated tests |
| `views.py` | View functions and classes |
| `urls.py` | App URL configuration |

Note: Django automatically creates most of these files. We manually created `home/urls.py`.

## 9. Project vs App

- **Project:** The complete website and its main configuration.
- **App:** A specific feature or functionality inside the project.

One Django project can contain multiple Django apps.

## 10. What We Learned

- How to create a Django app.
- How to register an app in `INSTALLED_APPS`.
- How to create a view.
- How to use `HttpResponse`.
- How to create app-level URLs.
- How to connect app URLs with project URLs.
- How to run the Django development server.

**Chapter 06 Completed!**
