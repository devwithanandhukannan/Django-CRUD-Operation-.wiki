
Let’s say:

* A **Category** can have many **Products**
* Each **Product** belongs to one **Category**

### 1️⃣ Define your models

```python
from django.db import models

class Category(models.Model):
    name = models.CharField(max_length=100)

    def __str__(self):
        return self.name


class Product(models.Model):
    name = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    category = models.ForeignKey(
        Category,
        on_delete=models.CASCADE,
        related_name='products'
    )

    def __str__(self):
        return self.name
```

---

## 🔑 Understanding `ForeignKey`

```python
models.ForeignKey(
    Category,
    on_delete=models.CASCADE,
    related_name='products'
)
```

### Important arguments:

### ✅ `Category`

The model you're linking to.

### ✅ `on_delete`

What happens when the referenced object is deleted.

Common options:

* `models.CASCADE` → delete related objects too
* `models.SET_NULL` → set to NULL (requires `null=True`)
* `models.PROTECT` → prevent deletion
* `models.SET_DEFAULT`
* `models.DO_NOTHING`

### ✅ `related_name`

Allows reverse access:

```python
category = Category.objects.get(id=1)
category.products.all()   # Access all products in this category
```

If you don’t define `related_name`, Django uses `product_set` by default.

---

## 🔄 Self-referencing ForeignKey

For hierarchical data (like categories inside categories):

```python
class Category(models.Model):
    name = models.CharField(max_length=100)
    parent = models.ForeignKey(
        'self',
        on_delete=models.CASCADE,
        null=True,
        blank=True,
        related_name='children'
    )
```

---

## 🧪 After Creating Models

Run:

```bash
python manage.py makemigrations
python manage.py migrate
```
