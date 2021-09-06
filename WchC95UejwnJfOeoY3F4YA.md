#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures')
## CountedDictionary&lt;TKey,TValue&gt; Class
Implementation of an [System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') that counts the number of operations that has been performed on it.  
```csharp
public class CountedDictionary<TKey,TValue>
    where TKey : notnull
```
#### Type parameters
<a name='MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TKey'></a>
`TKey`  
The type of the keys in this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').
  
<a name='MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TValue'></a>
`TValue`  
The type of the values in this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CountedDictionary&lt;TKey,TValue&gt;  
### Constructors

***
[CountedDictionary()](6Tr0jtFhk3XoFGqoQR5f0g 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.CountedDictionary()')

Constructor for a [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  

***
[CountedDictionary(Dictionary&lt;TKey,TValue&gt;, Counter)](IFh2XUzNr1oQbNi7OnM8UA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.CountedDictionary(System.Collections.Generic.Dictionary&lt;TKey,TValue&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Constructor for a [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') that contains the same values as [dictionary](IFh2XUzNr1oQbNi7OnM8UA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__CountedDictionary(System_Collections_Generic_Dictionary_TKey_TValue__MulticutInTrees_CountedDatastructures_Counter)_dictionary 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.CountedDictionary(System.Collections.Generic.Dictionary&lt;TKey,TValue&gt;, MulticutInTrees.CountedDatastructures.Counter).dictionary'), and which values will be updated along with those in [dictionary](IFh2XUzNr1oQbNi7OnM8UA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__CountedDictionary(System_Collections_Generic_Dictionary_TKey_TValue__MulticutInTrees_CountedDatastructures_Counter)_dictionary 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.CountedDictionary(System.Collections.Generic.Dictionary&lt;TKey,TValue&gt;, MulticutInTrees.CountedDatastructures.Counter).dictionary').  
### Properties

***
[Dictionary](KMNw8up7X4OHCfyupjei_g 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.Dictionary')

The internal [System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') that contains the collection of elements in this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  

***
[this[TKey, Counter]](ooprNK8my7vdntCQ+vmPGA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.this[TKey, MulticutInTrees.CountedDatastructures.Counter]')

Gets or sets the [TValue](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TValue 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TValue') associated with [key](ooprNK8my7vdntCQ+vmPGA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__this_TKey_MulticutInTrees_CountedDatastructures_Counter__key 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.this[TKey, MulticutInTrees.CountedDatastructures.Counter].key') in this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  
### Methods

***
[Add(TKey, TValue, Counter)](Z8yO7ABPlu19RGUPhXLeqw 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.Add(TKey, TValue, MulticutInTrees.CountedDatastructures.Counter)')

Add an element to this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  

***
[Clear(Counter)](HMlzdjeDg3ucsy1606c25A 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.Clear(MulticutInTrees.CountedDatastructures.Counter)')

Removes all elements from this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  

***
[ContainsKey(TKey, Counter)](S7fOCtC8UjIkOMUa36Ocew 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.ContainsKey(TKey, MulticutInTrees.CountedDatastructures.Counter)')

Checks whether this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') contains a key [key](S7fOCtC8UjIkOMUa36Ocew#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__ContainsKey(TKey_MulticutInTrees_CountedDatastructures_Counter)_key 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.ContainsKey(TKey, MulticutInTrees.CountedDatastructures.Counter).key').  

***
[Count(Counter)](bbKXo7N3hM6Ce3j4oMPfUA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.Count(MulticutInTrees.CountedDatastructures.Counter)')

Returns the number of elements in this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  

***
[GetCountedEnumerable(Counter)](beI2Lk8FapEPV_o6n95uWw 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.GetCountedEnumerable(MulticutInTrees.CountedDatastructures.Counter)')

Returns the [CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;') that can be used to enumerate over this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  

***
[GetKeys(Counter)](Y7uIbCaTAeafGc5qbmLfNw 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.GetKeys(MulticutInTrees.CountedDatastructures.Counter)')

Gets all the keys in this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  

***
[GetValues(Counter)](Wp6GpaRQHAn+y1jCQtT0ng 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.GetValues(MulticutInTrees.CountedDatastructures.Counter)')

Gets all the values in this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  

***
[Remove(TKey, Counter)](PncaDdU2sdln0Ijc4i7bqQ 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.Remove(TKey, MulticutInTrees.CountedDatastructures.Counter)')

Removes an item with [key](PncaDdU2sdln0Ijc4i7bqQ#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__Remove(TKey_MulticutInTrees_CountedDatastructures_Counter)_key 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.Remove(TKey, MulticutInTrees.CountedDatastructures.Counter).key') as key from this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  

***
[TryGetValue(TKey, TValue, Counter)](E1BeqzQUer8rwnkxMkHB6w 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TryGetValue(TKey, TValue, MulticutInTrees.CountedDatastructures.Counter)')

Try to get the value of a given [TKey](WchC95UejwnJfOeoY3F4YA#MulticutInTrees_CountedDatastructures_CountedDictionary_TKey_TValue__TKey 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;.TKey') from this [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;').  
