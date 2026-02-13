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

# GITIGNORE FILE FOR DJANGO

```
.gitignore
```

And paste this in:

```
# Byte-compiled / optimized / DLL files
__pycache__/
*.py[cod]
*$py.class

# Virtual environment
venv/
env/
ENV/
.venv/

# Django stuff
*.log
local_settings.py
db.sqlite3
db.sqlite3-journal

# Media & static files (if collected)
media/
staticfiles/

# Environment variables
.env
.env.*

# VS Code
.vscode/

# PyCharm
.idea/

# Mac
.DS_Store

# Windows
Thumbs.db

# Python packaging
*.egg-info/
dist/
build/

# Migrations (optional - usually you DO commit these)
# */migrations/*
# !*/migrations/__init__.py

# Testing
.coverage
htmlcov/
.pytest_cache/

# mypy
.mypy_cache/

# node (if using React frontend)
node_modules/
```

---

# Important Notes

### ❗ Do NOT ignore migrations (usually)

You normally commit them.
Only ignore if it’s a personal experimental project.

### ❗ Never commit:

* `.env`
* `db.sqlite3` (for production apps)
* Virtual environment folders
