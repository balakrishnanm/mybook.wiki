# Stub : 
Stub is an object that holds predefined data and uses it to answer calls during tests. It is used when we cannot or don’t want to involve objects that would answer with real data or have undesirable side effects.

A stub is any testable that has very simple implementation with basically no logic or behavior. So you would have a class that implements the dependency you are faking for testing purposes and the methods would just be stubbed out with set responses.


Let us take application which talks to database,
```
from dbconnect import DatabaseConnect

class DbOperations(object):
    def __init__(self, username, password):
        self.connect = DatabaseConnect(username, password)

    def select_sql(self):
        sql = "select DATABASE_NAME from m_databases"
        return self.connect.execute_sql(sql)
    
    def get_dbname(self):
        self.dbname = self.select_sql()
        print(self.dbname)
        return self.dbname
```

This class DbOperations() creates database connection using DatabaseConnect() class and perform sql operations. DatabaseConnect() class will create connection object with arguments received in init method( username, password  ) and contains one more method to execute_sql to execute sql.

Now the situation is that DbOperations() can not be tested unless you have database connectivity. Here, the dependency is DatabaseConnect() so need to implement a fake DatabaseConnect() class but before that DbOperations() should have the provision to allow using fake database connection,

```
from dbconnect import DatabaseConnect

class DbOperations(object):
    def __init__(self, connect=None, username=None, password=None):
        self.connect = connect or DatabaseConnect(username, password)

    def select_sql(self):
        sql = "select DATABASE_NAME from m_databases"
        return self.connect.execute_sql(sql)
    
    def get_dbname(self):
        self.dbname = self.select_sql()
        print(self.dbname)
        return self.dbname
```

Now __init__ method arguments are optional, also it has to provision to accept connect object as argument. 

To test get_dbname() method, i would create fake database connect class which implements execute_sql() method and that just returns sample data.

```
import unittest

from db_operations import DbOperations

class DbOperationsTest(unittest.TestCase):
    def test_get_databasename_list(self):
        Obj = DbOperations(TestConnect())
        self.assertEqual(Obj.get_dbname(),'ABC')


class TestConnect(object):
    def execute_sql(self, sql):
        return 'ABC'
```

# Mock : 
Here we will be rewriting stub test case using Mock but before that you need to install mock package

```
$ pip install mock
```

Create testable object DatabaesConnect object with MagicMock with dummy credentials, set the return value for the function that will get tested, 
```
import unittest

from db_operations import DbOperations
from dbconnect import DatabaseConnect
try:
    from unittest.mock import MagicMock
except ImportError:
    from mock import MagicMock

class DbOperationsTest(unittest.TestCase):
    def test_get_databasename_list(self):
        test_connect = MagicMock(DatabaseConnect("user","pass"))
        test_connect.execute_sql.return_value = 'ABC'
        Obj = DbOperations(test_connect)
        self.assertEqual(Obj.get_dbname(),'ABC')
```
Run this test case,
```
$ python.exe -m unittest -v test_dboperations
````

Test ran successfully with mock testable
```
test_get_databasename_list (test_dboperations.DbOperationsTest) ... connected
ABC
ok

----------------------------------------------------------------------
Ran 1 test in 0.002s

OK
```

# Fake : 
Fakes are objects that have working implementations, but not same as production one. Usually they take some shortcut and have simplified version of production code.

Let us take a example which deals with reading content/configuration parameters from a configuration file,

```
# File : FileOperations.py
class FileAccessWrapper(object):
    def __init__(self, filename):
        self.filename =  filename

    def open_file(self):
        fh = open(self.filename, 'r')
        return fh

class FileOperations(object):
    def __init__(self, file_access):
        self.config_server = None
        self.file_handler = file_access

    def read_configserver(self):
        with self.file_handler.open_file() as f:
            while True:
                line = f.readline()
                if not line:
                    break
                line = line.rstrip()
                if "ConfigServer" in line:
                    self.config_server = line
                    break
        return self.config_server
```
In above, FileOperations class opens a file using FileAccessWrapper class, the method read_configserver is to read through the file and return if it contains a line with pattern "ConfigServer".

Using this in main program,
```
from FileOperations import FileOperations,FileAccessWrapper

FileObj = FileOperations(FileAccessWrapper("config.txt"))
print(FileObj.read_configserver())


```

Now we need to write a test case to test this class,
```
import unittest
import tempfile
import os

from FileOperations import FileOperations, FileAccessWrapper

class FileOpsTest(unittest.TestCase):
    def test_read_config_srv_from_file(self):
        filename = os.path.join(tempfile.gettempdir(),"test_config.txt")
        f = open(filename,'w')
        f.write("ConfigServer=internasrv1971\n")
        f.close()
        FileObj = FileOperations(FileAccessWrapper(filename))
        line = FileObj.read_configserver()
        self.assertEqual(line,"ConfigServer=internasrv1971")
```
in above, it created a test config file, passed to FileOperations to get the test executed. Here this test is accessing the file system to create dummy file.

FileOperations is testable because it receives file_access object as argument, so instead of FileAccessWrapper() object 
 we will pass fake object.

```
import unittest
import tempfile
import os
import io

from FileOperations import FileOperations, FileAccessWrapper

class FileOpsTest(unittest.TestCase):
    def test_read_config_srv_from_file(self):
        filename = os.path.join(tempfile.gettempdir(),"test_config.txt")
        f = open(filename,'w')
        f.write("ConfigServer=internasrv1971\n")
        f.close()
        FileObj = FileOperations(FileAccessWrapper(filename))
        line = FileObj.read_configserver()
        self.assertEqual(line,"ConfigServer=internasrv1971")
    
    def test_read_config_srv_from_fake_file(self):
        FileObj = FileOperations(FakeFileWrapper(u"ConfigServer=internasrv1971"))
        line = FileObj.read_configserver()
        self.assertEqual(line,"ConfigServer=internasrv1971")
    

class FakeFileWrapper(object):
    def __init__(self, text):
        self.text = text
    
    def open_file(self):
        return io.StringIO(self.text)
```

so io.StringIO allows you to create fake file object and we pass that to the second test case as an argument FileOperations class.


