#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures').[CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')
## CountedCollection&lt;T&gt;.First(Func&lt;T,bool&gt;, Counter) Method
Returns the first element in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') that fits [predicate](9mOOZ+Ess3jUGzOHfxWRLg#MulticutInTrees_CountedDatastructures_CountedCollection_T__First(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.First(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).predicate').  
```csharp
public T First(System.Func<T,bool> predicate, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__First(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate'></a>
`predicate` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
The condition that determines which element we return.
  
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__First(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that should be used for this operation.
  
#### Returns
[T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T')  
The [T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T') that is the first element in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') that passes [predicate](9mOOZ+Ess3jUGzOHfxWRLg#MulticutInTrees_CountedDatastructures_CountedCollection_T__First(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.First(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).predicate').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [predicate](9mOOZ+Ess3jUGzOHfxWRLg#MulticutInTrees_CountedDatastructures_CountedCollection_T__First(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.First(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).predicate') or [counter](9mOOZ+Ess3jUGzOHfxWRLg#MulticutInTrees_CountedDatastructures_CountedCollection_T__First(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.First(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
