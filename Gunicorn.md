## What is Gunicorn?
Gunicorn 'Green Unicorn' is a Python WSGI HTTP Server for UNIX. 


## Architecture
Gunicorn is a pre-fork worker model. Gunicorn server loads our WSGI application, ‘forks’ a copy of it into multiple ‘worker’ processes and serves traffic through it. The master process never knows anything about individual clients. All requests and responses are handled completely by worker processes. So if we create four ‘workers’ in gunicorn, our app can simultaneously processs four web requests at once!

> note : A fork is a completely separate *nix process.

**Sources:**  
- https://docs.gunicorn.org/en/latest/design.html
- https://medium.com/analytics-vidhya/deploying-optimizing-your-django-deployment-with-gunicorn-why-cant-i-just-use-manage-py-3ecb72cd6882


### With Nginx
It is best to use Gunicorn behind an HTTP proxy server. Gunicorn community strongly advise to use nginx. We should setup Nginx as reverse proxy server to a Gunicorn server.
> https://gunicorn.org/#deployment


## Running

#### Basic usage :

```
$ gunicorn [OPTIONS] [WSGI_APP]
```
> Where WSGI_APP is of the pattern $(MODULE_NAME):$(VARIABLE_NAME).


#### Example (for a django app)
```
$ gunicorn my_django_project.wsgi:application -n my-demo-app -w 4 --access-logfile app.access.log --error-logfile app.error.log
```

Please visit the official page for all the options
- https://docs.gunicorn.org/en/latest/run.html
- https://docs.gunicorn.org/en/latest/settings.html

