# Django Views

src : https://docs.djangoproject.com/en/3.0

As stated in the [Django Documentation](https://docs.djangoproject.com/en/3.0/topics/http/views/), A view is a Python function that takes a Web request and returns a Web response. This response can be the HTML contents of a Web page, or a redirect, or a 404 error, or an XML document, or an image . . . or anything, really.

Each view is responsible for doing **one** of two things: 
- Returning an HttpResponse* object containing the content for the requested page
- Raising an exception such as Http404
> *Django includes a number of HttpResponse subclasses that handle different types of HTTP responses. Such as: HttpResponseRedirect, HttpResponseNotFound (404), HttpResponseServerError (500), JsonResponse etc

Views are represented by either a Python function, or a method of a Python class. In the early days of Django, there were only function-based views (FBVs), then added class-based views (CBVs).

Django’s views have three requirements:
- They are callable. A view can be either function or a class-based view. CBVs inherit the method as_view() which uses a dispatch() method to call the appropriate method depending on the HTTP verb (get, post, etc)
- They must accept an HttpRequest object as its first positional argument
- They must return an HttpResponse object or raise an exception.

Views should have access to a *request* object – which stores metadata about the current request. The object should be passed directly to a view function, rather than the view function having to access the request data from a global variable.

---

## Function Based Views

Function based views are written using a python function which receives the *request* object and returns an HttpResponse Object.

```python
[urls.py]
from django.urls import path

from . import views

urlpatterns = [
    path('articles/', views.artcile_list, name='article-list')
]
```

```python
[views.py]
from rest_framework import status
from rest_framework.decorators import api_view
from rest_framework.response import Response

from .models import Article
from .serializers import ArticleSerializer


@api_view(['GET', 'POST'])
def artcile_list(request):
    """
    List all articles, or create a new article.
    """
    if request.method == 'GET':
        Articles = Article.objects.all()
        serializer = ArticleSerializer(Articles, many=True)
        return Response(serializer.data)

    elif request.method == 'POST':
        serializer = ArticleSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
```

#### Function based generic views

Early on it was recognized that there were common idioms and patterns found in view development. Function-based generic views were introduced to abstract these patterns and ease view development for the common cases.

The problem with function-based generic views is that while they covered the simple cases well, there was no way to extend or customize them beyond some configuration options, limiting their usefulness in many real-world applications.

Src : [Django Docs](https://docs.djangoproject.com/en/3.0/topics/class-based-views/intro/#the-relationship-and-history-of-generic-views-class-based-views-and-class-based-generic-views)

---

## Class Based Views

Views can be more than just a function, and Django provides an example of some classes which can be used as views. Class-based generic views [were created](https://docs.djangoproject.com/en/3.0/topics/class-based-views/intro/#the-relationship-and-history-of-generic-views-class-based-views-and-class-based-generic-views) with the same objective as function-based generic views, to make view development easier. 

Class-based views do not replace function-based views, but have certain differences and advantages when compared to function-based views:
- Organization of code related to specific HTTP methods (GET, POST, etc.) can be addressed by separate methods instead of conditional branching.
- Object oriented techniques such as mixins (multiple inheritance) can be used to factor code into reusable components.

At its core, a class-based view allows us to respond to different HTTP request methods with different class instance methods, instead of with conditionally branching code inside a single view function.

HTTP GET in a view function:
```python
from django.http import HttpResponse

def my_view(request):
    if request.method == 'GET':
        # <view logic>
        return HttpResponse('result')
```

HTTP GET In a class-based view:
```python
from django.http import HttpResponse
from django.views import View

class MyView(View):
    def get(self, request):
        # <view logic>
        return HttpResponse('result')
```

Note that, views are always functions. Even class-based views. When we add them to the URL conf using the View.as_view() class method, it returns a function. Because Django’s URL resolver expects to send the request and associated arguments to a callable function, not a class.

```python
# urls.py
from django.urls import path
from myapp.views import MyView

urlpatterns = [
    path('about/', MyView.as_view()),
]
```

#### Base views

There are 3 Base views which provide much of the functionality needed to create Django views:
- View : View class is the the master class-based base view. All other class-based views inherit from this base class. It handles linking the view into the URLs, HTTP method dispatching and other common features. 
- RedirectView : RedirectView provides a HTTP redirect
- TemplateView : TemplateView extends the base class to make it also render a template. 

These base views may not provide all the capabilities required for projects, in which case there are Mixins which extend what base views can do. Here is the list of other [built in class-based views](https://docs.djangoproject.com/en/3.0/ref/class-based-views/ ). Also [this site](http://ccbv.co.uk/) is good to discover each of Django's class-based generic views. 

While a minimal class-based view does not require any class attributes to perform its job, class attributes are useful in many class-based designs. 

```python
from django.http import HttpResponse
from django.views import View

class GreetingView(View):
    greeting = "Good Day"

    def get(self, request):
        return HttpResponse(self.greeting)
```

#### Generic Views

The generic class-based-views was introduced to address the common use cases in a Web application, such as creating new objects, form handling, list views, pagination, archive views and so on.

Django’s generic views are built off of those base views, and were developed to address the common use cases in a Web application, such as creating new objects, form handling, list views, pagination and so on. We can quickly write common views using generic views without having to repeat ourself.

example :
```python
	# views.py
	from django.views.generic import ListView
	from books.models import Publisher

	class PublisherList(ListView):
	    model = Publisher
	    context_object_name = 'my_favorite_publishers'
```

> All the cool features of generic views come from changing the attributes set on the generic view. Most generic views require the *queryset* key, which is a QuerySet instance.


#### *Function-based* vs *Class-based* Generic Views

Function-based generic views were introduced to abstract the common idioms and patterns and ease view development for the common cases. But the problem with function-based generic views is that while they covered the simple cases well, there was no way to extend or customize them beyond some configuration options, limiting their usefulness in many real-world applications. Class-based generic views were created with the same objective as function-based generic views, to make view development easier. However, the way the solution is implemented, through the use of mixins, provides a toolkit that results in class-based generic views being more extensible and flexible than their function-based counterparts.

> All the function-based generic views that existed in Django 1.2 have analogs as class-based generic views in Django 1.3 - [Django Docs](https://django.readthedocs.io/en/1.4.X/topics/generic-views-migration.html)

---

## Summary

In the beginning there was only function based view. Function-based generic views were introduced to abstract common idioms and patterns found in view development and ease view development for the common cases. But they covered the simple cases only. There was no way to extend or customize. Class-based generic views were created with the same objective as function-based generic views, to make view development easier. Class-based generic views are more extensible and flexible than their function-based counterparts.

---

## References

- https://www.youtube.com/watch?v=uPRabryhv5k
- https://www.youtube.com/watch?v=oA60bl_HFIk
- https://www.youtube.com/playlist?list=PLOLrQ9Pn6caxNb9eFZJ6LfY29nZkKmmXT
- https://medium.com/@ksarthak4ever/django-class-based-views-vs-function-based-view-e74b47b2e41b