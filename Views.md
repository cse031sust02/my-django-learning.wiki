# Django Views

As stated in the [Django Documentation](https://docs.djangoproject.com/en/3.0/topics/http/views/), A view is a Python function that takes a Web request and returns a Web response. This response can be the HTML contents of a Web page, or a redirect, or a 404 error, or an XML document, or an image . . . or anything, really.

Each view is responsible for doing **one** of two things: 
- Returning an HttpResponse* object containing the content for the requested page
- Raising an exception such as Http404
> *Django includes a number of HttpResponse subclasses that handle different types of HTTP responses. Such as: HttpResponseRedirect, HttpResponseNotFound (404), HttpResponseServerError (500), JsonResponse etc

Views are represented by either a Python function, or a method of a Python class. In the early days of Django, there were only function-based views, now we have class-based views too.

Views should have access to a *request* object – which stores metadata about the current request. The object should be passed directly to a view function, rather than the view function having to access the request data from a global variable.

