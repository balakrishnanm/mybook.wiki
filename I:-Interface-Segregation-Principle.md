# Interface Segragation Principle
* "No client should be forced to use methods it does not use"
* One fat interface need to be split to many smaller and relevant interfaces so that clients can know the interfaces that are relevant to them
* The ISP was first used and formulated by Robert C. Martin for consulting for Xerox

# Case study
## Problem : 
* Xerox had created a new printer system that could perform a variety of tasks such as stapling and faxing along with the regular printing task.
* The software for the system was created from group up
* Modifications and Deployment to the system became more complex.
* Because of this design, even the smaller change would take redeployment cycle of an hour which made development nearly impossible.
* The design problem was that single job class was used by almost all of the tasks. So staple job would know all methods of the print job even though it doesnt use.

## Solution : 
* Robert C. Martin suggested solution to Xerox for Interface Segregation Principle.
* One large job class is segregated to mutiple interfaces depending on the requirement.
* Instead of job class, a staple interface and print interfaces created which will get used by staple job or print job class respectively.

# Motivating Example : 
```
public interface IPrintTasks
{
    bool PrintContent(string content);
    bool ScanContent(string content);
    bool FaxContent(string content);
    bool PhotoCopyContent(string content);
}
```

If HR printer uses this interface so it needs to implement these interface methods,
```
class HPLaserJet : IPrintTasks
{
    public pool PrintContent(string content)
    {
        Console.WriteLine("Print done");
        return true;
    }
    public pool ScanContent(string content)
    {
        Console.WriteLine("Scan done");
        return true;
    }
    public pool FaxContent(string content)
    {
        Console.WriteLine("Fax done");
        return true;
    }
    public pool PhotoCopyContent(string content)
    {
        Console.WriteLine("PhotoCopy done");
        return true;
    }
}
```

Problem 1 : The problem starts when I have a CannonMG printer that supports Print, Scan & Photocopy and that doesnt have ability to support Fax the content. Even though this printer cannot support Fax, it is enforced to implement all methods of IPrintTasks interface,
```
class CannonMG : IPrintTasks
{
    public pool PrintContent(string content)
    {
        Console.WriteLine("Print done");
        return true;
    }
    public pool ScanContent(string content)
    {
        Console.WriteLine("Scan done");
        return true;
    }
    public pool FaxContent(string content)
    {
         throw new NotImplementedException()
    }
    public pool PhotoCopyContent(string content)
    {
        Console.WriteLine("PhotoCopy done");
        return true;
    }
}
```

Problem 2 : New printers started support printing of duplex content, so for this you need to edit IPrintTasks for adding new method,
```
public interface IPrintTasks
{
    bool PrintContent(string content);
    bool ScanContent(string content);
    bool FaxContent(string content);
    bool PhotoCopyContent(string content);
    bool PrintDuplexContent(string content);
}
```
The problem, when you add new method, all the clients which are using this interface has to implement this newly added method.

Both of this problem can be solved by break down this fat interface IPrintTasks in to smaller interfaces by ISP,
```
public interface IPrintTasks
{
    bool PrintContent(string content);
    bool ScanContent(string content);
    bool PhotoCopyContent(string content);
}
public interface IFaxContent
{
    bool FaxContent(string content);
}
public interface IPrintDuplex
{
    bool PrintDuplexContent(string content);
}

```
The IPrintTasks interface is divided as above, so a basic printer can perform operations such as Print, Scan & PhotoCopy. Advanced printer can perform Fax or PrintDuplex so those methods are separated into different interfaces ( IFaxContent, IPrintDuplex).
