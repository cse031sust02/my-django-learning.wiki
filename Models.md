## Overview

A model is the single, definitive source of truth about our data. It contains the essential fields and behaviors of the data we’re storing.

The cool thing about Django models is we don’t have to worry about the underlying database most of the time unless we need to do something unusual. Django ORM takes care of SQL, datatypes and database schema for differnet databases. The model is the object that is mapped to the database. When we create a model, Django executes SQL to create a corresponding table in the database so that we don't need to write a single line of SQL.


## Demystifying Django Models

```python
models.py
-----------

from django.db import models
 
class Event(models.Model):
    name = models.CharField('Event Name', max_length=120)
    event_date = models.DateTimeField('Event Date')
    venue = models.CharField(max_length=120)
    manager = models.CharField(max_length = 60)
    description = models.TextField(blank=True)

```

- A model class represents a database table, and an instance of that class represents a particular record in the database table.
  > i.e., the Event class here represents a database table called `events`. any instance of this event class will represnt a particular record (row) in events table.

- Each model class is a subclass of django.db.models.Model class. Each model has a number of class variables, each of which represents a database field in the model.
  > i.e., in the above example, It will create a database table called `events` with the fields (name, event_date, venue etc)

- Each field is represented by an instance of a Field class – e.g., CharField for character fields and DateTimeField for datetimes. 
  > (NEED TO UNDERSTAND IT). src : https://docs.djangoproject.com/en/3.1/intro/tutorial02/#creating-models

- Relationships are defined using ForeignKey. Django supports all the common database relationships: many-to-one, many-to-many, and one-to-one.


## Migrations

Whenever we create or change a Model, we nees to :
- Run `python manage.py makemigrations` to create migrations for those changes
- Run `python manage.py migrate` to apply those changes to the database.

If we want to check what SQL any migration would run, we can use the `sqlmigrate` command like below:
```bash
$ python manage.py sqlmigrate events 0001_initial
```
> The sqlmigrate command doesn’t actually run the migration on our database - instead, it prints it to the screen so that we can see what SQL Django thinks is required
> We can also run `python manage.py check` to checks for any problems in your project without making migrations or touching the database.


## Database API

Once we’ve created our data models, Django automatically gives us a database-abstraction API that lets us create, retrieve, update and delete objects.

A good example is available in the [offical doc](https://docs.djangoproject.com/en/3.1/intro/tutorial02/#playing-with-the-api)

#### Playing with the API

```python

from events.models import Event

# create
event1 = Event(name="3D Exhibitions", event_date="2018-12-17", venue="China Tower", manager="John")
event1.save()

# to create and save at once
Event.objects.create(name="Programming Contest", event_date="2018-12-17", venue="Town Hall", manager="John")

# get all
Event.objects.all()

# get single record
Event.objects.get(id=1)
Event.objects.get(name="3D Exhibitions")
Event.objects.get(id=1, name="3D Exhibitions")
# Django provides a shortcut for primary-key exact lookups
# The following is identical to Event.objects.get(id=1).
Event.objects.get(pk=1)

# if we try to get an item that does not exist, then it will raise an exception
Event.objects.get(name="Lorel Ipsum")
# Traceback (most recent call last):
#    ...
# .. Student matching query does not exist

# the get() method only works for single objects
# if our search term returns multiple records, we will get an error
Event.objects.get(manager="John")
# Traceback (most recent call last):
#    ...
# .. get() returned more than one Event -- it returned 2!

# we need to use filter to retrieve multiple records
Event.objects.filter(manager="John")
Event.objects.filter(manager="John", venue="China Tower)
# If the search string doesn’t match, filter() will return an empty QuerySet

# by default, the filter method uses exact match lookups. 
# For more control, we can search using one of Django’s field lookups
# https://docs.djangoproject.com/en/stable/topics/db/queries/#field-lookups-intro
Event.objects.filter(manager="John", name__contains="Contest")

# order by
Event.objects.order_by("name")
Event.objects.order_by("-name") # descending order

# chaining lookups
Event.objects.filter(manager="John").order_by("name")

# slicing
Event.objects.all().order_by("event_date")[2]
Event.objects.all()[1:3]

# update 
Event.objects.filter(id=6).update(event_date="2019-01-26 17:00")

# delete
Event.objects.filter(name__contains="Test").delete()
Event.objects.all().delete()
```


## Source :
 
- https://docs.djangoproject.com/en/3.1/intro/tutorial02/#creating-models
- https://docs.djangoproject.com/en/stable/intro/tutorial02/#database-setup
- https://djangobook.com/mdj2-models/