# Observer Pattern : 
This is heavily used for event monitoring and used to control operation of some objects.

* classification : Beharioral
* one to many relationship between a set of objects
* when the state of one changes its dependents are notified
* Also known as
  * dependents pattern
  * publish-subscribe pattern

The better example is newsletter feed, if you subscribe to it, you will get a email whenever there is a news feed.


## Motivating example : 

Consider dashboard for a technical support center that needs to show Key Performance Indicators,
* number of open tickets
* number of new tickets in last hour
* number of closed tickets in last hour

In this example, 
* dashboard is the observer
* KPI source is the subject or publisher

kpi_data will populate the KPIs and that gets displayed in dashboard,
```
# kpi_data.py
from collections import namedtuple
from itertools import starmap

data = (('new', 10), ('open', 20), ('closed',30))
nt = namedtuple('KPI','name value')
KPI_data = starmap(nt, data)
```

Main program will just print the KPIs such as number of open tickets, number of new tickets and number of closed tickets.

```
# __main__.py
#from __future__ import print_function
from kpi_data import KPI_data

# to print list of elements in tuple/list
#print (*KPI_data,sep="\n")

for kpi in KPI_data:
    if kpi.name == 'open':
        print('current open tickets: %s' % kpi.value)
    elif kpi.name == 'new':
        print('new tickets in last hour : %s' % kpi.value)
    elif kpi.name == 'closed':
        print('tickets closed in last hour : %s'% kpi.value)
```

Support if the enhancement is send this data via email or send it to this to a web server or one more value to this set. It would be difficult to do these tasks on the existing application.

We can overcome this problem by using observer pattern. 

## The high level design pattern is,

                                       +-------------------+
                                       | Observer          |
                                      /+-------------------+
      +---------------------+      /
      |                     |   /get/set state
      |                     |/         +-------------------+
      |      Subject        |----------| Observer          |
      |                     |          +-------------------+
      |                     |\
      +---------------------+   \ get/set state 
                                   \
                                      \+-------------------+
                                       | Observer          |
                                       +-------------------+


Subject - simulated system producing KPIs ( kpi_data.py )
Observer - Interested in changes in the Subject (__main__.py )

Observer sets up the mechanism for observer to attach-to and detach-from the subject in order to get update notification. Once the notification is received, each observer has the opportunity to get state information from the subject. The pattern also allows to setting state on subject by observer.

So the subject handles the observer, notification and updates the received from the observers.

## Observer Pattern UML


       
         +-------------------------+
         |  Interface - AbsSubject |                  +--------------------+  
         | + Attributes            |                  | AbsObserver        |
         | - Operations            |<>--------------->| - Operations       | 
         |   Attach()              |                  |   Update()         | 
         |   Detach()              |                  +---------------^----+
         |   notify()              |->Fetch each observer             |
         +----------^--------------+  and call its update method      |     
                    |                                                 |
                    |                                                 |
                    |                                                 |
        +------------------------+                      +------------------------+      
        |  ConcreteSubject       |                      |  ConcreteObserver      |
        | - Attributes           |                      |  - Attributes          |
        |   SubjectState         |                      |    + Observer state    |
        | - Operations           <--------------------<>|  + Operations          |
        |   Attach()             |                      |    + Update()          |->Observer state = subject.GetState()
        |   Detach()             |                      +------------------------+
        |   GetState()           |-> return subject state
        |   Notify()             |
        +------------------------+

## Observer pattern will separate the concerns of subject, object and main program,
* single responsibility principle
* Integration segregation principle
* Open/closed principle
* Dependency Inversion principle
* Encapsulate what varies

For this example, we need to do,
* Implement the classic pattern which means we need to use ABCs for subject and observer
* Build concrete classes using ABCs for KPI layer
* Rebuild the main program
* Use two observers in our example

## first define abstract classes
First abstract interface ( observer/observer_abc.py ) with single method update()
```
# file : observer/observer_abc.py
import abc

class AbsObserver(object):
    __metaclass__ = abc.ABCMeta

    @abc.abstractmethod
    def update(self, value):
        pass
    
    def __enter__(self):
        return self

    @abc.abstractmethod
    def __exit__(self, exc_type, exc_value, traceback):
        pass
```
---
**NOTE**

If method is defined with @abc.abstractmethod then it should be implemented in sub classes, if you define normal method() then it is also allowed to implement that in abstract base class itself.

---

Second abstract base class for subject with 3 required methods and attribute called _observers(to hold set of reference to observer objects). Here, this interface not only has definition for methods but also has implementation. Python also allows abstract class to have implementation for methods


```
# file : observer/subject_abc.py
import abc
from observer_abc import AbsObserver

class AbsSubject(object):
    __metaclass__ = abc.ABCMeta
    _observers = set()

    def attach(self, observer):
        if not isinstance(observer, AbsObserver):
            raise TypeError('Observer not derived from AbsObserver')
        self._observers |= {observer}
    
    def detach(self, observer):
        self._observers -= {observer}
    
    def notify(self, value=None):
        for observer in self._observers:
            if value is None:
                observer.update()
            else:
                observer.update(value)
            
    def __enter__(self):
        return self
    
    def __exit__(self, exc_type, exc_value, traceback):
        self._observers.clear()
```
Attach() method to add new observers, detach() to remove and notify() to loop through each member and call its update() method. notify() also accepts value in arguments, if value is supplied, then it calls update() of observers with this value.

## write KPIs implements subject interface

```
# file : kpis.py
from observer.subject_abc import AbsSubject

class KPIs(AbsSubject):
    _open_tickets = -1
    _new_tickets = -1
    _closed_tickets = -1

    @property
    def open_tickets(self):
        return self._open_tickets
    
    @property
    def closed_tickets(self):
        return self._closed_tickets
    
    @property
    def new_tickets(self):
        return self._new_tickets
    
    
    def set_kpis(self, open_tickets, closed_tickets, new_tickets):
        self._open_tickets = open_tickets
        self._closed_tickets = closed_tickets
        self._new_tickets = new_tickets
        self.notify()
```
This class KPIs implements the abstract class AbsSubject and with method set_kpis() to set values for its attributes. And when new values are set, the notify() method is called.

## write observer which will use subject

```
# file : current_kpis.py
from observer.observer_abc import AbsObserver

class CurrentKPIs(AbsObserver):
    open_tickets = -1
    closed_tickets = -1
    new_tickets = -1

    def __init__(self, kpis):
        self._kpis = kpis
        kpis.attach(self)
    
    def update(self):
        self.open_tickets = self._kpis.open_tickets
        self.closed_tickets = self._kpis.closed_tickets
        self.new_tickets = self._kpis.new_tickets
        self.display()
    
    def display(self):
        print('Forecast open tickets : {}'.format(self.open_tickets))
        print('new tickets in last hour : {}'.format(self.new_tickets))
        print('closed tickets in last hour : {}'.format(self.closed_tickets))
        print("***\n")
    
    def __exit__(self, exc_type, exc_value, traceback):
        self._kpis.detach(self)
```
This implments AbsObserver abstract base class and takes a reference to the observer in constructor. update() method uses this reference to retrieve the value from this reference to set needed value and then displays the results.

```
# file : forecast_kpis.py
from observer.observer_abc import AbsObserver

class ForecastKPIs(AbsObserver):
    open_tickets = -1
    closed_tickets = -1
    new_tickets = -1

    def __init__(self, kpis):
        self._kpis = kpis
        kpis.attach(self)
    
    def update(self):
        self.open_tickets = self._kpis.open_tickets
        self.closed_tickets = self._kpis.closed_tickets
        self.new_tickets = self._kpis.new_tickets
        self.display()
    
    def display(self):
        print('current open tickets : {}'.format(self.open_tickets))
        print('new tickets in last hour : {}'.format(self.new_tickets))
        print('closed tickets in last hour : {}'.format(self.closed_tickets))
        print("***\n")
    
    def __exit__(self, exc_type, exc_value, traceback):
        self._kpis.detach(self)
```
The contents between current_kpis.py and forecast_kpis.py is similar except the print messages in display() method. We can also implement some additional logic respective to the type of KPIs.

## main program

The main program is structured,
```
#file : __main__.py
from kpis import KPIs
from current_kpis import CurrentKPIs
from forecast_kpis import ForecastKPIs

kpis = KPIs()
currentKPIs = CurrentKPIs(kpis)
forecastKPIs = ForecastKPIs(kpis)

print('program starts here')

kpis.set_kpis(25,10,5)
kpis.set_kpis(100,50,30)
kpis.set_kpis(50,10,20)

print('\n****Detaching the currentKPIs observer.***\n')
kpis.detach(currentKPIs)
kpis.set_kpis(150,110,120)
```

First it instantiates the KPIs object which is our subject, next it instantiates two observer( CurrentKPIs and ForecastKPIs ) and then kpis are set with various values using set_kpis() method. Then first observer is detached and once again the new values are set.

The main program produces the output like below,
```
$ python __main__.py
program starts here
current open tickets : 25
new tickets in last hour : 5
closed tickets in last hour : 10
***

Forecast open tickets : 25
new tickets in last hour : 5
closed tickets in last hour : 10
***

current open tickets : 100
new tickets in last hour : 30
closed tickets in last hour : 50
***

Forecast open tickets : 100
new tickets in last hour : 30
closed tickets in last hour : 50
***

current open tickets : 50
new tickets in last hour : 20
closed tickets in last hour : 10
***

Forecast open tickets : 50
new tickets in last hour : 20
closed tickets in last hour : 10
***


****Detaching the currentKPIs observer.***

current open tickets : 150
new tickets in last hour : 120
closed tickets in last hour : 110
***
```
## dangling reference
the `__enter__()` and `__exit__()` are part of python context manager to remove dangling references of observers. Python will `__exit__()` when the context ends and this is used here to detach observer from subject.

Main program version 2 written with python context manager to avoid dangling references because the observer should be detached from subject properly otherwise memory will not get reused.

```
from kpis import KPIs
from current_kpis import CurrentKPIs
from forecast_kpis import ForecastKPIs

print('program starts here')

#kpis = KPIs()
#currentKPIs = CurrentKPIs(kpis)
#forecastKPIs = ForecastKPIs(kpis)
# the above 3 lines are restructured like below to avoid dangling reference and we need to use with clause along with `__enter__()` and `__exit__()` in subject and observer classes.
with KPIs() as kpis:
    with CurrentKPIs(kpis), ForecastKPIs(kpis):
        kpis.set_kpis(25,10,5)
        kpis.set_kpis(100,50,30)
        kpis.set_kpis(50,10,20)

print('\n****Detaching the currentKPIs observer.***\n')
# we need to detach observer explicitly from subject if we didnt use python context manager(nothing using with clause and __exit__() and __enter__() methods).
#kpis.detach(currentKPIs)

# below line also will not executed kpis context is not visible here.
kpis.set_kpis(150,110,120)
```

This main program version 2 produces the below output,

```
python.exe .\__main__.py
program starts here
current open tickets : 25
new tickets in last hour : 5
closed tickets in last hour : 10
***

Forecast open tickets : 25
new tickets in last hour : 5
closed tickets in last hour : 10
***

current open tickets : 100
new tickets in last hour : 30
closed tickets in last hour : 50
***

Forecast open tickets : 100
new tickets in last hour : 30
closed tickets in last hour : 50
***

current open tickets : 50
new tickets in last hour : 20
closed tickets in last hour : 10
***

Forecast open tickets : 50
new tickets in last hour : 20
closed tickets in last hour : 10
***


****Detaching the currentKPIs observer.***
```

## things achieved
So using observer pattern we have achieved,
* separated the concerns of subject and observer
* easy to add new observers