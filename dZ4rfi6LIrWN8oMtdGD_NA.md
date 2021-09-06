#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures')
## CountedList&lt;T&gt; Class
Implementation of an [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1') that counts the number of operations that has been performed on it.  
```csharp
public class CountedList<T>
    where T : notnull
```
#### Type parameters
<a name='MulticutInTrees_CountedDatastructures_CountedList_T__T'></a>
`T`  
The type of elements in this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CountedList&lt;T&gt;  
### Constructors

***
[CountedList()](SZRNP+zX98HTXSI5wq78kQ 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.CountedList()')

Constructor for a [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').  

***
[CountedList(IEnumerable&lt;T&gt;, Counter)](KdA71GBM05FRr5xjLRjcCw 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.CountedList(System.Collections.Generic.IEnumerable&lt;T&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Constructor for a [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;') with initial elements.  
### Properties

***
[List](9JTdB6BwLSBVlu9FUqnIkw 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.List')

The internal [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') that contains the collection of elements in this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').  

***
[this[int, Counter]](eDuydfBP3v9jYFhBVZ0StA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.this[int, MulticutInTrees.CountedDatastructures.Counter]')

Gets or sets the element at the specified index in this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').  
### Methods

***
[Add(T, Counter)](msDcoKMl4XvjFAmWxCV8Wg 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.Add(T, MulticutInTrees.CountedDatastructures.Counter)')

Adds an element to this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').  

***
[AddRange(IEnumerable&lt;T&gt;, Counter)](ucXCvE4rCSuM_UQ4frZhYw 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.AddRange(System.Collections.Generic.IEnumerable&lt;T&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Adds a range of elements to this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').  

***
[Clear(Counter)](v5tqH_LCXZJsSGD_NTGqRg 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.Clear(MulticutInTrees.CountedDatastructures.Counter)')

Deletes all elements from this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').  

***
[Contains(T, Counter)](7CqQ79+VBPNsRWv6QQsRzw 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.Contains(T, MulticutInTrees.CountedDatastructures.Counter)')

Checks whether this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;') contains a given element.  

***
[Count(Counter)](zZa9TQA1DDqs30pX0AzPfQ 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.Count(MulticutInTrees.CountedDatastructures.Counter)')

Returns the number of elements in this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').  

***
[GetCountedEnumerable(Counter)](eXJTM4qbs5x4yWYmmWgXIw 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.GetCountedEnumerable(MulticutInTrees.CountedDatastructures.Counter)')

Returns an [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') that can be used to iterate over this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').  

***
[GetInternalList()](9snYF+kLq4ZL3hQ4NjddeA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.GetInternalList()')

Returns the internal [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') of this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').  

***
[Insert(int, T, Counter)](NBTIA8NeKkWC6FnDJwoUNQ 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.Insert(int, T, MulticutInTrees.CountedDatastructures.Counter)')

Insert an item at the specified index into this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').  

***
[Remove(T, Counter)](qvTBu3dSzo+W5tJuFzTnTA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.Remove(T, MulticutInTrees.CountedDatastructures.Counter)')

Removes a given element from this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').  

***
[RemoveAt(int, Counter)](wGWyvvV9axR8gBTCOPIcHg 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;.RemoveAt(int, MulticutInTrees.CountedDatastructures.Counter)')

Removes the element at the given index from this [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;').  
