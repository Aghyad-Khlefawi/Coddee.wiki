## LinqRepositoryBase
A base implementation for a [ILinqRepository](./ILinqRepository) repository.

### Type parameters
|Name|Description|
|----|-----------| 
|TDataContext|The LinqToSQL DataContext type|

### Methods
|Name|Description|
|----|-----------|
|Initialize([LinqDBManager](./LinqDBManager),[IRepositoryManager](./IRepositoryManager),[IObjectMapper](./IObjectMapper),Type)|Does the required initialization for the repository|
|Execute(Action[TDataContext])|Execute an action on the database context without returning a value|
|Execute(Func[TDataContext,TResult])|Execute a function on the database context and then return a value|
|TransactionalExecute(Action[TDataContext,DbTransaction])|Execute an action on the database context without returning a value. The action will be wrapped with a transaction. The caller is reasonable for calling transaction.Commit.|
|TransactionalExecute(Action[TDataContext,DbTransaction,TResult])|Execute an action on the database contextand then return a value. The action will be wrapped with a transaction. The caller is reasonable for calling transaction.Commit.|
|GetServerUTCDate(DataContext)|Returns the UTC time form the connected SQL Server|

