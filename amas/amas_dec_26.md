# Django and Python – Questions and Answers

## 1. What are the `path()` and `include()` functions in Django?

- **`path()`** is used to define URL patterns and connect a URL to a particular view function or class.
- **`include()`** is used to include URL patterns from another app's `urls.py` file into the project's main `urls.py` file.

Example:

```python
from django.urls import path, include

urlpatterns = [
    path("polls/", include("polls.urls")),
]
```

## 2. What is the current stable version of Python, and what is its standard version?

As of December 26, 2026, the latest stable Python version is Python 3.15.3.

Python 3 is the current major version series used for modern Python development. Python 2 is discontinued.

Official website: https://www.python.org/downloads/

## 3. Can we modify the code in any Python file using Bash?

Yes. We can modify Python files using Bash commands such as:

- `nano` – Opens a file in a terminal text editor.
- `vim` – Opens a file in the Vim editor.
- `sed` – Performs text replacements.
- `echo` – Writes text into a file.
- `cat` – Displays or writes file contents.

Example:

```bash
nano views.py
```

We can use these commands to create, edit, and modify Python files without opening a graphical code editor.

## 4. Explain the MVT architecture and its flow in Django.

MVT stands for **Model-View-Template**. It is the architecture used by Django to organize an application.

- **Model:** Handles database operations and defines the structure of the data.
- **View:** Contains application logic, processes requests, interacts with models, and returns responses.
- **Template:** Handles the presentation layer and displays data using HTML.

**Flow of MVT:**

1. The user sends a request through the browser.
2. Django's URL dispatcher matches the requested URL.
3. The corresponding View is executed.
4. The View interacts with the Model if database operations are required.
5. The View sends data to the Template.
6. The Template generates HTML.
7. Django returns the HTTP response to the browser.

## 5. What is `bulk_create()` in Django?

`bulk_create()` is a Django ORM method used to create multiple database records with a single query instead of creating each record individually.

Example:

```python
Question.objects.bulk_create([
    Question(question_text="First question"),
    Question(question_text="Second question"),
    Question(question_text="Third question"),
])
```

**Advantages:**
- Reduces the number of database queries.
- Improves performance when inserting large amounts of data.
- Makes bulk insertion easier.

Note: `bulk_create()` does not call each model's `save()` method or trigger normal `pre_save` and `post_save` signals.

## 6. Does an HTML form support the PUT method?

No. HTML forms natively support only two HTTP methods:

- **GET:** Sends form data through the URL.
- **POST:** Sends form data in the request body.

HTML forms do not directly support PUT, PATCH, or DELETE methods.

If we need to use PUT, we can use JavaScript's `fetch()` API.

Example:

```javascript
fetch("/update/", {
    method: "PUT",
    body: JSON.stringify({ name: "John" }),
    headers: {
        "Content-Type": "application/json"
    }
});
```

## 7. What does HTTP status code 403 represent?

HTTP status code **403 Forbidden** means the server understood the request but refuses to authorize it.

It usually occurs when:
- The user does not have sufficient permissions.
- The user is not allowed to access a particular resource.
- A security restriction prevents access.

In Django, a 403 response can occur when CSRF verification fails or when a user does not have the required permissions.

## 8. What is the difference between CharField and TextField in Django?

Both `CharField` and `TextField` are used to store text in a database, but they are intended for different purposes.

| CharField | TextField |
|---|---|
| Used for short text. | Used for large amounts of text. |
| Requires `max_length`. | Does not require `max_length`. |
| Commonly used for names, titles, and email addresses. | Commonly used for descriptions, comments, and articles. |
| Uses a text input widget by default in Django forms. | Uses a textarea widget by default in Django forms. |

Example:

```python
from django.db import models

class Question(models.Model):
    question_text = models.CharField(max_length=200)
    description = models.TextField()
```

## 9. What is the purpose of the templates folder in Django?

The `templates` folder stores HTML files used to display the user interface of a Django application.

Django uses its template engine to combine HTML with dynamic data passed from views.

Example folder structure:

```text
polls/
    templates/
        polls/
            index.html
            detail.html
            results.html
```

In a view, we can render a template using:

```python
from django.shortcuts import render

def index(request):
    return render(request, "polls/index.html")
```

## 10. How can we extend a parent template in another template in Django?

Django provides the `{% extends %}` template tag to inherit the structure and content of a parent template.

We can use `{% block %}` and `{% endblock %}` to define sections that child templates can override.

**Parent template (`base.html`):**

```html
<!DOCTYPE html>
<html>
<head>
    <title>{% block title %}My Website{% endblock %}</title>
</head>
<body>
    <h1>Welcome</h1>

    {% block content %}
    {% endblock %}
</body>
</html>
```

**Child template (`home.html`):**

```html
{% extends "base.html" %}

{% block title %}
Home Page
{% endblock %}

{% block content %}
<p>Welcome to the home page.</p>
{% endblock %}
```

The child template inherits the parent template's structure and replaces the defined blocks with its own content.

## 11. How can we define custom fields in Django?

Django allows us to create custom model fields by creating a Python class that inherits from `models.Field` or one of its existing field classes.

We can customize how the field stores, validates, and handles data.

Example:

```python
from django.db import models

class CustomField(models.CharField):
    description = "A custom text field"

    def __init__(self, *args, **kwargs):
        kwargs.setdefault("max_length", 100)
        super().__init__(*args, **kwargs)
```

We can then use our custom field inside a model:

```python
class Student(models.Model):
    name = CustomField()
```

For common requirements, Django's built-in model fields should be preferred. Custom fields are useful when we need specialized behavior.

## 12. How do we create a superuser in Django?

A superuser is an administrator account that has full permissions to manage the Django application through the Django Admin interface.

We can create a superuser using the following command:

```bash
python manage.py createsuperuser
```

Django will ask for:
- Username
- Email address
- Password
- Password confirmation

After creating the superuser, we can start the development server:

```bash
python manage.py runserver
```

Then visit:

```text
http://127.0.0.1:8000/admin/
```

Log in using the superuser credentials.

## 13. What is the purpose of the `reverse()` function in Django?

The `reverse()` function is used to generate a URL from a URL pattern's name instead of hardcoding the URL.

It helps us maintain URLs easily because if a URL pattern changes, we do not need to update every place where that URL is used.

Example:

**urls.py:**

```python
from django.urls import path
from . import views

app_name = "polls"

urlpatterns = [
    path("", views.index, name="index"),
    path("<int:question_id>/", views.detail, name="detail"),
]
```

**views.py:**

```python
from django.urls import reverse

url = reverse("polls:detail", args=[5])
```

Output:

```text
/polls/5/
```

Here, `polls:detail` refers to the URL pattern named `detail` inside the `polls` application.

## 14. What is the difference between a module and a method in Python?

A **module** is a Python file (`.py`) that contains Python code, such as functions, classes, and variables.

A **method** is a function defined inside a class that usually operates on an instance or the class itself.

**Example of a module:**

`calculator.py`

```python
def add(a, b):
    return a + b
```

We can import this module into another Python file:

```python
import calculator

print(calculator.add(10, 20))
```

**Example of a method:**

```python
class Calculator:
    def add(self, a, b):
        return a + b

calculator = Calculator()

print(calculator.add(10, 20))
```

**Main difference:**

- Module: A Python file used to organize and reuse code.
- Method: A function defined inside a class.
