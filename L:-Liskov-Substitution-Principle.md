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

```
public abstract class Employee
{
    public int Id { get, set };
    public string Name { get, set };
    public Employee()  
    {
    }
    public Employee(int id, string name)  
    {
         this.Id = id; this.Name = name;
    }
    public abstract Decimal CalculateBonus(int salary) ;
}
public class PermanentEmployee : Employee
{
    public PermanentEmployee()
    { }
    public PermanentEmployee(int id, string name)
    { }
    public override decimal CalculateBonus ( decimal salary ) 
    {
        return salary * .1M;
    }
} 
public class TemporaryEmployee : Employee
{
    public TemporaryEmployee()
    { }
    public TemporaryEmployee(int id, string name)
    { }

    public override decimal CalculateBonus ( decimal salary ) 
    {
        return salary * .05M;
    }
} 
public class ContractEmployee : Employee
{
    public ContractEmployee()
    { }
    public ContractEmployee(int id, string name)
    { }

    public override decimal CalculateBonus ( decimal salary ) 
    {
        throw new NotImplementedException()
    }
} 
```
Here, CalculateBonus in ContractEmployee is breaking LSP as sub types can not throw new exceptions,

Main program,
```
public class Program
{
    public static void main(string[] args)
    {
         Employee EmpJohn = new PermanentEmployee(1,"John");
         Employee EmpJason = new TemporaryEmployee(2,"Jason");
         Employee EmpMike = new ContractEmployee(2,"Jason");
         Console.WriteLine(EmpJohn.calculateBonus(100000));
         Console.WriteLine(EmpJason.calculateBonus(150000));
         Console.WriteLine(EmpMike.calculateBonus(150000));
    }
}
```
This program will throw runtime error as calculateBonus in ContractEmployee throws an exception.

Adhering to LSP,
Interface
```
interface IEmployee
{
    int ID { get; set; };
    string Name { get; set; };
    decimal GetMinimumSalary();
}
interface IEmployeeBonus
{
    decimal CalculateBonus(decimal salary);
}
```

Abstract class

```
public abstract class Employee : IEmployee, IEmployeeBonus
{
    public int Id { get, set };
    public string Name { get, set };
    public Employee()  
    {
    }
    public Employee(int id, string name)  
    {
         this.Id = id; this.Name = name;
    }
    public abstract Decimal CalculateBonus(int salary) ;
}
```
Now PermanentEmployee inherits abstract classs Employee,
```
public class PermanentEmployee : Employee
{
    public PermanentEmployee()
    { }
    public PermanentEmployee(int id, string name)
    { }
    public override decimal CalculateBonus ( decimal salary ) 
    {
        return salary * .1M;
    }
    public override decimal GetMinimumSalary()
    {
        return 15000;
    }
} 
```
As well TemporaryEmployee class inherits Employee,
```
public class TemporaryEmployee : Employee
{
    public TemporaryEmployee()
    { }
    public TemporaryEmployee(int id, string name)
    { }
    public override decimal CalculateBonus ( decimal salary ) 
    {
        return salary * .1M;
    }
    public override decimal GetMinimumSalary()
    {
        return 5000;
    }
} 
```
For ContractEmployee class it inherits only the interface IEmployee. This is not inheriting IEmployeeBonus so Bonus need not to be awarded to contact employees.
```
public class TemporaryEmployee : Employee
{
    public TemporaryEmployee()
    { }
    public TemporaryEmployee(int id, string name)
    { }
    public override decimal GetMinimumSalary()
    {
        return 5000;
    }
} 
```

Now the main program looks, ContactEmployee base class IEmployee and Permananet & Temporary base class in Employee as shown below,

```
public class Program
{
    public static void main(string[] args)
    {
         Employee EmpJohn = new PermanentEmployee(1,"John");
         Employee EmpJason = new TemporaryEmployee(2,"Jason");
         IEmployee EmpMike = new ContractEmployee(3,"Mike");
         Console.WriteLine(EmpJohn.GetMinimumSalary());
         Console.WriteLine(EmpJason.GetMinimumSalary());
         Console.WriteLine(EmpMike.GetMinimumSalary());
    }
}
```