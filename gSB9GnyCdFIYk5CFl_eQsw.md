#### [MulticutInTrees](home 'home')
## MulticutInTrees.CountedDatastructures Namespace
This part of the project contains all the data structures that count the oparations that are used on them, as well as a counter for these operations.  
### Classes

***
[CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')

Custom data structure that uses a [System.Collections.Generic.LinkedList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.LinkedList-1 'System.Collections.Generic.LinkedList`1') and a [System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') for fast operations, and counts the number of operations it performs.  

***
[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;')

Implementation of an [System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') that counts the number of operations that has been performed on it.  

***
[CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;')

Class for an [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') that counts the number of operations performed on it.  

***
[CountedEnumerator&lt;T&gt;](m4URnQS_Z1wL9y3c6ieKNw 'MulticutInTrees.CountedDatastructures.CountedEnumerator&lt;T&gt;')

Custom [System.Collections.Generic.IEnumerator&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerator-1 'System.Collections.Generic.IEnumerator`1') that counts the number of operations it performed.  

***
[CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')

Implementation of an [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1') that counts the number of operations that has been performed on it.  

***
[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')

Class for counting the number of operations. It contains a single variable that counts, but we can pass this class as reference, instead of the variable as value.  
