# Command Pattern

A pattern you will find in toolkits, command line programs, GUI, menus, in fact just about anywhere you want a simple way to corral diverse request processing objects into a common structure.

* Classification : Behavioral ( used to control the operation of some object )
* Encapsulate a request as an object
* Parameterize objects
* Simple way to support queues and logs
* Also known as,
  * action pattern 
  * transaction pattern

## Motivating Example 
Consider a command line order processing system
* CreateOrder
* UpdateQuantity
* ShipOrder

The program must pass the command line arguments and execute the command. Finally, it has to notify the user and log the results. Keep in mind that some other operations might be required later, example delete order operation.

Main program will accept command line arguments such as CreateOrder, UpdateQuantity number and ShipOrder
```
# file : main.py
import sys
from command_executor import CommandExecutor

if len(sys.argv) < 2:
    print("Usage: C:\Python27\python -m BeforeCommand <command>")
    print("Commands:")
    print("         CreateOrder")
    print("         UpdateQuantity number")
    print("         ShipOrder")
    exit()

executor = CommandExecutor()
executor.execute_commands(sys.argv[1:])

```

CommandExecutor class is implemented in below file with method execute_commands() to receive args and call respective functions based on request passed in command line,
```
# file : command_executor.py
class CommandExecutor(object):
    def execute_commands(self, args):
        if args[0] == "CreateOrder":
            self.create_order()
        elif args[0] == "UpdateQuantity":
            self.update_quantity(args[1])
        elif args[0] == "ShipOrder":
            self.ship_order()
        else:
            print("Unrecognized command : " + args[0])
        
    def create_order(self):
        pass
    
    def update_quantity(self, val):
        print(val)
        old_val = 5
        print("Database updated")
        print("Logging updated quantity from %s to %s" % (old_val, val))
    
    def ship_order(self):
        pass
```

This program produces below output when it is executed with command line argument `UpdateQuantity <number>`
```
$ python.exe .\__main__.py UpdateQuantity 1230
1230
Database updated
Logging updated quantity from 5 to 1230
```

So when you look at command_executor.py to rewrite, 
* Long list of elif statements - it is always recommended to rewrite when you find more elif statements, also you might think strategy pattern would here but it is not because each helper method has different signature. 
* Violates of single responsibility - CommandExecutor class doing parsing of arguments, handle valid ones and then executes them. 
* Violates of ope-closed principle - So adding, deleting would require changing this class and that violates open-closed principle.
* Violates Depedency Inversion Principle - The main program violates this principle, since it depends upon the implementation of execute_commands() method in the CommandExecutor class

Let us how we can address this problem using Command Pattern,

## Command Pattern Structure in UML 


    +------------------+             +------------------+             +-------------------+      
    | Client           |             |  Invoker         |             | <<Interface>>     |
    | + Attributes     |             | + Attributes     |------------->  AbsCommand       |
    | - Operations     |             | - Operations     |             | + Attributes      | 
    +------------------+             |   set_command()  |             | - Operations      | 
         |         |                 +------------------+             |    execute()      |        
         |         |                                                  |    undo()         |
         |         |                                                  +-------------------+
         |         |
         |         |
         |         |                +---------------------+           +--------------------------+
         |         ----------------->   Receiver          |           | ConcreteCommand          | 
         |                          | + Attributes        |-----------> + Attributes             |
         |                          | - Operations        |           | - Operations             |
         |                          |    action()         |           |    execute()             |->def execute():
         |                          +---------------------+           |    undo()                |      receiver.action()
          ------------------------------------------------------------>                          |
                                                                      +--------------------------+


* Here application itself is the Client. 
* Invoker - This is the component asks the command to perform a request. In the commandline order system, this is the main program.
* ConcreteCommand - This knows how to perform the action requested and may enlist the help of a Receiver object, or may got it alone, if the action is simple enough.
In the command line order system, there should be a ConcreteCommand for every command in the system.
* Receiver - This could be a separate object or just a method in the concrete class depending on the complexity.
The ConcreteCommand fully encapsulates the command so that the Client is no longer concerned with the particulars. 
* The undo() method is optional 

So if we use Command Pattern for this then we get,
* Commands are encapsulated in separate ConcreteCommand object and each one knows how to process its command.
* Note though Client doesnt pass in arguments to Execute method. That information is hidden and that allows to Client to invoke any command without knowing any details.
* It is also easy to add new commands to the system, just write new ConcreteCommand which we means we follow open-closed principle.


Now we will reimplement the command line order processing system,

This is the abstract base class for ConcreteCommand object,

```
# file : command_abc.py
import abc

class AbsCommand(object):
    __metaclass__ = abc.ABCMeta

    @abc.abstractmethod
    def execute(self):
        pass
```
* 

                                                    