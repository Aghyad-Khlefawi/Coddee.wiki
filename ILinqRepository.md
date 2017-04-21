An interface that extends [IRepository](./IRepository) and defines the minimum requirements for a LinqToSQL repository.

### Type parameters
|Name|Description|
|----|-----------| 
|TDataContext|The LinqToSQL DataContext type|

### Methods
|Name|Description|
|----|-----------|
|Initialize([LinqDBManager](./LinqDBManager),[IRepositoryManager](./IRepositoryManager),[IObjectMapper](./IObjectMapper),Type)|Does the required initialization for the repository|

### Remarks
See [LinqRepositoryBase](./LinqRepositoryBase) for examples.