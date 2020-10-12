## Overview
To design URLs for an app, We need to create a Python module informally called a URLconf (URL configuration). This module is pure Python code and is a mapping between URL path expressions to Python functions (our views).


## How Django processes a request 

When a user requests a page from any Django-powered site, this is the algorithm the system follows to determine which Python code to execute:
- Django determines the root URLconf(URL configuration) module to use (ROOT_URLCONF@settings.py)
- Django loads that Python module (ie. your_project.url.py) and looks for the variable 'urlpatterns'
- Django runs through each URL pattern, in order, and stops at the first one that matches the requested URL
- Once one of the URL patterns matches, Django imports and calls the given view, which is a simple Python function (or a class-based view). The view gets passed the following arguments:
  - An instance of HttpRequest.
  - If the matched URL pattern returned no named groups, then the matches from the regular expression are provided as positional arguments.
  - The keyword arguments are made up of any named parts matched by the path expression, overridden by any arguments specified in the optional kwargs argument to django.urls.path() or django.urls.re_path()
- If no URL pattern matches, or if an exception is raised during any point in this process, Django invokes an appropriate error-handling view.


## More

- urlpatterns should be a sequence of path() and/or re_path() instances. If the paths and converters syntax isn’t sufficient for defining your URL patterns, you can also use regular expressions. To do so, use re_path() instead of path(). 
```
urlpatterns = [
    path('articles/2003/', views.special_case_2003),
    re_path(r'^articles/(?P<year>[0-9]{4})/$', views.year_archive)
]
```

- urlpatterns can “include” other URLconf modules
```
urlpatterns = [
    # ... snip ...
    path('community/', include('aggregator.urls')),
    path('contact/', include('contact.urls')),
    # ... snip ...
]
```

- The URLconf doesn’t look at the request method. In other words, all request methods – POST, GET, HEAD, etc. – will be routed to the same function for the same URL.

*Source* : [official doc](https://docs.djangoproject.com/en/stable/topics/http/urls/)