# SOLID
* SOLID principles are the design principles that enables us to manage most of the software design problems.
* The term SOLID is an acronym for five design principles intended to make software designs more understandable, flexible and maintainable.
* These principles are subset of many principles promoted by Robert C. Martin
* The SOLID acronym was first intoduced by Michael Feathers.

## SOLID Acronym :
* S - Single responsibility principle ( SRP ) - Class should have only one reason to change
* O - Open closed principle ( OCP ) - Software entities should be open for extension but closed for modification.<br>
      The design and writing of the code should be done in a way that new functionality should be added with minimum in the existing code.<br>
      The design should be done in a way to allow adding of new functionality as new classes, keeping as much as possible existing code unchanged.
* L - Liskov Substitution Principle ( LSP ) - Objects in a program should be replaceable with instances of their subtypes without altering correctness of that program. <br>
     If a program module is using a Base class, then the reference to the Base class can be replaced with a Derived class without affecting the functionality of the program module.
     We can also state that Derived types must be substitutable for their base types. 

* I - Interface Segregation Principle ( ISP ) - Many client-specific interfaces are better than one general-purpose interface.<br>
      We should not clients to implement interfaces that they dont use. Instead of one interface we can break down it to smaller interfaces.

* D - Dependency Inversion Principle ( DIP ) - One should depend upon abstractions, [not] concretion <br>
      Abstraction should not depend on the details but whereas details should depend on the abstractions<br>
      High level modules should not depend on low level modules.<br>

# If we don't follow SOLID principles
* End up with tight or strong coupling of the code with many other modules/applications.
* Tight coupling causes time to implement any new requirement, features or any bug fixes and some times it creates unknown issues.
* End up with a code which is not testable
* End up with duplication of code
* End up creating new bugs by fixing another bug.
* End up with many unknown issues in application development cycle.

# Following SOLID principles helps us to
* Achieve reduction in complexity of code
* Increase readability, extensiblility and maintenance
* Reduce error and application reusability
* Acheive better testability
* Reduce tight coupling.

# Solution to develop a successful application depends on 
* Architecture - Choosing an architecture is the first step in designing application based on the requirement. <br>
  E.g : MVC, WEBAPI, MVVM, etc.,
* Design Principles : Application development process need to follow the design principles
* Design Patterns - We need to choose correct design patterns to build the software

NOTE : While implementing have folder structure like Abstract, Implementation under respective modules.
  




