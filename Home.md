## Django at a glance 

When a Django webpage is displayed, the process goes something like this:

- user enters in a URL (i.e., http://example.com)
- the urls.py file identifies the proper URL route
- the views.py file associated with that URL route then handles the HTTP request and do necessary things (like specifies the proper template, deal with database model, do logical operations etc) and then sends back an HTTP response to the user

more details : https://docs.djangoproject.com/en/stable/intro/overview/#django-at-a-glance

## Install Django

The recommended way to install Django is to using pip. Instead of installing Django (or any other project specific packages) systemwide, it is more practical to install it in the virtual environment. I use pipenv for my projects.

```
$ pipenv install django
```

## Basic Steps

- **Create new project**
```
$ django-admin startproject {My_Project_Name} .
```
> it will create a new directory in our current directory. for more details on the project directory. please visit the official doc(https://docs.djangoproject.com/en/stable/intro/tutorial01/#creating-a-project)


- **Create new app**
```
$ python manage.py startapp {My_APP_Name}
```

- **Add the new app in settings**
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

- **Setup database**
  - in settings.py file, configure the the database settings
  - create db models in models.py
  - run makemigrations and migrate command to create the database tables automatically
  - to add those models to django admin panel, register the models in admin.py

- **Design URLs**
  - add a new file named urls.py in newly created app. And write routes for that app there
  - in project's urls.py file, include that app's urls

- **Write views**
  - write the views in views.py


## Django APP Structure

Django project are consists of apps (i.e, blog, store). We can plug and play those apps from projects to projects.

The structure of an app is like below : 

```
├── blog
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