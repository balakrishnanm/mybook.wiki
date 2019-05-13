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
 