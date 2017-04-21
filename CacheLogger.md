An [ILogger](./ILogger) saves the log records in memory.

### Methods
|Name|Description|
|----|-----------|
|GetLog|Returns a collection of [LogRecord](./LogRecord)|

C# Example: 
```C#
CacheLogger logger = new CacheLogger();
logger.Initialize(LogRecordTypes.Debug);
logger.Log("Coddee","A simple log",LogRecordTypes.Information);
//Returns the logs.
IEnumerable<LogRecord> logs = logger.GetLog();
```
