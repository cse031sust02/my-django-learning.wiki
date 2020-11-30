## Introduction

One of the most powerful parts of Django is the automatic admin interface. It reads metadata from our models to provide a quick, model-centric interface where users* can manage content of the site.

> *Note : Only organization’s internal management users should use the admin panel. It’s not intended for building the entire front end around.

We need to determine which of our application’s models should be editable in the admin interface. For each of those models, we will have to register them with the admin.

## Registering models

There are multiple ways to registering our models with the admin.

- If we are happy with the default admin interface, we don’t need to define a **ModelAdmin** object at all

```python
from django.contrib import admin
from myproject.myapp.models import Author

admin.site.register(Author)
```

- The **ModelAdmin** class is the representation of a model in the admin interface.
 
```python
from django.contrib import admin
from myproject.myapp.models import Author

class AuthorAdmin(admin.ModelAdmin):
    pass
admin.site.register(Author, AuthorAdmin)
```

- There is also a decorator for registering **ModelAdmin** classes
```
from django.contrib import admin
from .models import Author

@admin.register(Author)
class AuthorAdmin(admin.ModelAdmin):
    pass
```

### ModelAdmin options

The ModelAdmin is very flexible. A very simple example : 

```python
class AuthorAdmin(admin.ModelAdmin):
    fields = ('name', 'title', 'view_birth_date')

    def view_birth_date(self, obj):
        return obj.birth_date

    view_birth_date.empty_value_display = '???'
```

Here is a very good session to discover various ModelAdmin options: https://www.youtube.com/watch?v=XphJRQ3AzMU

## References :
https://docs.djangoproject.com/en/3.1/ref/contrib/admin/