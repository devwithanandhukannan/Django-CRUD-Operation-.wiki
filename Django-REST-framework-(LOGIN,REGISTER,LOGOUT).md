We’ll build a simple login system using:

* Django
* Django REST framework

No JWT. Just session authentication.


# STEP 1 — Install DRF

```bash
pip install djangorestframework
```

In `settings.py`:

```python
INSTALLED_APPS = [
    ...
    'rest_framework',
]
```

---

# 🧠 What We’ll Build

✅ Register API
✅ Login API
✅ Logout API
✅ Profile API (only works if logged in)

---

# 🧩 STEP 2 — Serializer

`users/serializers.py`

```python
from django.contrib.auth.models import User
from rest_framework import serializers


class RegisterSerializer(serializers.ModelSerializer):
    password = serializers.CharField(write_only=True)

    class Meta:
        model = User // tell which model need to take 
        fields = ['id', 'username', 'email', 'password'] // what all field we want 

    def create(self, validated_data):
        user = User.objects.create_user(
            username=validated_data['username'],
            email=validated_data['email'],
            password=validated_data['password']
        )
        return user


class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ['id', 'username', 'email']
```

---

# 🧩 STEP 3 — Views (Session-Based Login)

`users/views.py`

```python
from django.contrib.auth import authenticate, login, logout
from django.contrib.auth.models import User
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status, permissions
from .serializers import RegisterSerializer, UserSerializer


# Register
class RegisterView(APIView):
    permission_classes = [permissions.AllowAny]

    def post(self, request):
        serializer = RegisterSerializer(data=request.data)

        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=201)

        return Response(serializer.errors, status=400)


# Login
class LoginView(APIView):
    permission_classes = [permissions.AllowAny]

    def post(self, request):
        username = request.data.get("username")
        password = request.data.get("password")

        user = authenticate(username=username, password=password)

        if user is not None:
            login(request, user)  # creates session
            return Response({"message": "Login successful"})
        else:
            return Response(
                {"error": "Invalid credentials"},
                status=status.HTTP_401_UNAUTHORIZED
            )


# Logout
class LogoutView(APIView):
    def post(self, request):
        logout(request)
        return Response({"message": "Logged out successfully"})


# Profile (Protected)
class ProfileView(APIView):
    permission_classes = [permissions.IsAuthenticated]

    def get(self, request):
        serializer = UserSerializer(request.user)
        return Response(serializer.data)
```

---

# 🛣 STEP 4 — URLs

`users/urls.py`

```python
from django.urls import path
from .views import RegisterView, LoginView, LogoutView, ProfileView

urlpatterns = [
    path('register/', RegisterView.as_view()),
    path('login/', LoginView.as_view()),
    path('logout/', LogoutView.as_view()),
    path('profile/', ProfileView.as_view()),
]
```

Main `urls.py`:

```python
path('api/', include('users.urls')),
```

---

# 🔐 How This Works

When user logs in:

```python
login(request, user)
```

Django creates a **session ID**
→ Stored in browser cookie
→ Automatically sent with every request

No token needed.

---

# 🧪 Test in Postman

### Register

POST `/api/register/`

```json
{
  "username": "john",
  "email": "john@gmail.com",
  "password": "123456"
}
```

---

### Login

POST `/api/login/`

```json
{
  "username": "john",
  "password": "123456"
}
```

Postman will now store a session cookie automatically.

---

### Access Profile

GET `/api/profile/`

If logged in → you see user data
If not → 403 error

---

# 🧠 Important Understanding

This works great if:

* Frontend and backend are on same domain
* You're using Django templates
* You don’t need mobile support

But for React on different port (localhost:3000)
→ You’ll need CORS + credentials setup
→ Or JWT (cleaner for SPA apps)

