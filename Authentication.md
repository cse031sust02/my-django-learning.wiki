## Overview

Django comes with a user authentication system which handles both authentication and authorization.

To Use Django Auth System, We need to use the related APPS and MIDDLEWARES provided by Django.

The auth system consists of:
- Users
- Permissions: Binary (yes/no) flags designating whether a user may perform a certain task.
- Groups: A generic way of applying labels and permissions to more than one user.
- A configurable password hashing system
- Forms and view tools for logging in users, or restricting content
- A pluggable backend system

It is possible to customize authentication in Django

### Getting started with Authentication  

The easiest way to get started with authentication is to include the provided URLconf in django.contrib.auth.urls in our own URLconf.

```
urlpatterns = [
	path('accounts/', include('django.contrib.auth.urls')),
]
```

This will include the following URL patterns:

```
accounts/login/ [name='login']
accounts/logout/ [name='logout']
accounts/password_change/ [name='password_change']
accounts/password_change/done/ [name='password_change_done']
accounts/password_reset/ [name='password_reset']
accounts/password_reset/done/ [name='password_reset_done']
accounts/reset/<uidb64>/<token>/ [name='password_reset_confirm']
accounts/reset/done/ [name='password_reset_complete']
```

We just need to make the templates to make the urls work.

### Basic Authentication methods
 
- create users : use the `create_user()` helper
- authenticate : use the `authenticate()` function to verify a set of credentials
- login : attach the authenticated user to current session using the `login()` function
- restrict/limit access :
	- the raw way :
		```
		if request.user.is_authenticated:
		    # Do something for authenticated users.
		```
	- using decorators : 
		- use **login_required** decorator in our views to restrict unauthenticated users
		- use **permission_required** decorator in our views to restrict unauthorized users
- logout : logout a user using the logout() function. session data is cleaned out.

### Architecture

The user authentication system we discussed above that Django comes with by default is a cookie session based authentication system. It only works with the traditional HTML request-response cycle.

![Session-Cookie Authentication](https://raw.githubusercontent.com/cse031sust02/my-django-learning/master/diagrams/cookie-session-based-auth.png)

By default, Django uses sessions for authentication. Sessions are stored as cookies. These sessions, along with some built-in middleware and request objects, ensure that there is a user available on every request. The user can be accessed as "request.user" When the user is logged in, request.user is an instance of the User class. When they're logged out, request.user is an instance of the AnonymousUser class. Whether the user is authenticated or not, request.user will always exist.

When the client and the server will be running at different locations (such as different ports), We will not be allowing external domains access to our cookies (because of CORS and CSRF). So we have to find another alternative solution to using sessions.

## Source : 
- [Official Doc](https://docs.djangoproject.com/en/stable/topics/auth)