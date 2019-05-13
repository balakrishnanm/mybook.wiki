# Dependency Inversion Principle
* High level modules should not depend on low level modules. Both should depend on abstractions.
* Abstractions should not depend on details. But details should depend on Abstractions.
* The interaction between high level and low level modules should be thought of as an abstract interaction between them.
* Introduced by Robert C. Martin

> **_NOTE:_**  This principle must be used in projects.

# What does it mean and what problem it solves :
## Intention of Usage

In Traditional application architecture implementation, during the process of application design lower level components are designed to be consumed by higher level components which enables increasingly complex systems to be built. In this composition, higher level components depend directly upon lower level components to achieve some tasks. This depend upon lower components, limit reuse of higher level components and ends up as bad design.

From this diagram, high level module depend directly upon lower level module 

    +------------------+               +------------------+               +------------------+
    |                  |               |                  |               |                  |
    | Presentation     |-------------->| Business         |-------------->| DataAccess       | 
    | Layer            |               | Layer            |               | Layer            |
    |                  |               |                  |               |                  |
    +------------------+               +------------------+               +------------------+

This does not follow the first guideline of DSP,

Lets us take a example below,

    +------------------+               +------------------+               +------------------+
    |                  |               |                  |               |                  |
    | Button Click     |-------------->| Employee Save    |-------------->| Save Data in DB  | 
    |                  |               |                  |               |                  |
    |                  |               |                  |               |                  |
    +------------------+               +------------------+               +------------------+

Let us see sample code for this problem,

```
public class BusinessLogicLayer
{
    private read only DataAccessLayer DAL;
    public BusinessLogicLayer()
    {
        DAL = new DataAccessLayer();
    }
    public void Save(Object details)
    {
        DAL.Save(details);
    }
}

public class DataAccessLayer
{
    public void Save(Object details)
    {
         //perform save
    }
}
```

In above the problems are,
* BusinessLogicLayer directly depends on DataAccessLayer
* hard to perform any unit test on this code as both are coupled, of course we can do some amount of testing on DataAccessLayer
* if DataAccessLayer is going to be extended further to support XML, SQL then implementation is much more complex.


Based on DIP, abstraction is going to be applied to decouple these layer, so a interface is introduced which acts as an abstraction so that both these modules are decoupled,

  
     +---------------+        +------------------+  
     | Business Layer|        | DataAccess Layer |  
     +---------------+        +------------------+  
           |References                 |        
    +------v-----+                     |       
    | Repository <----------------------
    | Interface  |               Inherits
    +------------+     
 
Respectively the code is going to be rewritten based on above diagram,

```
public class BusinessLogicLayer
{
    private read only IRepositoryLayer DAL;
    public BusinessLogicLayer(RepositoryLayer repositoryLayer)
    {
        DAL = repositoryLayer;
    }
    public void Save(Object details)
    {
        DAL.Save(details);
    }
}
public interface IRepositoryLayer
{
    void Save(Object details);
}
public class DataAccessLayer : IRepositoryLayer
{
    public void Save(Object details)
    {
         //perform save
    }
}

```
In above, IRepositoryLayer interface is extended by DataAccessLayer and referred by BusinessLogicLayer. Hence IRepositoryLayer acts as abstraction between these two modules ( BusinessLogicLayer,  DataAccessLayer ).

Refer to Adapter Design Pattern for example of how Dependency Inversion Principle is used.