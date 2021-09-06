#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures')
## CountedEnumerable&lt;T&gt; Class
Class for an [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') that counts the number of operations performed on it.  
```csharp
public class CountedEnumerable<T> :
System.Collections.Generic.IEnumerable<T>,
System.Collections.IEnumerable
    where T : notnull
```
#### Type parameters
<a name='MulticutInTrees_CountedDatastructures_CountedEnumerable_T__T'></a>
`T`  
The type of elements in the [CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;').
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CountedEnumerable&lt;T&gt;  

Implements [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](_MC45ZAEDjFaBQfPmR_07w#MulticutInTrees_CountedDatastructures_CountedEnumerable_T__T 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1'), [System.Collections.IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerable 'System.Collections.IEnumerable')  
### Constructors

***
[CountedEnumerable(IEnumerable&lt;T&gt;, Counter)](k0vee3TP6GQam0nmfU5XuQ 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;.CountedEnumerable(System.Collections.Generic.IEnumerable&lt;T&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Constructor for a [CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;').  
### Properties

***
[Counter](PeATOCLmpEoYRx3Btw6FBg 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;.Counter')

The [Counter](PeATOCLmpEoYRx3Btw6FBg 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;.Counter') used for performance measurement.  

***
[Enumerable](aE4EIMrJJULp4D7cHgkmmA 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;.Enumerable')

The internal [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') we enumerate over.  
### Methods

***
[GetEnumerator()](TBtZCasfGum5M0YL+7bjUw 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;.GetEnumerator()')

Returns an enumerator that iterates through the collection.
### Explicit Interface Implementations

***
[System.Collections.IEnumerable.GetEnumerator()](_rf3eQ_lbXIuOTz8H4UhHw 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;.System.Collections.IEnumerable.GetEnumerator()')

Returns an enumerator that iterates through a collection.
