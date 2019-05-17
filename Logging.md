
For python development, to print debug messages in your application, use python built in logger module. This works with different message types
* logging.DEBUG - for detailed debugging output during normal execution
* logging.INFO -  for less detailed output message during normal execution
* logging.WARN - for things that shouldnt happen but are outside user's control ( for things within user control use warnings.warn())
* logging.ERROR - for error that dont prevent the program from running.
* logging.CRITICAL - for errors that prevent the program from running.

By default, only logging.WARNING messages and higher are shown.

