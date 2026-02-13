#  Step 1 — Install MySQL Driver

Django needs a connector.

Install this:

```bash
pip install mysqlclient
```

⚠️ If `mysqlclient` gives issues (Windows sometimes), use:

```bash
pip install PyMySQL
```

(I’ll show both setups below.)

---

# 🗄 Step 2 — Create Database in MySQL

Login to MySQL:

```sql
CREATE DATABASE myproject_db;
```

Optional: create user:

```sql
CREATE USER 'myuser'@'localhost' IDENTIFIED BY 'mypassword';
GRANT ALL PRIVILEGES ON myproject_db.* TO 'myuser'@'localhost';
FLUSH PRIVILEGES;
```

---

# ⚙️ Step 3 — Update `settings.py`

Replace the default SQLite section:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'myproject_db',
        'USER': 'myuser',
        'PASSWORD': 'mypassword',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

That’s it.

---

# 🚀 Step 4 — Run Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

If no errors — you’re connected to MySQL 🎉

---

# 🔧 If Using PyMySQL Instead

If you installed PyMySQL instead of mysqlclient:

```bash
pip install pymysql
```

Then add this inside your project’s `__init__.py`:

```python
import pymysql
pymysql.install_as_MySQLdb()
```

Then same `DATABASES` config.

---

# 🔐 Bonus (Best Practice with .env)

Instead of hardcoding credentials:

Install:

```bash
pip install python-decouple
```

`.env` file: (inside the project folder)

```
DB_NAME=myproject_db
DB_USER=myuser
DB_PASSWORD=mypassword
```

Then in `settings.py`:

```python
from decouple import config

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': config('DB_NAME'),
        'USER': config('DB_USER'),
        'PASSWORD': config('DB_PASSWORD'),
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

Much cleaner and safer.

---

# 🧠 Common Errors

If you see:

> mysqlclient not found
> → Install MySQL server + development headers

If you see:

> Access denied
> → Check username/password

If you see:

> Can't connect
> → Make sure MySQL service is running

