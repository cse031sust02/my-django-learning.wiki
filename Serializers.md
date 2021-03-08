## Intro
Serialization is the process of converting an object into a stream of bytes to store the object or transmit it to memory, a database, or a file. Its main purpose is to save the state of an object in order to be able to recreate it when needed. The reverse process is called deserialization. Serialization allows the developer to save the state of an object and re-create it as needed. --[C# Docs](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/serialization/#how-serialization-works)

Serializers allow complex data such as querysets and model instances to be converted to native Python datatypes that can then be easily rendered into JSON, XML or other content types. Serializers also provide deserialization, which allows the serialized data to be converted back into complex types. -- [DRF Docs](https://www.django-rest-framework.org/api-guide/serializers/)


## Django Core Serializers

[Django core serializers](https://docs.djangoproject.com/en/3.0/topics/serialization/) are meant for the purpose of serializing entire model instances into XML, JSON, or YAML, and vice versa. They don't do anything besides just serializing.

#### Example:

Here is our Article Model :
```python
from django.db import models

class Article(models.Model):
    pub_date = models.DateField(null=True)
    title = models.CharField(max_length=200)
    content = models.TextField()

    def __str__(self):
        return self.title
```

Now, Let's use the Django core serializer.
```python
Python 3.7.5 (default, Nov  7 2019, 10:50:52) 
[GCC 8.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> from django.core import serializers
>>> from blog.models import Article
>>> articles = Article.objects.all()
>>> articles
<QuerySet [<Article: My first Article>]>
>>> articles_serialized = serializers.serialize('json', articles)
>>> articles_serialized
'[{"model": "blog.article", "pk": 1, "fields": {"pub_date": "2020-03-05", "title": "My first Article", "content": "Lorem Ipsum is simply dummy text of the printing and typesetting industry."}}]'
```

As we can see, we are only getting the entire model instances. We do not have control on it to get our desired response.

## DRF Serializers

DRF provide a Serializer class which gives us a powerful, generic way to control the output of our responses. There is  a ModelSerializer class too which provides a useful shortcut for creating serializers that deal with model instances and querysets. DRF also allows us to create custom subclasses of serializers.Serializer in order to clean and validate data that is passed to the server.

Let's create a serializer class for our Article model.

```python
from rest_framework import serializers
from .models import Article

class ArticleSerializer(serializers.ModelSerializer):
    class Meta:
        model = Article
        fields = ['title']
```

Now, let's play in the shell again

```python
Python 3.7.5 (default, Nov  7 2019, 10:50:52) 
[GCC 8.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> from blog.models import Article
>>> from blog.serializers import ArticleSerializer
>>> articles = Article.objects.all()
>>> articles
<QuerySet [<Article: My first Article>]>
>>> articles_serialized = ArticleSerializer(articles, many=True)
>>> articles_serialized.data
[OrderedDict([('title', 'My first Article')])]
```

As we can see, We have control on what we get (in that case we are only getting the 'titles' in the response).
 
Also, We can easily validate data before posting to db. Here is an example :

```python
...
>>> json_invalid_data = {'name': 'My Another Article'}
>>> serializer = ArticleSerializer(data=json_invalid_data)
>>> serializer.is_valid()
False
>>> serializer.save()
Traceback (most recent call last):
  File "<console>", line 1, in <module>
  File "/home/talha/.local/share/virtualenvs/my-django-learning-KgImppgC/lib/python3.7/site-packages/rest_framework/serializers.py", line 182, in save
    'You cannot call `.save()` on a serializer with invalid data.'
AssertionError: You cannot call `.save()` on a serializer with invalid data.
>>> json_valid_data = {'title': 'My Another Article'}
>>> serializer = ArticleSerializer(data=json_valid_data)
>>> serializer.is_valid()
True
>>> serializer.save()
<Article: My Another Article>
>>> 
```