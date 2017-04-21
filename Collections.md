# Collections

### AsyncObservableCollection
This collection is a simple implementation of a ObservableCollection that is thread safe, this collection is very useful in WPF applications or in any application that requires a single thread to interact with the collection.
For example in a WPF application if you bind a collection to a list of any UI element then only the UI thread must add or edit the list.

C# Example
Set the owning thread in start of the application
```C#
    UISynchronizationContext.SetContext(SynchronizationContext.Current);

```
