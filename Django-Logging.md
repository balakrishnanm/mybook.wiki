# Logging

This wiki page will explain you about logging in DRF(Django REST Framework),

Python logging configuration consists of four parts,
1. Loggers
1. Handlers
1. Filters
1. Formatters

# Loggers
A logger is the entry point into the logging system. Each logger is a named bucket to which messages can be written for processing. 
A logger is configured to have a log level. This log level describes the severity of the messages that the logger will handle. Python defines the following log levels,
* DEBUG - Low level system information for debugging purposes
* INFO - General system information
* WARNING - Information describing a minor problem that has occurred.
* ERROR - Information describing a major problem that has occurred.
* CRITICAL - Information describing a critical problem that has occurred.

From `https://hg.python.org/cpython/file/2.7/Lib/logging/__init__.py#l137` site with logging level numbers,
```
CRITICAL = 50
FATAL = CRITICAL
ERROR = 40
WARNING = 30
WARN = WARNING
INFO = 20
DEBUG = 10
NOTSET = 0
```

# Handlers
The handler is the engine that determines what happens to each message in a logger. It describes a particular logging behavior, such as writing a message to the screen, to a file, or to a network socket.

Like loggers, handlers also have a log level. If the log level of a log record doesn't meet or exceed the level of the handler, the handler will ignore the message.

A logger can have multiple handlers, and each handler can have a different log level. In this way, it is possible to provide different forms of notification depending on the importance of a message. For example, you could install one handler that forwards ERROR and CRITICAL messages to a paging service, while a second handler logs all messages ( including ERROR and CRITICAL messages ) to a file for later analysis.

# Filters
A filter is used to provide a additional control over which log records are passed from logger to handler. 

By default, any log message that meets log level requirements will be handled. However, by installing a filter, you can place additional criteria on the logging process. For example, you could install a filter that only allows ERROR messages from a particular source to be emitted.

Add below logger configuration to your project settings.py,
```

LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'detail': {
            'format': '%(levelname)s %(asctime)s [%(filename)s %(funcName)s %(lineno)d] [Pid %(process)d, Thread %(thread)d]: %(message)s',
        },
        'basic': {
            'format': '%(levelname)s %(asctime)s [%(filename)s %(funcName)s]: %(message)s',
        },
        'simple': {
            'format': '%(levelname)s %(message)s'
        }
    },
    'handlers': {
        'fileInfo': {
            'level': 'INFO', # levels with >= INFO will be logged
            'class': 'logging.FileHandler',
            'filename': os.path.join(LOGGING_ROOT, "info.log"),
            'formatter': 'detail',
        },
        'fileDebug': {
            'level': 'DEBUG', # levels with >= INFO will be logged
            'class': 'logging.FileHandler',
            'filename': os.path.join(LOGGING_ROOT, "debug.log"),
            'formatter': 'detail',
        },
        'fileError': {
            'level': 'WARN', # levels with >= WARN will be logged
            'class': 'logging.FileHandler',
            'filename': os.path.join(LOGGING_ROOT, "error.log"),
            'formatter': 'detail',
        },
        'console': {
            'level': 'INFO', # levels with >= INFO will be logged
            'class': 'logging.StreamHandler',
            'formatter': 'basic',
        },
    },
    'loggers': {
        'app_confighandler.views': {
            'handlers': ['fileInfo','fileDebug','fileError','console'],
            'level': 'INFO',
            'propagate': True,
        },
        'app_confighandler.api.api_global_params': {
            'handlers': ['fileInfo','fileDebug','fileError','console'],
            'level': 'INFO',
            'propagate': True,
        },
        'app_confighandler.custom.context_manager': {
            'handlers': ['fileInfo','fileDebug','fileError','console'],
            'level': 'INFO',
            'propagate': True,
        },
        'app_confighandler.custom.middleware': {
            'handlers': ['fileInfo','fileDebug','fileError','console'],
            'level': 'INFO',
            'propagate': True,
        },
        'app_confighandler.custom.exception_handler': {
            'handlers': ['fileInfo','fileDebug','fileError','console'],
            'level': 'WARN',
            'propagate': True,
        },
        
    },
}
```
In above, we defined formaters, handlers, loggers
Assume if project name is projectA, then the log file 