# Liskov Substitution Principle
* "S is a subtype of "T", then objects of type "T" may be replaced with objects of type S"
* Derived types must be completely substitutable for their base types
* Liskov Substitution Principle is a particular definition of a subtyping relation, called strong behavioral subtyping.
* Introduced by Barbara Liskov.
* Extension of Open Closed Principle.

# Implementation Guidelines
* No new exceptions can be thrown by subtype
* Clients should not know which specific sub type they are calling
* New derived classes just extend without replacing the functionality of old classes

# Motivating Example 1 : 
Refer example from OCP principle,

* In that PermanentEmployee, TemporaryEmployee have completely substituted the base type Employee. Based on LCP, here we achived derived classes are completely substitutable for their base classes.
* Also without using sub types, employee bonus are calculated using base class itself. here, along with OCP, partially LCP is implemented.
But this is not adhering to LCP principle because,

Suppose if we are adding contract employee and for contract employee there is no bonus calculation,

