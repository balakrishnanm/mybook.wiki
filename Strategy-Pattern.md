# Strategy Pattern

This pattern is classified as Behavioral Pattern.

Strategy pattern provides,
* Family of algorithms,
* Encapsulate each one
* Make them interchangeable
* Algorithms vary independently 
* Also known as Policy Pattern

# Motivating Example : 
Let us take Shipping Cost calculator for this pattern,
It must support
* Federal Express
* UPS
* Postal Service

main.py with 3 tests for fedex, UPS and postal respectively,
```
from before_strategy import Order, Shipper, ShippingCost

# Test federal express shipping
order = Order(Shipper.fedex)
cost_calculator = ShippingCost()
cost = cost_calculator.shipping_cost(order)
assert cost == 3.0


# Test UPS shipping
order = Order(Shipper.ups)
cost_calculator = ShippingCost()
cost = cost_calculator.shipping_cost(order)
assert cost == 4.0


# Test Postal Service shipping
order = Order(Shipper.postal)
cost_calculator = ShippingCost()
cost = cost_calculator.shipping_cost(order)
assert cost == 5.0

print("Tests Passed")
```

The classes are written as shown below
```
class Order(object):
    def __init__(self, shipper):
        self._shipper = shipper
    
    @property
    def shipper(self):
        return self._shipper

class Shipper(object):
    fedex = 1
    ups = 2
    postal = 3

class ShippingCost(object):
    def shipping_cost(self, order):
        if order.shipper == Shipper.fedex:
            return self._fedex_cost(order)
        elif order.shipper == Shipper.ups:
            return self._ups_cost(order)
        elif order.shipper == Shipper.postal:
            return self._postal_cost(order)
        else:
            return ValueError("Invalid shipper %s",order.shipper)
    
    def _fedex_cost(self, order):
        return 3.00
    
    def  _ups_cost(self, order):
        return 4.00
    
    def _postal_cost(self, order):
        return 5.00
```

If there is a requirement to add new shipper, then we need to shipping_cost() method in ShippingCost class but that violates OCP principle. Next,this breaks DIP principle as we are making changes in class not in abstraction. Also when more elif conditions, this can be re-written in a better way.

* Violates Single Responsibility Principle
* Violates Open Closed Principle
* Violates Depedency Inversion Principle
* Long list of if/elif clauses

# Strategy Pattern Structure

    +----------------------+                  +-----------------------+
    | Context              |        strategy  |    <<Interface>>      |
    |                      |<>---------------->     Strategy          |
    | Attributes           | context          |                       |
    | Operations           |                  | Operations            |
    |   ContextInterface() |                  |   AlgorithmInterface()|
    |   __init__(strategy) |                  +-----------^-----------+
    +----------------------+                              |
                                         +--------------------------------------------------------------+    
                                         |                                    |                         | 
                               +----------------------+             +----------------------+    +----------------------+
                               | ConcreteStrategy...  |             | ConcreteStrategy...  |    | ConcreteStrategy...  |
                               |                      |             |                      |    |                      | 
                               | Attributes           |             | Attributes           |    | Attributes           |
                               | Operations           |             | Operations           |    | Operations           |
                               |  AlgorithmInterface()|             | AlgorithmInterface() |    | AlgorithmInterface() |
                               +----------------------+             +----------------------+    +----------------------+
 
In above, Context uses Strategy-Interface to invoke various algorithms defined by ConcreteStrategy that implement the base class. Each ConcreteStrategy takes same input and return the same output but the algorithm varies based on individual ConcereteStrategies.

# ShippingCost Strategy Pattern

The below diagram shows how strategy pattern is implemented for our application,

    +----------------------+                  +-----------------------+
    | ShippingCost         |        strategy  |    <<Interface>>      |
    |                      |<>---------------->     AbsStrategy       |
    | Attributes           | context          |                       |
    | Operations           |                  | Operations            |
    |   shipping_cost()    |                  |   calculate()         |
    |   __init__(strategy) |                  +-----------^-----------+
    +----------------------+                              |
                                         +--------------------------------------------------------------+    
                                         |                                    |                         | 
                               +----------------------+             +----------------------+    +----------------------+
                               | FedexStrategy        |             | UPSStrategy          |    | PostalStrategy       |
                               |                      |             |                      |    |                      | 
                               | Attributes           |             | Attributes           |    | Attributes           |
                               | Operations           |             | Operations           |    | Operations           |
                               |   calculate()        |             |   calculate()        |    |   calculate()        |
                               +----------------------+             +----------------------+    +----------------------+
Here the Context is ShippingCost class which uses an abstract base class called AbsStrategy to execute various ConcreteStragy such as Fedex, UPS, and Postal. Setting it up this way makes very easy when we have to add new shipper that we need to add only new ConcreteStrategy everything else remains the same.

The implementation of the strategy for this application, 
* Context -> ShippingCost class which uses AbsStrategy to call calculate method of different strategies. This object takes strategy object as argument to constructor. Then in shipping_cost it uses that strategy object to call calculate method on the order supplied.

```
class ShippingCost(object):
    def __init__(self, strategy):
        self._strategy = strategy
    
    def shipping_cost(self, order):
        return self._strategy.calculate(order)
```

* AbsStrategy -> interface where calculate abstract method is defined (not implemented)

```
from abc import ABCMeta, abstractmethod

class AbsStrategy(object):
    __metaclass__ = ABCMeta

    @abstractmethod
    def calculate(self, order):
        """calculate shipping cost"""
```

* ConcreteStrategy -> We need one class for each strategy we are implementing and so FedExStrategy, UPSStrategy, PostalStrategy

```
from abs_strategy import AbsStrategy 

class FedExStrategy(AbsStrategy):
    def calculate(self, order):
        return 3.00

class UPSStrategy(AbsStrategy):
    def calculate(self, order):
        return 4.00

class PostalStrategy(AbsStrategy):
    def calculate(self, order):
        return 5.00
``` 

* And the Order class

```
class Order(object):
    def __init__(self, shipper=None):
        self._shipper = shipper
    
    @property
    def shipper(self):
        return self._shipper
```

* Now the corresponding changes in main.py,

```
from strategy import Order, ShippingCost
from strategy import FedExStrategy, PostalStrategy, UPSStrategy

# Test federal express shipping
order = Order()
strategy  = FedExStrategy()
cost_calculator = ShippingCost(strategy)
cost = cost_calculator.shipping_cost(order)
assert cost == 3.0


# Test UPS shipping
order = Order()
strategy = UPSStrategy()
cost_calculator = ShippingCost(strategy)
cost = cost_calculator.shipping_cost(order)
assert cost == 4.0


# Test Postal Service shipping
order = Order()
strategy = PostalStrategy()
cost_calculator = ShippingCost(strategy)
cost = cost_calculator.shipping_cost(order)
assert cost == 5.0

print("Tests Passed")
```

# What have we acheived ?

* Fixed the Problems we discovered and no more SOLID violations.
* Test algorithms in isolation
* Test the outer code with deterministic mock algorithms
* No more if/elif/else statement

# Variations
* Strategies as functions -  It is easy to encapsulate strategy in functions.
* Strategies as lambadas
