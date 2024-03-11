## Django at a glance 

When a Django webpage is displayed, the process goes something like this:

- user enters in a URL (i.e., http://example.com)
- the urls.py file identifies the proper URL route
- the views.py file associated with that URL route then handles the HTTP request and do necessary things (like specifies the proper template, deal with database model, do logical operations etc) and then sends back an HTTP response to the user

![django-flow](https://github.com/cse031sust02/my-django-learning/assets/12910423/29b4e641-a761-4c73-94ea-13327be87ff9)
> image src : https://djangoforbeginners.com/hello-world/

more details : https://docs.djangoproject.com/en/stable/intro/overview/#django-at-a-glance


## Install Django

The recommended way to install Django is to using pip. Instead of installing Django (or any other project specific packages) systemwide, it is more practical to install it in the virtual environment. I use pipenv for my projects.

```
$ pipenv install django
```


## Terminology : 

#### Django Project :
A Django Project is Python package which contains all the settings for an instance of Django. This would include database configuration, Django-specific options and application-specific settings. 

#### Django App :
Django apps are usually a Web applications that does something – e.g., a Weblog system, a database of public records or a small poll app. Applications include some combination of models, views, templates, template tags, static files, URLs, middleware, etc. Each application we write in Django consists of a Python package that follows a certain convention. Django comes with a utility that automatically generates the basic directory structure of an app, so we can focus on writing code rather than creating directories.

 > A project is a collection of configuration and apps for a particular website. A project can contain multiple apps. An app can be in multiple projects.

src : [official doc](https://docs.djangoproject.com/en/3.1/intro/tutorial01/#creating-the-polls-app)

more details : https://docs.djangoproject.com/en/3.1/ref/applications/#projects-and-applications


## Setting up a Django project

- create new project
```
$ django-admin startproject {My_Project_Name} .
```

- run the development server
```
$ python manage.py runserver
```


## Django Project Structure

The project Python package is defined primarily by a settings module, but it contains other things too.

The structure of the project package is as below : 

```
[my-project]/                <- project container
├── [My_Project_Name]/       <- Python package for the Django project
│      ├── __init__.py
│      ├── asgi.py
│      ├── settings.py
│      ├── urls.py
│      └── wsgi.py
└── manage.py
```

- asgi.py : An entry-point for ASGI-compatible web servers to serve this project
- settings.py : settings/configuration for this Django project
- urls.py : the root URL configuration of the project
- wsgi.py : An entry-point for WSGI-compatible web servers to serve this project
- manage.py : A command-line utility to interact with this Django project

src : [official doc](https://docs.djangoproject.com/en/3.1/intro/tutorial01/#creating-a-project)


## Creating a Django App 

- create new app
```
$ python manage.py startapp {My_APP_Name}
```

- add the new app in project's setting
```
settings.py
------------------

# Application definition

INSTALLED_APPS = [
    'django.contrib.admin',
    ...
    ...
    '{My_APP_Name}'
]
```

- setup database
  - create db models in models.py
  - run makemigrations and migrate command to create the database tables automatically
  - to add those models to django admin panel, register the models in admin.py

- design URLs
  - create a new file called urls.py in newly created app. And write routes for that app there
  - in project's urls.py file, include that app's urls

- write views
  - write the views in views.py


## Django App Structure

Django project are consists of apps (i.e, blog, store). We can plug and play those apps from projects to projects. Applications include some combination of models, views, templates, template tags, static files, URLs, middleware, etc

The structure of an Django app is as below : 

```
├── {My_APP_Name}
│   ├── admin.py
│   ├── apps.py
│   ├── __init__.py
│   ├── migrations
│   │   └── __init__.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
```

- apps.py : include any application configuration for the app
- models.py : write db models for the app
- admin.py : register models in the admin site
- urls.py : design URLs here
- views.py : write views here
- migrations : migration file are (automatically) created here 
- tests : write tests here

> Our apps can live anywhere on our Python path. It is best to create our apps in the same directory as our manage.py file so that it can be imported as its own top-level module, rather than a submodule.
