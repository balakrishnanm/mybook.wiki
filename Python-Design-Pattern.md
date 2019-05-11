SOLID

# Open close principle
* Software entities such as classes, modules, functions should be open for extension for closed for modification
* Any new functionality should be implemented by adding new classes, attributes and methods
* Bertrand Meyer Originated the term OCP
## Implementation Guidelines
* The simplest way to apply OCP is to implement new functionality on new derived classes
* Allow clients to access the original class with abstract interface
## Why OCP 
### If Not followed ?
* End up testing the entire functionality along with the requirement
* QA team need to test the entire flow
* Costly process for the organization
* Breaks the single responsibility as well
* Maintenance overheads increase on the classes

## Motivating Example : 
### OCP not followed : 
#### Initial : 
Employee class with name & id variables, calc_bonus method. From main function, create a instance for Employee class, call it with arguments, and calc_bonus to calculate bonus(10% of salary).

#### Later on changes needed : 
Bonus is different for permanent and temporary temporary. Thus, it requires changes in Employee to add a new member EmployeeType, also changes in calc_bonus to calculate based on EmployeeType. This breaks OCP.

### OCP followd : 
#### Initial : 
Write Employee abstract class with id & name, calc_bonus method which will be defined or overwritten in derived class.

#### Later on changes needed : 
For calculate bonus based on EmployeeType, create a derived PermanentEmployee class implements Employee absract class, and TemporaryEmployee class also derives Employee. Overwrite calc_bonus in both derived with respective percentages ( PermanatEmployee - 10%, TemporaryEmployee - 5%). 

Thus we achieve, OCP principle as Employee still remains same without any modification and extended its functionality in derived classes.
  





# Observer Pattern 
* Define a one to many relationship
* Notify the many when the one changes
* Many applications, especially GUIs
* MVC pattern,
  Model = Subject, View = Observer
* Extra logic in Observer notify method
* Enables "Push" method
* 
# Command Pattern
* Classification : Behavioral
* Encapsulate a request as an object
* Parameterize objects
* Queues and log operations
