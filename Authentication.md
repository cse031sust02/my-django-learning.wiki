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

### Architecture

The user authentication system we discussed above that Django comes with by default is a cookie session based authentication system. It only works with the traditional HTML request-response cycle.

![Session-Cookie Authentication](https://raw.githubusercontent.com/cse031sust02/my-django-learning/master/diagrams/cookie-session-based-auth.png)

By default, Django uses sessions for authentication. Sessions are stored as cookies. These sessions, along with some built-in middleware and request objects, ensure that there is a user available on every request. The user can be accessed as "request.user" When the user is logged in, request.user is an instance of the User class. When they're logged out, request.user is an instance of the AnonymousUser class. Whether the user is authenticated or not, request.user will always exist.

When the client and the server will be running at different locations (such as different ports), We will not be allowing external domains access to our cookies (because of CORS and CSRF). So we have to find another alternative solution to using sessions.

### Default Configuration

Django's authentication system is part of the django.contrib.auth package. When you create a new Django project, the authentication system is enabled by default.

#### Key Components
- User Model: Django provides a built-in user model (django.contrib.auth.models.User) that includes fields like username, password, email, first_name, last_name, etc.
- Authentication Views: Views for login, logout, and password management are included (LoginView, LogoutView, PasswordChangeView, etc.).
- Forms: Django provides forms for authentication tasks, such as AuthenticationForm, UserCreationForm, and PasswordChangeForm.
- Middleware: *AuthenticationMiddleware* and *SessionMiddleware* are included in the MIDDLEWARE setting to handle user sessions and authentication.

#### Basic Authentication methods
- create users : use the `create_user()` helper
- authenticate : use the `authenticate()` function to verify a set of credentials
- login : attach the authenticated user to current session using the `login()` function
- set_password() : change a user's password programmatically
- logout : logout a user using the logout() function. session data is cleaned out.
- restrict/limit access :
  - the raw way :
    ```
    if request.user.is_authenticated:
        # Do something for authenticated users.
    ```
  - using decorators : 
    - use **login_required** decorator in our views to restrict unauthenticated users
    - use **permission_required** decorator in our views to restrict unauthorized users

Django provide `request.user` attribute on every request which represents the current user. If the current user has not logged in, this attribute will be set to an instance of **AnonymousUser**, otherwise it will be an instance of **User**.

The *is_authenticated* property allows us to determine if a user has successfully logged in and is currently authenticated. This is particularly useful when we want to restrict access to certain views or resources to authenticated users only.

```python
def my_view(request):
    if request.user.is_authenticated:
        # Do something for authenticated users
        ...
    else:
        # Do something for anonymous users
        ...
```

### Customization

Customizing Django's authentication system allows you to tailor it to the specific needs of your project. Here are some common customizations:

#### a. Custom User Model:
Creating a custom user model is recommended if you need to extend or modify the default User model. This is done by subclassing AbstractBaseUser or AbstractUser.


## Source : 
- [Official Doc](https://docs.djangoproject.com/en/stable/topics/auth)
- [Customizing authentication in Django](https://docs.djangoproject.com/en/5.0/topics/auth/customizing/#auth-custom-user)