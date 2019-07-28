# Authentication
This wiki page will explain about the steps that you need to follow to setup authentication for your django application,

1. Authentication
1. Authentication types,
* essionAuthentication,
* TokenAuthentication,
* BasicAuthentication
1. Edit settings.py
1. Test
1. Reference

# Authentication
The idea of authentication is pretty simple. When a new incoming request comes, we have to check the request and see if we can identify any user credentials along with it. Django REST Framework is very flexible in accommodating authentication. We can give DRF(Django REST Framework) a list of classes, DRF will run the authenticate method on those classes. As soon as a class successfully authenticates the user, the return values from the call is set to request.user and request.auth. If none of the classes manage to authenticate the user, then the user it set to django.contrib.auth.models.AnonymousUser.

# Authentication Types
There are 3 types of authentation as described below,

## SessionAuthentication
This session based authentication, will create a session for the user after the user log in. The session id is then stored on a cookie on the user's browser. While the user stays logged in, the cookie would be sent along with every subsequent request. The server can then compare the session id stored on the cookie against the session information stored in the memory to verify user's identity and sends response with the corresponding state.

Scalability : Because the sessions are stored in the server's memory, scaling becomes an issue when there is a huge number of users using the system at once.

## TokenAuthentication
Many web applications use JSON Web Token(JWT) instead of sessions for authentication. In the token based application, the servers creates JWT with a secret and sends the JWT to the client. The client stores the JWT(usually in local storage) and includes JWT in the header with every request. The server would then validate the JWT with every request from the client and sends response.

The biggest difference here is that the user's state is not stored on the server, as the state is stored inside the token on the client side instead. Most of the modern web applications use JWT for authentication for reasons including scalability and mobile device authentication.

Scalability : There is no issue with scaling because token is stored on the client side.
## BasicAuthentication
The basic authentication, will authenticate with username and password and allows the requests to be processed upon authorization. In this method, for every request, the authentication will take place before processing the request.

Reference : https://medium.com/@sherryhsu/session-vs-token-based-authentication-11a6c5ac45e4\

# Enabling Authentication for a Project

You need to set the authentication classes using the DEFAULT_AUTHENTICATION_CLASSES settings under the DRF settings.
settings.py
```

REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES':(
        'rest_framework.authentication.BasicAuthentication',
        'rest_framework.authentication.TokenAuthentication',
    )
}
In the above example, we used BasicAuthentication, TokenAuthentication - two of the built in classes from the Django REST Framework.
```
Along with also set the permission to access the api view with DEFAULT_PERMISSION_CLASSES. So together with above ones this looks like,
```
REST_FRAMEWORK = {
    'DEFAULT_PERMISSION_CLASSES': (
        'rest_framework.permissions.IsAuthenticated',
    ),
    'DEFAULT_AUTHENTICATION_CLASSES':(
        'rest_framework.authentication.TokenAuthentication',
        'rest_framework.authentication.BasicAuthentication',
    )
}
```
## Token Authentication

Here the login method is just with "token", no JSON or no signing. The user logs in and gets a token. On subsequent requests, this token must be passed as part of the authorization header.

To use token based auth, we first need to add the rest_framework.authtoken app to the INSTALLED_APPS list in your settings.py file. And then run the migration to create the related tables.
```
INSTALLED_APPS = [
    'rest_framework.authtoken',
....
]
```

Now the authentication is enabled and when you try to access,
```
```
Now to create the token with username and password, 