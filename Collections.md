### AsyncObservableCollection
This collection is a simple implementation of a ObservableCollection that is thread safe, this collection is very useful in WPF applications or in any application that requires a single thread to interact with the collection.
For example in a WPF application if you bind a collection to a list of any UI element then only the UI thread must add or edit the list.

#### Added Methods
|Name|Description|
|----|-----------|
|Fill|Copy the content of another collection|
|FillAsync|Insert the result of a Task<collection> to the collection|

#### Added Properties
|Name|Description|
|----|-----------|
|IsBusy|This property will be set to true when the FillAsync method is executing and false when is completed (Useful to bind to a busy indicator)
|SelectedItem|Holds a reference to the selected item in the collection (Can be bound to SelectedItem property of a list or grid)

#### Added Events
|Name|Description|
|----|-----------|
|SelectedItemChanged|Triggered when the setter on the SelectedItem Property is called


C# Example: 
```C#

```

1- Set the owning thread in start of the application
```C#
UISynchronizationContext.SetContext(SynchronizationContext.Current);
```
2- 