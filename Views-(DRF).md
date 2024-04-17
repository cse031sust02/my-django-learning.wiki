REST framework allows us to work with both function based view and class based views.

# Function Based Views :

It provides a set of simple decorators that wrap your function based views to ensure they receive an instance of Request (rather than the usual Django HttpRequest) and allows them to return a Response (instead of a Django HttpResponse), and allow us to configure how the request is processed. 

By using simple decorators, such as @api_view, we can specify which HTTP methods our view should respond to.
example :
```python
@api_view(['GET', 'POST'])
def hello_world(request):
    if request.method == 'POST':
        return Response({"message": "Got some data!", "data": request.data})
    return Response({"message": "Hello, world!"})
```

For more details, refer to the [Function-Based Views documentation](https://www.django-rest-framework.org/api-guide/views/#function-based-views)


# Class Based Views :

REST framework provides an `APIView` class (subclassed from Django's View class). It's like the regular `View` class in Django, but with a few small differences

- Requests passed to the handler methods will be REST framework's `Request` instances, not Django's `HttpRequest` instances.
- Handler methods may return REST framework's `Response`, instead of Django's `HttpResponse`
- Incoming requests will be authenticated and appropriate permission and/or throttle checks will be run before dispatching the request to the handler method
...

For more details, refer to the [Class-Based Views documentation](https://www.django-rest-framework.org/api-guide/views/#class-based-views)

# Generic views

The generic views provided by REST framework allow us to quickly build API views that map closely to our database models. If the generic views don't suit the needs of your API, we can drop down to using the regular APIView class, or reuse the mixins and base classes used by the generic views to compose your own set of reusable generic views.

## When to Use:
- For building RESTful APIs with features like pagination, filtering, authentication, and permission handling.
- When we need more control and flexibility over serialization and response formats.
- If we're building a complex API where we need advanced features provided by DRF's generic views.

## Examples

### APIView:
- Note: Base class for DRF views.
- Example:
```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status

class YourAPIView(APIView):
    def get(self, request):
        # Your GET logic here
        return Response(data, status=status.HTTP_200_OK)
```

### GenericAPIView:
- Note: (Similar to APIView, but provides additional functionality)

### ListAPIView:
- Note: Extends GenericAPIView and provides list functionality for a queryset.
- Example:
```python

from rest_framework.generics import ListAPIView
from .serializers import YourModelSerializer
from .models import YourModel

class YourModelListView(ListAPIView):
    queryset = YourModel.objects.all()
    serializer_class = YourModelSerializer
```

### RetrieveAPIView:
- Note: Extends GenericAPIView and provides detail functionality for a single object.
- Example:
```python

from rest_framework.generics import RetrieveAPIView
from .serializers import YourModelSerializer
from .models import YourModel

class YourModelRetrieveView(RetrieveAPIView):
    queryset = YourModel.objects.all()
    serializer_class = YourModelSerializer
```

### CreateAPIView:
- Note: Extends GenericAPIView and provides create functionality for a single object.
- Example:
```python
from rest_framework.generics import CreateAPIView
from .serializers import YourModelSerializer

class YourModelCreateView(CreateAPIView):
    serializer_class = YourModelSerializer
```

### UpdateAPIView:
- Note: Extends GenericAPIView and provides update functionality for a single object.
- Example:
```python
from rest_framework.generics import UpdateAPIView
from .serializers import YourModelSerializer
from .models import YourModel

class YourModelUpdateView(UpdateAPIView):
    queryset = YourModel.objects.all()
    serializer_class = YourModelSerializer
```

### DestroyAPIView:
- Note: Extends GenericAPIView and provides delete functionality for a single object.
- Example:
```python
from rest_framework.generics import DestroyAPIView
from .models import YourModel

class YourModelDestroyView(DestroyAPIView):
    queryset = YourModel.objects.all()
```