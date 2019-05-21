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