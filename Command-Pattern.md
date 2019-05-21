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

This is the abstract base class for ConcreteCommand object and declares one required method execute(),

```
# file : command_abc.py
import abc

class AbsCommand(object):
    __metaclass__ = abc.ABCMeta

    @abc.abstractmethod
    def execute(self):
        pass
```

Second one AbsOrderCommand abstract class which we will use as mix in to additional properties to ConcreteCommand,

```
# file : order_command_abc.py
import abc

class AbsOrderCommand(object):
    __metaclass__ = abc.ABCMeta

    @abc.abstractmethod
    def name(self):
        pass
    
    @abc.abstractproperty
    def description(self):
        pass
```

First UpdateOrder is going to be implemented,
```
# file : update_order.py
from command_abc import AbsCommand
from order_command_abc import AbsOrderCommand

class UpdateOrder(AbsCommand, AbsOrderCommand):
    name = 'UpdateQuantity'
    description = 'UpdateQuantity number'

    def __init__(self, args):
        self.newqty = args[1]
    
    def execute(self):
        oldqty = 5
        print("Updated database")
        print("Logging updated quantity from %s to %s" % (oldqty, self.newqty))
```

In above, name and descriptions abstract properties are implemented first and we assigned constants to that. Then execute method gets implemented looks like earlier implementation only the new value has moved to receive it in constructor arguments. This is required in order to expose a parameter less method to the Client.

Main program,

```
# file : __main__.py
from update_order import UpdateOrder
from create_order import CreateOrder
# from ship_order import ShipOrder
from no_command import NoCommand

import sys

def get_commands():
#    commands = (CreateOrder, UpdateOrder, ShipOrder)
    commands = (UpdateOrder, CreateOrder)
    return dict([cls.name, cls] for cls in commands)

def print_usage():
    print("Usage: python -m Command CommandName [arguments]")
    print("Commands:")
    for command in command.values():
        print('   %s ' % command.description)
    

def parse_command(commands, args):
    command = commands.setdefault(args[0], NoCommand)
    return command(args)

commands = get_commands()
if len(sys.argv) < 2:
    print_usage(commands)
    exit()

command = parse_command(commands, sys.argv[1:])
command.execute()
```
* It imports all ConcreCommand classes that have been defined. 
* The get_commands() function builds a dictionary with ConcreteCommand classes where the keys are the names of the commands and the values are the class references. This what we wanted to use that name property for.
* print_usage function for when no commands are supplied.
* parse_command function uses the set_default dictionary method. This method looks up command supplied in arg zero in the dictionary. If found, it returns a reference to that class, if not found it returns a reference to the no_command class, here is 

```
# file : no_command.py
from command_abc import AbsCommand

class NoCommand(AbsCommand):
    def __init__(self, args):
        self._command = args[0]
        pass
    
    def execute(self):
        print('No command named %s' % self._command)
```     
This class saves the command which is given and when Execute method is run, this gives error message and exits. This is an example of another design pattern, the Null pattern. Using this pattern, the caller doesnt have to check for null results or None in Python. The caller can simply use the object as is since it implements the required methods and properties. Code can be easier to read and write if we can dispense with null object checks. This is exactly what the null pattern gives us.


## What we achieved                                               
* it is a great way to encapsulate behavior so that we can separate the command logic from the Client issuing the command.
* it is a simple pattern to use when building commandline programs.
* It is also really helpful when adding additional capabilities such as Validation or Undo. it is easy to imagine that arguments to a command have to be validated before the command is executed.
* Exposing a single consistent way to call for validation fits this pattern nicely.