- Basic Setup
    - pipenv new environemtn
    - pipenv install django
    - django-admin startproject project_name
    - install necessary packages
    - add dot env package and load it in manage.py and wsgi.py

- Create New app
    - python manage.py startapp appname
    - add the app in INSTALLED_APPS@settings.py
    - setup routes
      - add urls.py in newly created app and write routes(for that app only) there
      - in project's urls.py include the app's urls
    - setup database
      - DATABASES@settings.py
      - command makemigrations (will create migration files)
      - command migrate (will create the tables in db)
      - to show the SQL of a migration
        - i.e  python manage.py sqlmigrate APP_NAME 0001
    - create models
      - create db classes in models.py
      - to make migration only for this app
        - python manage.py makemigrations APP_NAME
      - to make those db accessible in django admin, register the models in admin.py
        - for more customization https://docs.djangoproject.com/en/2.2/intro/tutorial07/
    - runserver
      - python manage.py runserver
      - or we create our own runserver.sh script

- Django REST Framework
 - install DRF
 - setup serializers
 - setup views (viewsets, creteAPIView etc)

- Setup Logging
   - add logger settings in project/settings.py
   - import logging and create an logger object
     logger = logging.getLogger(name=APP_LOGGER_NAME)

- Setup Celery
   - install packages
     - pipenv install celery 
     - pipenv install redis (if redis is the message broker)
   - add new file celery.py in our projects folder

- Play with Shell
   - python manage.py shell
