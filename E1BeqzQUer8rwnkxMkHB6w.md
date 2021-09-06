#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures').[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;')
## CountedDictionary&lt;TKey,TValue&gt;.TryGetValue(TKey, TValue, Counter) Method
Try to get the value of a given [TKey](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TKey 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TKey') from this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  
```csharp
public bool TryGetValue(TKey key, out TValue value, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TryGetValue(TKey_TValue_MulticutInTrees_CountedDatastructures_Counter)_key'></a>
`key` [TKey](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TKey 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TKey')  
The [TKey](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TKey 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TKey') of the value asked.
  
<a name='MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TryGetValue(TKey_TValue_MulticutInTrees_CountedDatastructures_Counter)_value'></a>
`value` [TValue](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TValue 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TValue')  
The [TValue](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TValue 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TValue') corresponding to [key](E1BeqzQUer8rwnkxMkHB6w#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TryGetValue(TKey_TValue_MulticutInTrees_CountedDatastructures_Counter)_key 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TryGetValue(TKey, TValue, MulticutInTrees.CountedDatastructures.Counter).key'), if it exists.
  
<a name='MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TryGetValue(TKey_TValue_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for performance measurement.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the element with [key](E1BeqzQUer8rwnkxMkHB6w#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TryGetValue(TKey_TValue_MulticutInTrees_CountedDatastructures_Counter)_key 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TryGetValue(TKey, TValue, MulticutInTrees.CountedDatastructures.Counter).key') is present, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [counter](E1BeqzQUer8rwnkxMkHB6w#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TryGetValue(TKey_TValue_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TryGetValue(TKey, TValue, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
