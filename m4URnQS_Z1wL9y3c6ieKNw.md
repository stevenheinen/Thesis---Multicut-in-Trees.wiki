#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures')
## CountedEnumerator&lt;T&gt; Class
Custom [System.Collections.Generic.IEnumerator&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerator-1 'System.Collections.Generic.IEnumerator`1') that counts the number of operations it performed.  
```csharp
public class CountedEnumerator<T> :
System.Collections.Generic.IEnumerator<T>,
System.Collections.IEnumerator,
System.IDisposable
    where T : notnull
```
#### Type parameters
<a name='MulticutInTrees_CountedDatastructures_CountedEnumerator_T__T'></a>
`T`  
The type of elements this [System.Collections.Generic.IEnumerator&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerator-1 'System.Collections.Generic.IEnumerator`1') enumerates.
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CountedEnumerator&lt;T&gt;  

Implements [System.Collections.Generic.IEnumerator&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerator-1 'System.Collections.Generic.IEnumerator`1')[T](m4URnQS_Z1wL9y3c6ieKNw#MulticutInTrees_CountedDatastructures_CountedEnumerator_T__T 'MulticutInTrees.CountedDatastructures.CountedEnumerator&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerator-1 'System.Collections.Generic.IEnumerator`1'), [System.Collections.IEnumerator](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerator 'System.Collections.IEnumerator'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
### Constructors

***
[CountedEnumerator(IEnumerator&lt;T&gt;, Counter)](P4Xya0Bfq1WI0g6oLtQ6Fg 'MulticutInTrees.CountedDatastructures.CountedEnumerator&lt;T&gt;.CountedEnumerator(System.Collections.Generic.IEnumerator&lt;T&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Constructor for a [CountedEnumerator&lt;T&gt;](m4URnQS_Z1wL9y3c6ieKNw 'MulticutInTrees.CountedDatastructures.CountedEnumerator&lt;T&gt;').  
### Properties

***
[Current](LlhE7Q54erZ5ZImvXRJCvQ 'MulticutInTrees.CountedDatastructures.CountedEnumerator&lt;T&gt;.Current')

Gets the element in the collection at the current position of the enumerator.

***
[Enumerator](TbxV3WsGiUu3D0FIdYoOpA 'MulticutInTrees.CountedDatastructures.CountedEnumerator&lt;T&gt;.Enumerator')

The internal [System.Collections.Generic.IEnumerator&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerator-1 'System.Collections.Generic.IEnumerator`1') this [CountedEnumerator&lt;T&gt;](m4URnQS_Z1wL9y3c6ieKNw 'MulticutInTrees.CountedDatastructures.CountedEnumerator&lt;T&gt;') uses.  

***
[OperationsCounter](RBjfZ0QtqSQRIMLg3vLhOQ 'MulticutInTrees.CountedDatastructures.CountedEnumerator&lt;T&gt;.OperationsCounter')

The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that counts the number of operations this [CountedEnumerator&lt;T&gt;](m4URnQS_Z1wL9y3c6ieKNw 'MulticutInTrees.CountedDatastructures.CountedEnumerator&lt;T&gt;') used.  
### Methods

***
[Dispose()](iBORvBIE4N1eImqIxBwAZg 'MulticutInTrees.CountedDatastructures.CountedEnumerator&lt;T&gt;.Dispose()')

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

***
[MoveNext()](panKKPJOlStdTHHZdLpetw 'MulticutInTrees.CountedDatastructures.CountedEnumerator&lt;T&gt;.MoveNext()')

Advances the enumerator to the next element of the collection.

***
[Reset()](c7zt_MWNTRey+HpfDafWGg 'MulticutInTrees.CountedDatastructures.CountedEnumerator&lt;T&gt;.Reset()')

Sets the enumerator to its initial position, which is before the first element in the collection.
### Explicit Interface Implementations

***
[System.Collections.IEnumerator.Current](WaniA6aYHPJjOksLEBYhSQ 'MulticutInTrees.CountedDatastructures.CountedEnumerator&lt;T&gt;.System.Collections.IEnumerator.Current')

Gets the element in the collection at the current position of the enumerator.
