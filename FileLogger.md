An [ILogger](./ILogger) that writes to a file.

C# Example: 
```C#
FileLogger logger = new FileLogger();
logger.Initialize(LogRecordTypes.Debug,"log.txt");
logger.Log("Coddee","A simple log",LogRecordTypes.Information);

//Writes to the file
//[4/21/2017 4:36:55 PM]  [Information]  [Coddee]  A simple log
```
