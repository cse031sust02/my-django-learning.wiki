# Django core serializers

[Django core serializers](https://docs.djangoproject.com/en/3.0/topics/serialization/) are meant for the purpose of serializing entire model instances into XML, JSON, or YAML, and vice versa. They don't do anything besides just serializing.

Here is an example :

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

As we can see, we are only getting the entire model instances. We do not have control on it to get our desired response.