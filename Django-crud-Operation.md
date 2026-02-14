<p>We’ll use this simple model:</p><pre><code class="language-python"># models.py
from django.db import models

class Product(models.Model):
    name = models.CharField(max_length=200)
    price = models.DecimalField(max_digits=10, decimal_places=2)
</code></pre><p>And serializer:</p><pre><code class="language-python"># serializers.py
from rest_framework import serializers
from .models import Product

class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = '__all__'
</code></pre><hr><h1>🔹 1️⃣ Using APIView (Manual Control)</h1><p>You write everything yourself.</p><h2>views.py</h2><pre><code class="language-python">from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from .models import Product
from .serializers import ProductSerializer


class ProductListCreateAPIView(APIView):

    # GET → list all products
    def get(self, request):
        products = Product.objects.all()
        serializer = ProductSerializer(products, many=True)
        return Response(serializer.data)

    # POST → create new product
    def post(self, request):
        serializer = ProductSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)


class ProductDetailAPIView(APIView):

    def get_object(self, pk):
        return Product.objects.get(pk=pk)

    # GET → single product
    def get(self, request, pk):
        product = self.get_object(pk)
        serializer = ProductSerializer(product)
        return Response(serializer.data)

    # PUT → update
    def put(self, request, pk):
        product = self.get_object(pk)
        serializer = ProductSerializer(product, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    # DELETE
    def delete(self, request, pk):
        product = self.get_object(pk)
        product.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)
</code></pre><h2>urls.py</h2><pre><code class="language-python">from django.urls import path
from .views import ProductListCreateAPIView, ProductDetailAPIView

urlpatterns = [
    path('products/', ProductListCreateAPIView.as_view()),
    path('products/&lt;int:pk&gt;/', ProductDetailAPIView.as_view()),
]
</code></pre><h3>🧠 What’s Happening?</h3><ul><li><p>You manually define every HTTP method.</p></li><li><p>Full control.</p></li><li><p>More code.</p></li><li><p>Good for custom logic.</p></li></ul><hr><h1>🔹 2️⃣ Using ModelViewSet (Automatic CRUD)</h1><p>Now look how short this becomes.</p><h2>views.py</h2><pre><code class="language-python">from rest_framework.viewsets import ModelViewSet
from .models import Product
from .serializers import ProductSerializer


class ProductViewSet(ModelViewSet):
    queryset = Product.objects.all()
    serializer_class = ProductSerializer
</code></pre><h2>urls.py</h2><pre><code class="language-python">from django.urls import path, include
from rest_framework.routers import DefaultRouter
from .views import ProductViewSet

router = DefaultRouter()
router.register('products', ProductViewSet)

urlpatterns = [
    path('', include(router.urls)),
]
</code></pre><p>That’s it. 😄</p><hr><h1>🔥 Side-by-Side Comparison</h1>
APIView | ModelViewSet
-- | --
More code | Very little code
Full manual control | Automatic CRUD
You define get/post/put/delete | Already implemented
No router required | Uses router
Best for custom APIs | Best for standard CRUD

<hr><h1>🧠 When Should You Use Each?</h1><p>Use <strong>APIView</strong> when:</p><ul><li><p>Complex business logic</p></li><li><p>Custom workflows</p></li><li><p>Very different behavior per endpoint</p></li></ul><p>Use <strong>ModelViewSet</strong> when:</p><ul><li><p>Standard CRUD</p></li><li><p>Fast development</p></li><li><p>Clean &amp; maintainable code</p></li></ul><hr><p>If you're learning?</p><p>👉 Start with APIView to understand what's happening.<br>👉 Use ModelViewSet in real projects to save time.</p><p>Want me to also show <code inline="">GenericAPIView + Mixins</code> (the middle ground)? That’s where senior devs usually live.</p></body></html>