### Overview
Let us play around with Django to see if we are going to get the concept.

In this page we use the following components to start playing around with Django:
1. Docker Desktop for more check [Install Docker Desktop](https://www.docker.com/products/docker-desktop/)
2. We create our docker image using [Dockerfile](https://github.com/thobishi/bu-django-research/blob/master/dockerfiles/Dockerfile), which uses python python:3.9.9 docker image and the container listens on port: 8089.
3. We use Visual Studio Code as our IDE, for more information [VS Code](https://docs.djangoproject.com/en/4.0/intro/tutorial01/), as it makes it easier to develop within a Docker Container, also check [Developing inside a Container](https://code.visualstudio.com/docs/remote/containers)

### What are we going to build?
We are going to build a web app that will:
1. enable the public to view polls and cast their votes in them
2. enable admin users to add, change and delete polls.

use case diagram

![bu-django-research-web-app](https://user-images.githubusercontent.com/19746512/182037519-196b3b74-88bc-47a8-a401-655970e57c5b.jpg)


### Procedure
1. Create Django project
```
username$ mkdir /app
username$ pwd
/app
username$ django-admin startproject bu_django .
```

2. Below is your project structure:
```
/app/
    manage.py
    bu_django/
        __init__.py
        settings.py
        urls.py
        asgi.py
        wsgi.py
```

3. While inside `/app/` folder you can run `python manage.py runserver 0.0.0.0:8088` command if project is created on your laptop.
4. Now we need to create our `Polls Application`:
```
username$ cd /app/
username$ python manage.py startapp polls
```

5. Once app is created you should see the following structure for `polls` folder:
```
/app/polls/
    __init__.py
    admin.py
    apps.py
    migrations/
        __init__.py
    models.py
    tests.py
    urls.py
    views.py
```

6. Write the index view for you `polls` application, update `/app/polls/views.py` with the following entries:
```
from django.http import HttpResponse

#
def index(request):
    return HttpResponse("Hello, world. You're at the polls index.")
```

7. In the /app/polls folder you need to create a file `urls.py`, add the following contents:
```
from django.urls import path

from . import views

urlpatterns = [
    path('', views.index, name='index'),
]
```

8. Now you need to point the root URLconfig file to polls application's `urls.py` file, so updated `/app/bu_django/urls.py` as follows:
```
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('polls/', include('polls.urls')),
    path('admin/', admin.site.urls),
]
```


