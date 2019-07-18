This wiki page is provide the information about building REST api in python,
1. API
1. REST API
1. Type of requests
1. Django
1. Django with html
1. FAQ

# API
* API refers to Application Programming Interface.
* It is a set of subroutine definitions, protocols and tools for building the software application.
* it helps in connecting various software components
* An API make it easier for developers to use certain technologies in building applications by using certain predefined operations.

# REST
* It describes an architecture which stands for REpresentational State Transfer. So that it transfers the state of a object to client/browser as a response to request.
* It is used for web based architecture for data communication.
* It uses HTTP to make calls between machines.

The following HTTP methods are most commonly used in a REST based architecture.
* GET
* POST
* PUT
* DELETE

# Type of requests
## GET 
GET requests to retrieve resource representation/information only. GET APIs must be idempotent which means making multiple identical requests must produce the same result every time until another API has changed the state of the resource on the server.

For any given HTTP GET API, if the resource is found on the server then it must return HTTP response code 200 ( OK ) - along with response body which is usually either XML or JSON content.

If the resource is not found, then it should return response code 404 ( NOT FOUND ). Similarly if the GET request itself is not formed properly then server will return 400 ( BAD REQUEST ).<br>
#### Example requests URIs : <br>
```
HTTP GET http://www.appdomain.com/users
HTTP GET http://www.appdomain.com/users?size=20&page=5
HTTP GET http://www.appdomain.com/users/123
HTTP GET http://www.appdomain.com/users/123/address
```

## PUT
Use PUT primarily to update existing resource ( If the resource does not exist then API may decide to create a new resource or not ). If the new resource has been created by PUT API, the origin server must inform the user agent via the HTTP response code 201 ( Created ). If existing resource is modified, either the 200 ( OK ) or 204 ( No Content ) response codes should be sent to indicate successful completion of request.

If the request passes through a cache and Request-URI identifies one or more currently cached entities, those entries SHOULD be treated as stale. Responses to this method are no cacheable.

#### Example POST URIs
```
HTTP PUT http://www.appdomain.com/users/123
HTTP PUT http://www.appdomain.com/users/123/accounts/456
```
## POST
Use POST APIs to create new subordinate resources. E.g: file is a subordinate to a directory containing it or a row is a subordinate to a database table.

Ideally if the resource is created on the origin server then the HTTP response should be response code 201 ( Created ) and contain an entity which describes the status of request and refers to the new resource, and a Location header.

Many times, the action performed by the POST might not result in a resource that can be identified by a URI. In this case, HTTP either response code 200 ( OK ) or 204 ( No Content ) is the appropriate response status.

Response to this method are not cacheable, unless the response includes appropriate cache-control.

Please note that POST is neither safe nor idempotent and invoking two identical POST requests will result in two different resources containing the same information ( except resource ids ). <br>

#### Example request URIs :
```
HTTP POST http://www.appdomain.com/users
HTTP POST http://www.appdomain.com/users/123/accounts
```

# DELETE
DELETE APIs are used to delete resources ( identified by the Request-URI).
A successful response of DELETE requests SHOULD be HTTP response code 200 ( OK )  if the response includes an entity describing the status, 202 ( Accepted ) if the action has been queued, or 204 ( No Content ) if the action has been performed but the response does not include an entity.

DELETE operations are idempotent, if you DELETE a resource, it's removed from the collection of resource. Repeatedly calling DELETE API on that resource will not change the outcome - however calling DELETE on a resource second time will return a 404.

If the request passes through a cache and Request-URI identifies one or more currently cached entities, those entries SHOULD be treated as stale. Responses to this method are no cacheable.

#### Example request URIs
```
HTTP DELETE http://www.appdomain.com/users/123
HTTP DELETE http://www.appdomain.com/users/123/accounts/456
```

# What is Django ?
* Django is a high level and has a MVC-MVT(Model View Template) styled architecture.
* Django web framework is written on quick and powerful Python language.
* Django has a open-source collection of libraries for building a fully functioning web application.

Django is used for creating web application.  Helps web developer to develop flexible, scalable , maintainable web application. This is a software backed up by a database and it includes some interactivity that operates through a browser. so Django provides structure and common methods to do web development. 

# why do we need Django framework ?
* Django is a Python web framework
* A framework provides a structure and common methods to make the life of a web application developer much easider for building flexible, scalable and maintainable web applications.
* Framework helps to build or develop repetitive tasks in single go as when you need to develop similar task again you don't have to spend same effort again.
* A Python web framework is a code library that provide tools and libraries to simplify common web development operations.
* Other advantages like built-in admin-panel, ORM helps in data operation and also the in-build database sqlite.

# Features of Django :
* FAST - Easy to code
* FULLY LOADED - Contains numerous libraries.
* SECURE - very secure and it is critical factor for any web development.
* SCALABLE - Divides entire project into multiple components or applications and that eases any future enhancements in existing component or adding new feature.

# Django MVC-MVT Pattern

### MVC - Model View Controller
Model - This is basically represents database or maintaining or storing project data
View - This is used for the presentation part or displays the requested portion of data to the user.
Controller - Controller regulates the interaction between the Model and View.

                                                      Request
                                                          |
           +-----------------+                 +----------v---------+
           |     View        <-----------------|                    |
           +-----------------+                 |   Controller       |
                                               +--------------------+
           +-----------------+                            |
           |     Model       <-----------------------------
           +-----------------+


### MVT - Model View Template
Model - This is basically represents database or maintaining or storing project data
View - This is used for the presentation part or displays the requested portion of data to the user.
Template - This is how you can represent the data to the user.

Django itself is a controller so doesn't need a additional controller and that is the main advantage.

                         +----------+
        { User } <-----> |  Django  |
                         +----^-----+                      +-----------+
                              |                            ^  Model    |
                              |                           /+-----------+ 
                         +----V-----+      +----------+ <
                         |   URL    <------>   View   |
                         +----------+      +----------+<
                                                          \+------------+
                                                           V  Template  |
                                                           +------------+

So in above,
* Model - Represents database or where your data is stored,
* Template - web application front end
* View - To connect Model and Template to a URL, we need to have view
* Django - It's a middle man between user and URL helps user to connect to a requested URL.

# Components of Django
### ORM 
ORM stands for Object-relational Mapper. Define your data models entirely in Python. You get a rich, dynamic database-access API for free but you can still write SQL if needed.
```
from django.db import models

class employees(models.Model):
    firstname = models.CharField(max_length=10)
    lastname = models.CharField(max_length=10)

    def _str_(self):
        return self.firstname
```
Uses this basically you can design your own data model. It is a library that automatically translates the data stored in relational database into objects. In above, the model is employees with fields such as firstname and lastname with respective field types.

### URLs and Views
Like a table of contents for your app, it contains a simple mapping between URL patterns and your views.

URL<br>
```
from django.conf.urls import url
from . import views

urlpatterns = [
    url(r'^$'.views.index, name='index'),
]
```
 
Mapping views from URL<br>
```
from Django.shortcuts import render
def index(request):
    return HttpResponse("<h2>Hey!Welcome to Django tutorial</h2>")
```

### Templates 
Templates are designed to feel comfortable and for those who work with HTML, like designers and front-end developers.
```
TEMPLATE_DIRS = (
'<workspace>/django_project/templates/',
)
```
Templates are basically a front end or a view which is displayed to the user. We need not to configure anything for this in settings.py as it was done automatically by Django.

### Forms
Django provides a powerful form library that handles rendering forms as HTML, validating user-submitted data and converting that data to native Python types. It handles all your security and html everything inside it.

Consider firstproject is project and firstapp is your application.

Create your forms in views.py. Instead of HttpResponse, you have to call render function with request,forms and dictionary as arguments as shown below,

```
# -*- coding: utf-8 -*-
from __future__ import unicode_literals

from django.shortcuts import render

from django.http import HttpResponse

# Create your views here.

def index(request):
    form = RegistrationForm()
    context={
        'myregistrationform':form
    }
    return render(request,'firstapp/index.html',context)
```

Then create html file from firstapp as 'templates/firstapp/index.html',
```
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>         
        </title>
    </head>
    <body>
        <form class="" action="{url 'index'}" method="post`">
            {% csrf_token%}
            {{ myregistrationform.as_p }}
            <input type="submit" value="Register">
        </form>
    </body>
</html>
```
Then create forms.py under firstapp,
```
from django import forms

class RegistrationForm(forms.Form):
    first_name = forms.CharField(max_length=20)
    last_name = forms.CharField(max_length=20)
    email = forms.EmailField()
```

After this, you need to run migrations,
```
$ python manage.py migrate
```
NOTE : always monitor error/warnings/messages displayed in output of django server.

start the django server,
```
$ python manage.py runserver
```
Open the url like `http://127.0.0.1:8000/firstapp/`

### Authentication
Django comes with the fully secured authentication system. It handles users, accounts, permissions and cookie-based user sessions.

### Admin
It is the most powerful part that reads metadata in your models to provide a powerful and production-ready interface that can be used to manage content on your site.

For admin, you need to first create the super user,
```
$ python manage.py createsuperuser
Username (leave blank to use 'balakrishnanm'): testabc
Email address:
Password:
Password (again):
This password is too short. It must contain at least 8 characters.
This password is too common.
Password:
Password (again):
Superuser created successfully.
```
Now open admin panel `http://127.0.0.1:8000/admin/` and login with super user which is just created. In admin panel, you can manage addition/deletion of user accounts and groups.

### Internationalization
Django offers full support for translating text into different languages, locale specific formatting of dates, times, numbers and time zones.

### Security
Django provides multiple protection against 
* Clickjacking
* Cross-site scripting
* Cross site request forgery(CSRF)
* SQL injection
* Remote code execution

# Djano environment setup 
Setup virtual environment and activate it first.



Then follow the below steps,
* To write REST API using django framework, first install the required packages,
```
# pip install django
# pip install djangorestframework
```
For Python 2.7 recommended to install Django=1.11.x version( at this point of time ).
### Start project
```
# django-admin startproject newproject
```
The above command creates below files and folder structure,
```
manage.py  newproject
newproject/
__init__.py  settings.py  urls.py  wsgi.py
```
With djano we can start webserver on a system without installing anything additionally.

The purpose of files generated using django-admin, <br>
1. settings.py -  consists of all the settings or configurations that are necessary for the current project. Secret key is the important thing, not recommended to keep in repository and this is mainly used for encryption for session.
1. urls.py - consists of all the links of your project and the function to call.
1. wsgi.py - wsgi stands for Web Server gateway Interface. for web servers to forward requests to web applications. It is an entry point for WSGI-compatible web services to serve your project.
1. manage.py - It is a commnad line utility that lets you interact with the Django project.

### Create the apps
```
# python manage.py startapp webapp
```
The above creates below files,
```
__init__.py  admin.py  apps.py  migrations  models.py  tests.py  views.py
migrations/
__init__.py
```
In above,
* admin.py - as this is for the purpose admin panel functionality.
* apps.py - apps configuration with name of it.
* models.py - contains database and meta data.
* tests.py - for creating any test-cases.
* views.py - basically for presentation as part of MVC.

### Do project settings,
Add app to the project by editing newproject/settings.py file with appname,
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'webapp'
]
```
In above, app name is webapp, rest_framework.

### Next is to create model for your app, 
Models defines the structure of stored data including the field types and possibly also their maximum size, default values, selection list options, help text for documentation, label text for forms, etc., The selection of the model is independent of the underlying database - you can choose one of several as part of your project settings. Once you have chosen what database you want to use, you don't need to talk to it directly at all - you just write your model structure and other code, and Django handles all the dirty work of communicating with the database for you.

Before start coding, good practice is to think about what data we want to store and relationships between the different objects.

When designing your models for project, it makes sense to have separate models for every "object"( a group of related information ) 
newproject/webapp/models.py 
```
# -*- coding: utf-8 -*-
from __future__ import unicode_literals

from django.db import models

# Create your models here.

class employees(model.Model):
    firstname=models.CharField(max_length=10)
    lastname=models.CharField(max_length=10)
    emp_id=models.IntegerField()

    def __str__(self):
        return self.firstname
```

### Now register your model in admin.py<br>
Register the model that you created in webapp/models.py by editing webapp/admin.py
```
# -*- coding: utf-8 -*-
from __future__ import unicode_literals

from django.contrib import admin

from . models import employees

admin.site.register(employees)

# Register your models here.
```

### Migrate the table,
Run below command from newproject/
```
$ python manage.py makemigrations
```
The will update your table structure.

Now do the migrate as,
```
$ python manage.py migrate
```
This basically creates your table with current structure and feeds the all the details provided in models.py

### Create superuser<br>
Run below command to create super user and it prompts you for user, email, password.
```
$ python manage.py createsuperuser
```
### almost done, start the server <br>
Start the web server from newproject/ folder as shown below,
```
$ python manage.py runserver
```

This will provide the link at which the server is listening in it's output, copy that and open in web browser,
```
http://127.0.0.1:8000/
http://127.0.0.1:8000/admin/
```
Django prompts you with login page(enter the super user which was created), after successful login, you will be able to view admin/users list and employees table structure, also provides option to add.

### have data in the form JSON,
Create serializer to convert data into JSON format. Write a file webapp/serializers.py,
```
from rest_framework import serializers
from . models import employees
class employeesSerializers(serializers.ModelSerializer):

    class Meta:
        model = employees
        # fields = ('firstname','lastname')   # you can also specify only specific fields.
        fields = '__all__'      # this is to get all fields from employees class
```

### next step is to prepare views.py
views.py is to setup what to display when this webapp app is used,
```
# -*- coding: utf-8 -*-
from __future__ import unicode_literals

from django.shortcuts import render

# Create your views here.

from django.http import HttpResponse
from django.shortcuts import get_object_or_404
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from . models import employees
from . serializers import employeesSerializers

class employeeList(APIView):

    def get(self, request):
        employees1 = employees.objects.all()
        serializer = employeesSerializers(employees1, many=True)
        return Response(serializer.data)
    
    def post(self ):
        pass
```
This will return JSON when any GET request is called and it is for reading purpose. You can also extend post() function for write purpose meaning creating a resource.

### next step is to link views.py from urls.py ( from newproject )<br>

In urls.py you need to include views of webapp, also include url as in the form of regular expression and the file content looks as,
```
"""newproject URL Configuration

The `urlpatterns` list routes URLs to views. For more information please see:
    https://docs.djangoproject.com/en/1.11/topics/http/urls/
Examples:
Function views
    1. Add an import:  from my_app import views
    2. Add a URL to urlpatterns:  url(r'^$', views.home, name='home')
Class-based views
    1. Add an import:  from other_app.views import Home
    2. Add a URL to urlpatterns:  url(r'^$', Home.as_view(), name='home')
Including another URLconf
    1. Import the include() function: from django.conf.urls import url, include
    2. Add a URL to urlpatterns:  url(r'^blog/', include('blog.urls'))
"""
from django.conf.urls import url
from django.contrib import admin
from rest_framework.urlpatterns import format_suffix_patterns
from webapp import views

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^employees/', views.employeeList.as_view()),
]

```
This way will provide employees data in JSON format.

So the final url will look something like below to make GET request of employees resource
```
http://127.0.0.1:8000/employees/
```
Also try this in POSTMAN.

Data returned via making request in POSTMAN,
```
[
    {
        "id": 1,
        "firstname": "ramesh",
        "lastname": "bala",
        "emp_id": 1
    },
    {
        "id": 2,
        "firstname": "raja",
        "lastname": "esakki",
        "emp_id": 2
    }
]
```

# Django with html
To write html page for APP, you need to create templates directory within APP directory. So considering if project name is DEMOPROJECT, and app name is DEMOAPP, then directory creation is like `DEMOPROJECT/DEMOAPP/templates/`

Now again you need to create DEMPAPP folder inside templates `DEMOPROJECT/DEMOAPP/templates/DEMOAPP`

You are ready to create html file `DEMOPROJECT/DEMOAPP/templates/DEMOAPP/hi.html`,
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>First HTML page</title>
</head>
<body>
    <h1>Hi</h1>
</body>
</html>
```

Ensure that settings.py of project is added with this DEMOAPP,
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'DEMOAPP'
]
```

Now create views.py as like below,
```
# -*- coding: utf-8 -*-
from __future__ import unicode_literals

from django.shortcuts import render

from django.http import HttpResponse

# Create your views here.

def hi(request):
    #return HttpResponse('<h1>THIS IS MY HOME PAGE<h1>')
    return render(request,'DEMOAPP/hi.html')
```
Also the hint is that use bootstrap website to use styles `https://getbootstrap.com/`

Final html file looks like,
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Home page</title>
    <style>
        table,th,td {border: 1px solid black;}
    </style>
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">
</head>
<body>
    <h1>Welcome to Django website</h1>
    <h2>This is my website</h2>
    <ul>
        <li>Python</li>
        <li>JAVA</li>
    </ul>
    <table style="width:30%">
        <tr>
            <th>Python</th>
            <th>JAVA</th>
        </tr>
        <tr>
            <td>Visual Code</td>
            <td>Eclipse</td>
        </tr>
    </table>
</body>
</html>
```

# FAQ :
### 1. After you hook app url into project url file, you might below error that it cannot find path or include module,

import in urls.py of project
```
from django.urls import path, include
```

error thrown after server process started :
```
  File "C:\dev\fsreporter\python-test\fsreporter\temp\django\DEMOPROJECT\DEMOPROJECT\urls.py", line 18, in <module>
    from django.urls import include
ImportError: cannot import name include
```

Fix : This is because we are confused with django 1.x and django 2.x. So find the version of django that you are using by,
```
PS C:\dev\fsreporter\python-test\fsreporter\temp\django\DEMOPROJECT> python.exe -m django --version
1.11.22
```
Then for 1.x version, you need to import modules like below
```
from django.conf.urls import include
```
Also in 1.x it doesn't have path() function so go with url() function.
```
urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url('', include(DEMOAPP.urls)),
]
```
Reference : https://stackoverflow.com/questions/51719381/importerror-cannot-import-name-include?rq=1

### 2. Server throws error as "Module has no attribute 'urls'" for lines related to adapting APP into urls.py of project,
The error is,
```
  File "C:\dev\fsreporter\python-test\fsreporter\temp\django\DEMOPROJECT\DEMOPROJECT\urls.py", line 23, in <module>
    url('', include(DEMOAPP.urls)),
AttributeError: 'module' object has no attribute 'urls'
```
urls.py of project,
```
from django.conf.urls import url
from django.contrib import admin
from django.conf.urls import include
import DEMOAPP

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url('', include(DEMOAPP.urls)),
]
```
The fix is that i should keep DEMOAPP.urls inside '',
```
    url('', include('DEMOAPP.urls')),
```

### 3. If you get "permission denied error Error no - 13" while trying to use html,

Error page while trying to access html,
```

```
settings.py
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'DEMOAPP.apps.DemoappConfig'
]
```
Then edit settings.py to,
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'DEMOAPP'
]
```
As settings.py should have full access to DEMOAPP.

### 4. what to do when you start the server, it says information that "You have <num> unapplied migrations(s)"
The message would probably look like
```
$ python.exe .\manage.py runserver
Performing system checks...

System check identified no issues (0 silenced).

You have 13 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.
July 04, 2019 - 18:38:36
Django version 1.11.22, using settings 'firstproject.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.
```
Fix : You need to run migration for apps to resolve this.
```
$ python manage.py makemigrations
$ python manage.py migrate
```

## 5. Important hint is that you need to specify url patterns in urls.py as,
You need to be little careful on the variable that you mention here `urlpatterns`
```
urlpatterns=[
    url(r'^$',views.index,name="index"),
]
```
