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



# Mock advanced : 
Mock are like stub, they both return hard coded values, unlike stubs though, mock makes assertions about what is happened in the test case. A mock can cause the test to fail but stub wont.

Three kinds of Assert
* Check the return value or an exception
* Check a state change ( use public API )
* Check a method call ( use a mock or spy) - with mock you will be able to check that a particular method call was made to a particular object with particular arguments and fail the test if that was not called as intended.

Let us build a simple web application, which will take a request and return "hello world", and the important part is that it should single sign on to have the user login only once and access all of services,

                                               
                                                      +-----------------------------------+
    +---------------------------------+               | My Service                        |
    | MyServiceTest                   |     /--------->                                   |
    |                                 |   /           | + handle(request, token)          |
    | + test_valid_token              | /             |                                   |
    | + test_invalid_token            |               +-----------------------------------+
    +---------------------------------+                    /
                                                          /
                                                +------------------------------------+
                                                |  SSORegistry                       |
                                                |                                    | 
                                                | + register(id) :token              |
                                                | + is_valid(token)                  |
                                                | + unregister(token)                |
                                                +------------------------------------+


As we can not have actual single sign registry on here, so we are creating fake implementation which register your token.

```
# File : fake_single_sign_on_registry.py
class FakeSingleSignOnRegistry(object):
    def __init__(self):
        self.tokens = set()
    
    def register(self, credentials):
        if are_valid(credentials):
            token=SSOToken()
            self.tokens.add(token)
            return token
    
    def is_valid(self, token):
        return token in self.tokens
    
    def end_session(self, token):
        self.tokens.remove(token)
    
class SSOToken(object):
    pass

def are_valid(credentials):
    return True
```


```
# file : my_service.py
class MyService(object):
    def __init__(self, sso_registry):
        self.sso_registry = sso_registry
    
    def handle_request(self, request, token):
        if self.sso_registry.is_valid(token):
            return "hello world"
        return "please enter your login details"
```

```
# file : test_my_service.py
import unittest

from my_service import MyService
from fake_single_sign_on_registry import *

class MyServiceTest(unittest.TestCase):
    def test_invalid_token(self):
        registry = FakeSingleSignOnRegistry()
        my_service = MyService(registry)

        response = my_service.handle_request("do stuff", token=None)
        self.assertIn("please enter your login details", response)

    def test_valid_token(self):
        registry = FakeSingleSignOnRegistry()
        token = registry.register("valid credentials")
        my_service = MyService(registry)

        response = my_service.handle_request("do stuff", token)
        self.assertIn("hello world", response)
```
So we have written two test cases, in first testcase, token is None so in web application we will get redirected to login page, so it just does assertion for some failure message.

In test case 2, we pass valid token created using FakeSingleSignOnRegistry class and that gets asserted.

In function handle_request() of MyService class, we need test if it actually calling is_valid() method with expected arguments(token) because the test case 2 will also pass if we simply written like,
```
    def handle_request(self, request, token):
        if token:
            return "hello world"
        return "please enter your login details"
```
In above, it doesnt checking your token is valid with single sign on registry, it simply provides response for any token.

So to test if a method is called with expected arguments we can use mock, for this web application, need to implement one more class MockSingleSignOnRegistry as we have to tell what arguments it should expect and what return value it should give. we should also say how mock should react for is_valid() method when it is called, if arguments are incorrect then it will throw exception. Also if is_valid() is never called by handle_request() then also the test will get fail because it records it with line `self.is_valid_was_called=True`
```
class MockSingleSignOnRegistry(object):
    def __init__(self, expected_token, token_is_valid=True):
        self.expected_token = expected_token
        self.token_is_valid = token_is_valid
        self.is_valid_was_called = False
    
    def is_valid(self, token):
        self.is_valid_was_called=True
        if not token == self.expected_token:
            raise Exception("This mock was given an unexpected argument. Expected {0} got {1}".format(self.expected_token, token))
        return self.token_is_valid
    
class FakeSingleSignOnRegistry(object):
    def __init__(self):
        self.tokens = set()
    
    def register(self, credentials):
        if are_valid(credentials):
            token=SSOToken()
            self.tokens.add(token)
            return token
    
    def is_valid(self, token):
        return token in self.tokens
    
    def end_session(self, token):
        self.tokens.remove(token)
    
class SSOToken(object):
    pass

def are_valid(credentials):
    return True
```

Also test case 3 and 4 are written to test is_valid was called with correct arguments,

```
import unittest

from my_service import MyService
from fake_single_sign_on_registry import *

class MyServiceTest(unittest.TestCase):
    def test_invalid_token(self):
        registry = FakeSingleSignOnRegistry()
        my_service = MyService(registry)

        response = my_service.handle_request("do stuff", token=None)
        self.assertIn("please enter your login details", response)

    def test_valid_token(self):
        registry = FakeSingleSignOnRegistry()
        token = registry.register("valid credentials")
        my_service = MyService(registry)

        response = my_service.handle_request("do stuff", token)
        self.assertIn("hello world", response)
    
    def test_invalid_token_with_mock(self):
        token = SSOToken()
        registry = MockSingleSignOnRegistry(expected_token=token, token_is_valid=False)
        my_service = MyService(registry)

        response = my_service.handle_request("do stuff", token=token)
        self.assertTrue(registry.is_valid_was_called)
    
    def test_valid_token_with_mock(self):
        token = SSOToken()
        registry = MockSingleSignOnRegistry(expected_token=token, token_is_valid=True)
        my_service = MyService(registry)

        response = my_service.handle_request("do stuff", token=token)
        self.assertTrue(registry.is_valid_was_called)
```

Now all 4 tests gets executed successfully. As you have seen, for test 3 and test 4 we are not checking a return value,  instead this is testing that is_valid() method was called or not.

```
$ python -m unittest -v test_my_service
test_invalid_token (test_my_service.MyServiceTest) ... ok
test_invalid_token_with_mock (test_my_service.MyServiceTest) ... ok
test_valid_token (test_my_service.MyServiceTest) ... ok
test_valid_token_with_mock (test_my_service.MyServiceTest) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.002s

OK
```

Suppose if handle_request() method gets called with empty/None token value, then our test should fail
```
    def handle_request(self, request, token):
        if self.sso_registry.is_valid(None):
            return "hello world"
        return "please enter your login details"
```

Now the test case 3 and 4 are failed because the arguments of is_valid() are incorrect. Also test case 2 ( test_valid_token ) is failed because it didnt return "hello world" as response.
```
$ python -m unittest -v test_my_service
test_invalid_token (test_my_service.MyServiceTest) ... ok
test_invalid_token_with_mock (test_my_service.MyServiceTest) ... ERROR
test_valid_token (test_my_service.MyServiceTest) ... FAIL
test_valid_token_with_mock (test_my_service.MyServiceTest) ... ERROR

======================================================================
ERROR: test_invalid_token_with_mock (test_my_service.MyServiceTest)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "test_my_service.py", line 27, in test_invalid_token_with_mock
    response = my_service.handle_request("do stuff", token=token)
  File "my_service.py", line 6, in handle_request
    if self.sso_registry.is_valid(None):
  File "fake_single_sign_on_registry.py", line 30, in is_valid
    raise Exception("This mock was given an unexpected argument. Expected {0} got {1}".format(self.expected_token, token))
Exception: This mock was given an unexpected argument. Expected <fake_single_sign_on_registry.SSOToken object at 0x0000000005335710> got None

======================================================================
ERROR: test_valid_token_with_mock (test_my_service.MyServiceTest)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "test_my_service.py", line 35, in test_valid_token_with_mock
    response = my_service.handle_request("do stuff", token=token)
  File "my_service.py", line 6, in handle_request
    if self.sso_registry.is_valid(None):
  File "fake_single_sign_on_registry.py", line 30, in is_valid
    raise Exception("This mock was given an unexpected argument. Expected {0} got {1}".format(self.expected_token, token))
Exception: This mock was given an unexpected argument. Expected <fake_single_sign_on_registry.SSOToken object at 0x0000000005335710> got None

======================================================================
FAIL: test_valid_token (test_my_service.MyServiceTest)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "test_my_service.py", line 20, in test_valid_token
    self.assertIn("hello world", response)
AssertionError: 'hello world' not found in 'please enter your login details'

----------------------------------------------------------------------
Ran 4 tests in 0.004s

FAILED (failures=1, errors=2)
```
