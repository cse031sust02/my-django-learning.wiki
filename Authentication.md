## Overview

Django comes with a user authentication system which handles both authentication and authorization. 

To Use Django Auth System, We need to use the related APPS and MIDDLEWARES provided by Django.

The auth system consists of:
- Users
- Permissions: Binary (yes/no) flags designating whether a user may perform a certain task.
- Groups: A generic way of applying labels and permissions to more than one user.
- A configurable password hashing system
- Forms and view tools for logging in users, or restricting content
- A pluggable backend system

It is possible to customize authentication in Django


## Basic Flow
 
- create users : use the `create_user()` helper
- authenticate : use the `authenticate()` function to verify a set of credentials
- login : attach the authenticated user to current session using the `login()` function
- restrict/limit access :
	- the raw way :
		```
		if request.user.is_authenticated:
		    # Do something for authenticated users.
		```
	- using decorators : 
		- use **login_required** decorator in our views to restrict unauthenticated users
		- use **permission_required** decorator in our views to restrict unauthorized users
- logout : logout a user using the logout() function. session data is cleaned out.


## Source : 
- [Official Doc](https://docs.djangoproject.com/en/stable/topics/auth)