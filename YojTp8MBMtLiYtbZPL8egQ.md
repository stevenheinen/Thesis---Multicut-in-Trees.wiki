#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures').[CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')
## CountedCollection&lt;T&gt;.Count(Func&lt;T,bool&gt;, Counter) Method
Counts the number of elements in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') that return [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') on [predicate](YojTp8MBMtLiYtbZPL8egQ#MulticutInTrees_CountedDatastructures_CountedCollection_T__Count(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Count(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).predicate').  
```csharp
public int Count(System.Func<T,bool> predicate, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__Count(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate'></a>
`predicate` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
The [System.Func&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2') that functions as the counting condition.
  
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__Count(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that should be used for this operation.
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
An [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') that represents the number of elements in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') that fit [predicate](YojTp8MBMtLiYtbZPL8egQ#MulticutInTrees_CountedDatastructures_CountedCollection_T__Count(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Count(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).predicate').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [predicate](YojTp8MBMtLiYtbZPL8egQ#MulticutInTrees_CountedDatastructures_CountedCollection_T__Count(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Count(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).predicate') or [counter](YojTp8MBMtLiYtbZPL8egQ#MulticutInTrees_CountedDatastructures_CountedCollection_T__Count(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Count(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
