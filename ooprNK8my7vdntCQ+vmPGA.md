#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures').[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;')
## CountedDictionary&lt;TKey,TValue&gt;.this[TKey, Counter] Property
Gets or sets the [TValue](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TValue 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TValue') associated with [key](ooprNK8my7vdntCQ+vmPGA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__this_TKey_MulticutInTrees_CountedDatastructures_Counter__key 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.this[TKey, MulticutInTrees.CountedDatastructures.Counter].key') in this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  
```csharp
public TValue this[TKey key, MulticutInTrees.CountedDatastructures.Counter counter] { get; set; }
```
#### Parameters
<a name='MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__this_TKey_MulticutInTrees_CountedDatastructures_Counter__key'></a>
`key` [TKey](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TKey 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TKey')  
The [TKey](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TKey 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TKey') of the [TValue](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TValue 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TValue') we want to get or set.
  
<a name='MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__this_TKey_MulticutInTrees_CountedDatastructures_Counter__counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for performance measurement.
  
#### Property Value
[TValue](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TValue 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TValue')
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [counter](ooprNK8my7vdntCQ+vmPGA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__this_TKey_MulticutInTrees_CountedDatastructures_Counter__counter 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.this[TKey, MulticutInTrees.CountedDatastructures.Counter].counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
