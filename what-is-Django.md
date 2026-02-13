# What Is Django?

Django is a **Python web framework**.

Translation:
It helps you build websites and web apps *without reinventing everything from scratch.*

Instead of writing:

* Login systems
* Admin panels
* Database connections
* Security protection

…Django gives you those out of the box.

It follows something called **MTV architecture**:

* **Model** → Database structure
* **Template** → What users see (HTML)
* **View** → Logic that connects them

---

# 🧠 Step 1: Install Django

First, make sure Python is installed:

```bash
python --version
```

Then install Django:

```bash
pip install django
```

Check version:

```bash
django-admin --version
```

Boom. You’re in.

---

# Step 2: Create Your First Project

```bash
django-admin startproject mysite
cd mysite
python manage.py runserver
```

Open your browser and go to:

```
http://127.0.0.1:8000/
```

If you see the Django rocket page, congrats 🎉 — you just launched your first server.

---

# 🏗 Step 3: Create Your First App

In Django:

* A **project** = entire website
* An **app** = a feature (blog, users, shop, etc.)

Create an app:

```bash
python manage.py startapp blog
```

Now register it in:

`mysite/settings.py`

Add:

```python
INSTALLED_APPS = [
    ...
    'blog',
]
```

---

# 📝 Step 4: Create a Simple View

In `blog/views.py`:

```python
from django.http import HttpResponse

def home(request):
    return HttpResponse("Hello world 🔥")
```

Now connect it to URLs.

In `blog/urls.py` (create this file):

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home),
]
```

Then connect it in `mysite/urls.py`:

```python
from django.urls import include, path

urlpatterns = [
    path('', include('blog.urls')),
]
```

Run server again and refresh browser.

You just built your first web page. That’s real backend development right there.

---

# 🗄 Step 5: Database + Models (Where Django Gets Powerful)

In `blog/models.py`:

```python
from django.db import models

class Post(models.Model):
    title = models.CharField(max_length=100)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title
```

Now run:

```bash
python manage.py makemigrations
python manage.py migrate
```

You just created a database table.

---

# 🔐 Step 6: Admin Panel (This Is Magic)

Create admin user:

```bash
python manage.py createsuperuser
```

Register model in `blog/admin.py`:

```python
from django.contrib import admin
from .models import Post

admin.site.register(Post)
```

Now visit:

```
http://127.0.0.1:8000/admin/
```

Log in.

You now have a working content management system.

No joke — this is why Django is powerful.
