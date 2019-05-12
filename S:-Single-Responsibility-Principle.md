# Single Responsibility Principle
* A class should have only one reason to change
* Every class or module should have responsibility over a single part of the functionality provided by the software, and that responsibility should be entirely encapsulated by the class

# Motivation behind the usage of SOLID principles
* Maintainability -  Maintainable systems are important to the organization.
* Testability - TDD is required when we design and develop large scale systems
* Flexibility and Extensibility 
* Parallel development
* Loose coupling
* SOLID principle and design patterns plays huge role in above motivation

# Achieve the below by following SRP : 
* Each class and module should focus on a single task at a time
* Everything in a class should be related to that single purpose
* There can be many member in the class as long as they related to the single responsibilty
* With SRP, classes become smaller and leaner
* Code is less fragile 

# Motivating Example 1:
SRP is going to be applied on below
```
interface IUser
{
bool Login(string username, string password)
bool Register(string username, string password)
bool LogError(string error)
bool SendEmail(string emailContent)
}
```
After taking a deep look at above, as per SRP guideline LogError & SendEmail are not belongs to login, so it will get moved to different interfaces, Logger interface for LogError method, Email interface for SendEmail method.

After applying SRP it becomes,
```
interface IUser
{
bool Login(string username, string password)
bool Register(string username, string password)
}
interface ILogger
{
bool LogError(string error)
}
interface IEmail 
{
bool SendEmail(string emailContent)
}
```

# Motivating Example 2:
SRP is going to be applied on below
```
interface DataBackup
{
bool ConnectDatabase(string username, string password)
bool RunBackup(string server, string client, string pool)
bool VerifyBackup(string backup)
bool ReportBackup(string reportingserver, string backup)
}
```

After applying SRP it becomes,

```
interface DataBackup
{
bool ConnectDatabase(string username, string password)
bool RunBackup(string server, string client, string pool)
}

interface Verify
{
bool VerifyBackup(string backup)
}

interface Report
{
bool ReportBackup(string reportingserver, string backup)
}
```