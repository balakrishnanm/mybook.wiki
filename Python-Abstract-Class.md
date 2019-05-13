# Abstract Class
* Abstract classes are classes that contain one or more abstract methods
* An abstract method is a method that is declared, but contains no implementation
* Abstract classes cannot be instantiated, and require subclasses to provide implementation for the abstract methods.
* Subclasses of an abstract class in Python are not required to implement the abstract methods of the parent class. 

Example : abstract class
```
import abc

class MyABC(object):
    """ Abstract base class definition"""
    """To make a class abstract"""
    __metaclass__ = abc.ABCMeta

    """abstract method"""
    @abc.abstractmethod
    def do_something(self, value):
        """Required method"""

    """abstract property"""
    @abc.abstractproperty
    def some_property(self):
        """Required method"""
```

Inherit abstract class
```

"""Inherit from MyABC"""
class MyClass(MyABC):
    """standard constructor"""
    def __init__(self,value=None):
        self._myprop = value
    
    """implement abstract method"""
    def do_something(self, value):
        self._myprop *= 2 + value
    
    """implement abstract propery"""
    @property
    def some_property(self):
        return self._myprop
```

From main program,
```
obj = MyClass(4)

obj.do_something(20)
print("value : {}".format(obj.some_property))
```

Let say if abstract methods or properties are not implemented in sub class, then Python throws an error
```
class MyClass(MyABC):
    pass

obj = MyClass()
```
The error thrown by Python,
```
Traceback (most recent call last):
  File ".\abstract\abstract_test.py", line 38, in <module>
    obj = MyClass()
TypeError: Can't instantiate abstract class MyClass with abstract methods do_something, some_property
```