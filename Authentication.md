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

## Getting started with Authentication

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

## Architecture

The user authentication system we discussed above that Django comes with by default is a cookie session based authentication system. It only works with the traditional HTML request-response cycle.

![Session-Cookie Authentication](https://raw.githubusercontent.com/cse031sust02/my-django-learning/master/diagrams/cookie-session-based-auth.png)

By default, Django uses sessions for authentication. Sessions are stored as cookies. These sessions, along with some built-in middleware and request objects, ensure that there is a user available on every request. The user can be accessed as "request.user" When the user is logged in, request.user is an instance of the User class. When they're logged out, request.user is an instance of the AnonymousUser class. Whether the user is authenticated or not, request.user will always exist.

When the client and the server will be running at different locations (such as different ports), We will not be allowing external domains access to our cookies (because of CORS and CSRF). So we have to find another alternative solution to using sessions.

## Default Configuration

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
- change password : change a user's password programmatically using `set_password()` function
- logout : logout a user using the logout() function. session data is cleaned out.

#### Limiting access to logged-in users

Django provide `request.user` attribute on every request which represents the current user. If the current user has not logged in, this attribute will be set to an instance of **AnonymousUser**, otherwise it will be an instance of **User**.

The `is_authenticated` property allows us to determine if a user has successfully logged in and is currently authenticated. This is particularly useful when we want to restrict access to certain views or resources to authenticated users only.

```python
def my_view(request):
    if request.user.is_authenticated:
        # Do something for authenticated users
        ...
    else:
        # Do something for anonymous users
        ...
```

We can also use `login_required` and `permission_required` decorators in our views to restrict unauthenticated and unauthorized users

When using class-based views, you can achieve the same behavior as with login_required by using the `LoginRequiredMixin`.

## Customization

Customizing the default authentication system in Django allows you to tailor user authentication and management to fit the specific needs of your application. This customization can range from simple modifications, like adding fields to the user model, to more complex changes, such as creating custom authentication backends. 

### Custom User Model:
One of the most common customization is to create a custom user model. Django strongly recommends doing this at the start of your project if you anticipate needing to change the user model. You can [extend](https://docs.djangoproject.com/en/4.2/topics/auth/customizing/#extending-user) the default User model, or [substitute](https://docs.djangoproject.com/en/4.2/topics/auth/customizing/#auth-custom-user) a completely customized model.

#### Creating a Custom User Model
  
1. Sub-classing AbstractUser:

The simplest way is to subclass AbstractUser and add your custom fields

```python
from django.contrib.auth.models import AbstractUser
from django.db import models

class CustomUser(AbstractUser):
    phone_number = models.CharField(max_length=15, blank=True, null=True)
```

2. Sub-classing AbstractBaseUser:
For more control, subclass AbstractBaseUser. This approach requires defining a few additional methods and fields.

```python
from django.contrib.auth.models import AbstractBaseUser, BaseUserManager
from django.db import models

class CustomUserManager(BaseUserManager):
    def create_user(self, email, password=None, **extra_fields):
        if not email:
            raise ValueError('The Email field must be set')
        email = self.normalize_email(email)
        user = self.model(email=email, **extra_fields)
        user.set_password(password)
        user.save(using=self._db)
        return user

    def create_superuser(self, email, password=None, **extra_fields):
        extra_fields.setdefault('is_staff', True)
        extra_fields.setdefault('is_superuser', True)

        if extra_fields.get('is_staff') is not True:
            raise ValueError('Superuser must have is_staff=True.')
        if extra_fields.get('is_superuser') is not True:
            raise ValueError('Superuser must have is_superuser=True.')

        return self.create_user(email, password, **extra_fields)

class CustomUser(AbstractBaseUser):
    email = models.EmailField(unique=True)
    first_name = models.CharField(max_length=30)
    last_name = models.CharField(max_length=30)
    phone_number = models.CharField(max_length=15, blank=True, null=True)
    is_active = models.BooleanField(default=True)
    is_staff = models.BooleanField(default=False)

    objects = CustomUserManager()

    USERNAME_FIELD = 'email'
    REQUIRED_FIELDS = ['first_name', 'last_name']

    def __str__(self):
        return self.email
```

Update your settings.py to point to the new user model.

```python
AUTH_USER_MODEL = 'myapp.CustomUser'
```

#### Custom Authentication Backends
If you need to authenticate users in a non-standard way (e.g., using email instead of username), you can create a custom authentication backend.

1. Define the Backend:

```python
from django.contrib.auth.backends import BaseBackend
from django.contrib.auth import get_user_model

class EmailBackend(BaseBackend):
    def authenticate(self, request, email=None, password=None, **kwargs):
        User = get_user_model()
        try:
            user = User.objects.get(email=email)
        except User.DoesNotExist:
            return None
        if user.check_password(password):
            return user
        return None

    def get_user(self, user_id):
        User = get_user_model()
        try:
            return User.objects.get(pk=user_id)
        except User.DoesNotExist:
            return None
```

1. Update Settings:

Add the custom backend to your AUTHENTICATION_BACKENDS in settings.py.

```python
AUTHENTICATION_BACKENDS = [
    'myapp.backends.EmailBackend',
    'django.contrib.auth.backends.ModelBackend',
]
```


## Source : 
- [User authentication in Django](https://docs.djangoproject.com/en/stable/topics/auth)
- [Customizing authentication in Django](https://docs.djangoproject.com/en/stable/topics/auth/customizing/#auth-custom-user)