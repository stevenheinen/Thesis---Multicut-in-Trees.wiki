#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures').[CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;')
## CountedEnumerable&lt;T&gt;.CountedEnumerable(IEnumerable&lt;T&gt;, Counter) Constructor
Constructor for a [CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;').  
```csharp
public CountedEnumerable(System.Collections.Generic.IEnumerable<T> enumerable, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_CountedDatastructures_CountedEnumerable_T__CountedEnumerable(System_Collections_Generic_IEnumerable_T__MulticutInTrees_CountedDatastructures_Counter)_enumerable'></a>
`enumerable` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](_MC45ZAEDjFaBQfPmR_07w#MulticutInTrees_CountedDatastructures_CountedEnumerable_T__T 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') we want to enumerate over.
  
<a name='MulticutInTrees_CountedDatastructures_CountedEnumerable_T__CountedEnumerable(System_Collections_Generic_IEnumerable_T__MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](PeATOCLmpEoYRx3Btw6FBg 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;.Counter') used for performance measurement.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [enumerable](k0vee3TP6GQam0nmfU5XuQ#MulticutInTrees_CountedDatastructures_CountedEnumerable_T__CountedEnumerable(System_Collections_Generic_IEnumerable_T__MulticutInTrees_CountedDatastructures_Counter)_enumerable 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;.CountedEnumerable(System.Collections.Generic.IEnumerable&lt;T&gt;, MulticutInTrees.CountedDatastructures.Counter).enumerable') or [counter](k0vee3TP6GQam0nmfU5XuQ#MulticutInTrees_CountedDatastructures_CountedEnumerable_T__CountedEnumerable(System_Collections_Generic_IEnumerable_T__MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;.CountedEnumerable(System.Collections.Generic.IEnumerable&lt;T&gt;, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
