## Overview :

A model is the single, definitive source of truth about our data. It contains the essential fields and behaviors of the data we’re storing.

The cool thing about Django models is we don’t have to worry about the underlying database most of the time unless we need to do something unusual. Django ORM takes care of SQL, datatypes and database schema for differnet databases. The model is the object that is mapped to the database. When we create a model, Django executes SQL to create a corresponding table in the database so that we don't need to write a single line of SQL.


## Demystifying Django Models:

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


## Migrations :

Whenever we create or change a Model, we nees to :
- Run `python manage.py makemigrations` to create migrations for those changes
- Run `python manage.py migrate` to apply those changes to the database.

If we want to check what SQL any migration would run, we can use the `sqlmigrate` command like below:
```bash
$ python manage.py sqlmigrate events 0001_initial
```

## Play with the Database API :

Once we’ve created our data models, Django automatically gives us a database-abstraction API that lets us create, retrieve, update and delete objects.

A good example is available in the [offical doc](https://docs.djangoproject.com/en/3.1/intro/tutorial02/#playing-with-the-api)


## Source :
 
- https://docs.djangoproject.com/en/3.1/intro/tutorial02/#creating-models
- https://docs.djangoproject.com/en/stable/intro/tutorial02/#database-setup
- https://djangobook.com/mdj2-models/