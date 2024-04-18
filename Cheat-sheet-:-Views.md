# Function-based Views
They are pure Python functions. They receive a request object and return an HttpResponse object.

**example**
```python
from django.http import HttpResponse

def page(request):
    html = "<html><body>This is blog page</body></html>"
    return HttpResponse(html)
```

### Function-based generic view (*deprecated*): 
Early in Django's development, common patterns in view development were identified. Function-based generic views were introduced to abstract these patterns and simplify view development for common cases. It was [deprecated in Django 1.3](https://docs.djangoproject.com/en/4.2/releases/1.3/#function-based-generic-views)

# Class-based Views
Django provides a set of classes that can be used as views. There are three base views (View, RedirectView, RedirectView) that offer much of the functionality needed for Django views.

#### example
```python
from django.http import HttpResponse
from django.views import View

class GreetingView(View):
    greeting = "Good Day"

    def get(self, request):
        return HttpResponse(self.greeting)
```

### Class-based generic view: 
They are built off of class based Base views (View, RedirectView, RedirectView), and were developed to address the common use cases in a Web application (such as creating new objects, form handling, list views, pagination and so on).

#### example
```python
from django.views.generic import ListView
from books.models import Publisher

class PublisherList(ListView):
    model = Publisher
    context_object_name = 'my_favorite_publishers'
```

---

# Django REST Framework (DRF)

## Function-based Views (DRF)
DRF provides a set of simple decorators (such as `@api_view`) that wrap function based views to ensure they receive an instance of Request (rather than the usual Django HttpRequest) and allows them to return a Response (instead of a Django HttpResponse)

#### example
```python
from rest_framework.decorators import api_view
from rest_framework.response import Response

@api_view(['GET', 'POST'])
def hello_world(request):
    if request.method == 'POST':
        return Response({"message": "Got some data!", "data": request.data})
    return Response({"message": "Hello, world!"})
```

## Class-based Views (DRF)
REST Framework introduces the APIView class, which is subclassed from Django's View class. It's similar to Django's View class but with a few differences.

#### example
```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status

class YourAPIView(APIView):
    def get(self, request):
        # Your GET logic here
        return Response(data, status=status.HTTP_200_OK)
```

### Generic Views (DRF)
These are provided by REST Framework and allow us to quickly build API views that map closely to our database models

#### example
```python
from rest_framework.generics import ListAPIView
from .serializers import YourModelSerializer
from .models import YourModel

class YourModelListView(ListAPIView):
    queryset = YourModel.objects.all()
    serializer_class = YourModelSerializer
```