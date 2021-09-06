#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures').[CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')
## CountedList&lt;T&gt;.Contains(T, Counter) Method
Checks whether this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;') contains a given element.  
```csharp
public bool Contains(T item, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_CountedDatastructures_CountedList_T__Contains(T_MulticutInTrees_CountedDatastructures_Counter)_item'></a>
`item` [T](dZ4rfi6LIrWN8oMtdGD_NA#MulticutInTrees_CountedDatastructures_CountedList_T__T 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.T')  
The [T](dZ4rfi6LIrWN8oMtdGD_NA#MulticutInTrees_CountedDatastructures_CountedList_T__T 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.T') for which we want to know if it is present in this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').
  
<a name='MulticutInTrees_CountedDatastructures_CountedList_T__Contains(T_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The counter used for performance measurement.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if [item](7CqQ79+VBPNsRWv6QQsRzw#MulticutInTrees_CountedDatastructures_CountedList_T__Contains(T_MulticutInTrees_CountedDatastructures_Counter)_item 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.Contains(T, MulticutInTrees.CountedDatastructures.Counter).item') is present in this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;'), [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [counter](7CqQ79+VBPNsRWv6QQsRzw#MulticutInTrees_CountedDatastructures_CountedList_T__Contains(T_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.Contains(T, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
