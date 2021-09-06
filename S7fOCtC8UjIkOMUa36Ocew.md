#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures').[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;')
## CountedDictionary&lt;TKey,TValue&gt;.ContainsKey(TKey, Counter) Method
Checks whether this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') contains a key [key](S7fOCtC8UjIkOMUa36Ocew#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__ContainsKey(TKey_MulticutInTrees_CountedDatastructures_Counter)_key 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.ContainsKey(TKey, MulticutInTrees.CountedDatastructures.Counter).key').  
```csharp
public bool ContainsKey(TKey key, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__ContainsKey(TKey_MulticutInTrees_CountedDatastructures_Counter)_key'></a>
`key` [TKey](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TKey 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TKey')  
The [TKey](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TKey 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TKey') for which we want to know if it is present in this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').
  
<a name='MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__ContainsKey(TKey_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for performance measurement.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') contains an element with [key](S7fOCtC8UjIkOMUa36Ocew#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__ContainsKey(TKey_MulticutInTrees_CountedDatastructures_Counter)_key 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.ContainsKey(TKey, MulticutInTrees.CountedDatastructures.Counter).key') as key, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [counter](S7fOCtC8UjIkOMUa36Ocew#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__ContainsKey(TKey_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.ContainsKey(TKey, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
