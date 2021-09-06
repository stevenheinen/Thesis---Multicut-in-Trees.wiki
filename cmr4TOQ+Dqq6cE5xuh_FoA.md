#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures').[CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')
## CountedCollection&lt;T&gt;.GetCountedEnumerable(Counter) Method
Returns an [CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;') that can be used to iterate over this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').  
```csharp
public MulticutInTrees.CountedDatastructures.CountedEnumerable<T> GetCountedEnumerable(MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__GetCountedEnumerable(MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that counts how many operations this [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') executed.
  
#### Returns
[MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;')[T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T')[&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;')  
An [CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;') that can be used to iterate over this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [counter](cmr4TOQ+Dqq6cE5xuh_FoA#MulticutInTrees_CountedDatastructures_CountedCollection_T__GetCountedEnumerable(MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.GetCountedEnumerable(MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
