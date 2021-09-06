#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures').[CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')
## CountedCollection&lt;T&gt;.RemoveFromStart(int, Counter) Method
Remove [count](aGUNG7svAEvItS9gN9iQDw#MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromStart(int_MulticutInTrees_CountedDatastructures_Counter)_count 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromStart(int, MulticutInTrees.CountedDatastructures.Counter).count') elements from the start of this collection.  
```csharp
public System.Collections.Generic.IEnumerable<T> RemoveFromStart(int count, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromStart(int_MulticutInTrees_CountedDatastructures_Counter)_count'></a>
`count` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of elements to remove.
  
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromStart(int_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that should be used for this operation.
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T')s that were removed.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [counter](aGUNG7svAEvItS9gN9iQDw#MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromStart(int_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromStart(int, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Thrown when [count](aGUNG7svAEvItS9gN9iQDw#MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromStart(int_MulticutInTrees_CountedDatastructures_Counter)_count 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromStart(int, MulticutInTrees.CountedDatastructures.Counter).count') is negative.
