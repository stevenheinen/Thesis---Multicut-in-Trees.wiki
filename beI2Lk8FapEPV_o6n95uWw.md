#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures').[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;')
## CountedDictionary&lt;TKey,TValue&gt;.GetCountedEnumerable(Counter) Method
Returns the [CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;') that can be used to enumerate over this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  
```csharp
public MulticutInTrees.CountedDatastructures.CountedEnumerable<System.Collections.Generic.KeyValuePair<TKey,TValue>> GetCountedEnumerable(MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__GetCountedEnumerable(MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for performance measurement.
  
#### Returns
[MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;')[System.Collections.Generic.KeyValuePair&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.KeyValuePair-2 'System.Collections.Generic.KeyValuePair`2')[TKey](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TKey 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TKey')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.KeyValuePair-2 'System.Collections.Generic.KeyValuePair`2')[TValue](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TValue 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TValue')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.KeyValuePair-2 'System.Collections.Generic.KeyValuePair`2')[&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;')  
A [CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;') that can be used to enumerate over this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [counter](beI2Lk8FapEPV_o6n95uWw#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__GetCountedEnumerable(MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.GetCountedEnumerable(MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
