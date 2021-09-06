#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures').[CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')
## CountedCollection&lt;T&gt;.Add(T, Counter) Method
Adds an item to this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').  
```csharp
public void Add(T item, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__Add(T_MulticutInTrees_CountedDatastructures_Counter)_item'></a>
`item` [T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T')  
The [T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T') to be added.
  
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__Add(T_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that should be used for this operation.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [item](mxCBnlICWMpF+TKWW9vf+Q#MulticutInTrees_CountedDatastructures_CountedCollection_T__Add(T_MulticutInTrees_CountedDatastructures_Counter)_item 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Add(T, MulticutInTrees.CountedDatastructures.Counter).item') or [counter](mxCBnlICWMpF+TKWW9vf+Q#MulticutInTrees_CountedDatastructures_CountedCollection_T__Add(T_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Add(T, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[AlreadyPresentException](MF7ElYc74GQXKn_TF4CdYA 'MulticutInTrees.Exceptions.AlreadyPresentException')  
Thrown when [item](mxCBnlICWMpF+TKWW9vf+Q#MulticutInTrees_CountedDatastructures_CountedCollection_T__Add(T_MulticutInTrees_CountedDatastructures_Counter)_item 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Add(T, MulticutInTrees.CountedDatastructures.Counter).item') is already present in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').
