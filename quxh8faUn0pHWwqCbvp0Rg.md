#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures').[CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')
## CountedCollection&lt;T&gt;.RemoveFromStartWhile(Func&lt;T,bool&gt;, Counter) Method
Removes elements from the start of this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') while [predicate](quxh8faUn0pHWwqCbvp0Rg#MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromStartWhile(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromStartWhile(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).predicate') is [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').  
```csharp
public System.Collections.Generic.IEnumerable<T> RemoveFromStartWhile(System.Func<T,bool> predicate, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromStartWhile(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate'></a>
`predicate` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
[System.Func&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2') that is used to determine which elements to remove.
  
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromStartWhile(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that should be used for this operation.
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T')s that were removed.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [predicate](quxh8faUn0pHWwqCbvp0Rg#MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromStartWhile(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromStartWhile(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).predicate') or [counter](quxh8faUn0pHWwqCbvp0Rg#MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromStartWhile(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromStartWhile(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
