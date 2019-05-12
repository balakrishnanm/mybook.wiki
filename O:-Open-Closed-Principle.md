# Open Closed principle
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

```
public class Employee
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
    public Decimal CalculateBonus(int salary) 
    {
        return salary * .1M;
    } 
}
```

Using this in a main program,
```
public class Program
{
    public static void main(string[] args)
    {
         Employee EmpJohn = new Employee(1,"John")
         Console.WriteLine(EmpJohn.calculateBonus(100000));
    }
}
```

#### Later on changes needed : 
Bonus is different for permanent and temporary temporary. Thus, it requires changes in Employee to add a new member EmployeeType, also changes in calc_bonus to calculate based on EmployeeType. This breaks OCP.
```
public class Employee
{
    public int Id { get, set };
    public string Name { get, set };
    public string EmployeeType { get, set };

    public Employee()  
    {
    }
    public Employee(int id, string name, string employeeType)  
    {
         this.Id = id; this.Name = name; this.EmployeeType = employeeType;
    }
    public Decimal CalculateBonus(decimal salary) 
    {
        if(this.EmployeeType == "Permanent")
            return salary * .1M;
        else 
            return salary * .05M;
    } 
}
```

Corresponding changes in main program,
```
public class Program
{
    public static void main(string[] args)
    {
         Employee EmpJohn = new Employee(1,"John","Permanent");
         Employee EmpJason = new Employee(2,"Jason","Temporary");
         Console.WriteLine(EmpJohn.calculateBonus(100000));
         Console.WriteLine(EmpJason.calculateBonus(150000));
    }
}
```
But the problem we end up enhancing existing method for new requirements in Employee, hence this class is not closed for modification we will end up with all those issues mentioned earlier.
### OCP followed : 

Write Employee abstract class with id & name, calc_bonus method which will be defined or overwritten in derived class.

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
    public override decimal CalculateBonus ( decimal salary ) 
    {
        return salary * .1M;
    }
} 
public class TemporaryEmployee : Employee
{
    public override decimal CalculateBonus ( decimal salary ) 
    {
        return salary * .05M;
    }
} 
```

For calculate bonus based on EmployeeType, create a derived PermanentEmployee class implements Employee absract class, and TemporaryEmployee class also derives Employee. Overwrite calc_bonus in both derived with respective percentages ( PermanatEmployee - 10%, TemporaryEmployee - 5%). 

Respective changes in main program,
```
public class Program
{
    public static void main(string[] args)
    {
         Employee EmpJohn = new PermanentEmployee(1,"John");
         Employee EmpJason = new TemporaryEmployee(2,"Jason");
         Console.WriteLine(EmpJohn.calculateBonus(100000));
         Console.WriteLine(EmpJason.calculateBonus(150000));
    }
}

```
So now the Employee class is open for extension and closed for modification.