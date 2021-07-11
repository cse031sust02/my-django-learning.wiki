## Concepts

Hosting a web application usually requires the orchestration of three actors:
1) Web Server
2) Gateway
3) Application

#### Web Server:
The web server receives an HTTP request from the client (the browser) and is usually responsible for load balancing, proxying requests to other processes, serving static files, caching and more. The web server usually interprets the request and sends it to the gateway. 
Example: Apache and Nginx

#### Gateway:
The gateway translates the request received from the web server so the application can handle it.
Example : Gunicorn

#### Application:
The app takes the interpreted request, process it using the logic you implemented as a developer, and returns a response.
Example : Our Django Application

So, It basically works like this :
[WEB Server] -----------> [Gateway] ----------> [Application]


## Deploying Django

As Django is a web framework, it needs a web server in order to operate. And since most web servers don’t natively speak Python, we need an interface to make that communication happen.

Django currently supports two interfaces :
- WSGI : It is the main Python standard for communicating between Web servers and applications, but it only supports synchronous code.
- ASGI  : It is the new, asynchronous-friendly standard that will allow your Django site to use asynchronous Python features, and asynchronous Django features as they are developed.

Django’s primary deployment platform is [WSGI](https://wsgi.readthedocs.io/en/latest/index.html). WSGI is the **W**eb **S**erver **G**ateway **I**nterface which was defined in [PEP­0333](https://www.python.org/dev/peps/pep-0333/). It is actually a specification which describes how a web server communicates with web applications. A WSGI server (meaning WSGI compliant) only receives the request from the client, pass it to the application and then send the response returned by the application to the client. It does nothing else. All the gory details must be supplied by the application or middleware.

Django’s `startproject` management command sets up a minimal default WSGI configuration for us, which we can tweak as needed, and direct any WSGI-compliant application server to use.

We can start a development server simply using the command below
```
$ python ./manage.py runserver 8000
```

But the built-in development server of Django is weak and is not built for scale. We can use it for developing our Django project ourself or share it with our co-workers, but not more than that. In order to serve our app in a production environment, we need to use several components that will talk to each other.

There are many  WSGI servers available such as : Gunicorn, uWSGI, mod_wsgi, CherryPy etc. The most popular one is the Gunicorn which is a pure-Python WSGI server for UNIX. Now, It is best to use Gunicorn behind an HTTP proxy server and they strongly [advise](https://gunicorn.org/#deployment) to use nginx.

So our deployment can basically look like this :

> nginx (WEB Server) ------------> Gunicorn (WSGI Server) ----------> Django Application               

We should also run through our [deployment checklist](https://docs.djangoproject.com/en/3.0/howto/deployment/checklist/) to ensure that our configurations are suitable.

**Sources:** 
- https://docs.djangoproject.com/en/3.0/howto/deployment/
- https://docs.djangoproject.com/en/3.0/howto/deployment/wsgi/
- https://medium.com/hackernoon/deploy-django-app-with-nginx-gunicorn-postgresql-supervisor-9c6d556a25ac

**Good Reads:**
- https://stackoverflow.com/questions/43044659/what-is-the-purpose-of-using-nginx-with-gunicorn
- https://serverfault.com/questions/331256/why-do-i-need-nginx-and-something-like-gunicorn