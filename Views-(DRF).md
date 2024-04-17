# Django REST Framework Generic Views:

## When to Use:
- For building RESTful APIs with features like pagination, filtering, authentication, and permission handling.
- When you need more control and flexibility over serialization and response formats.
- If you're building a complex API where you need advanced features provided by DRF's generic views.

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