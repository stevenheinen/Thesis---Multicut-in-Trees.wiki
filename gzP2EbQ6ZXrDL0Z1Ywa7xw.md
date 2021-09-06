#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CountedDatastructures](gSB9GnyCdFIYk5CFl_eQsw 'MulticutInTrees.CountedDatastructures')
## CountedCollection&lt;T&gt; Class
Custom data structure that uses a [System.Collections.Generic.LinkedList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.LinkedList-1 'System.Collections.Generic.LinkedList`1') and a [System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') for fast operations, and counts the number of operations it performs.  
```csharp
public class CountedCollection<T>
    where T : notnull
```
#### Type parameters
<a name='MulticutInTrees_CountedDatastructures_CountedCollection_T__T'></a>
`T`  
The type of elements in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CountedCollection&lt;T&gt;  
### Constructors

***
[CountedCollection()](3sYhJOxTRQU5adHs1_SXwQ 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.CountedCollection()')

Constructor for a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').  

***
[CountedCollection(IEnumerable&lt;T&gt;, Counter)](s16Du_0_9hewh3aGMdvNxg 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.CountedCollection(System.Collections.Generic.IEnumerable&lt;T&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Constructor for a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') with all the elements in [collection](s16Du_0_9hewh3aGMdvNxg#MulticutInTrees_CountedDatastructures_CountedCollection_T__CountedCollection(System_Collections_Generic_IEnumerable_T__MulticutInTrees_CountedDatastructures_Counter)_collection 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.CountedCollection(System.Collections.Generic.IEnumerable&lt;T&gt;, MulticutInTrees.CountedDatastructures.Counter).collection').  
### Properties

***
[Dictionary](W7_p_1RztJhNw3m4SGUiQw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Dictionary')

The internal [System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') from [T](gzP2EbQ6ZXrDL0Z1Ywa7xw#MulticutInTrees_CountedDatastructures_CountedCollection_T__T 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.T') to [System.Collections.Generic.LinkedListNode&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.LinkedListNode-1 'System.Collections.Generic.LinkedListNode`1').  

***
[LinkedList](OzaQOvXwAHUNzJLTtD6LEQ 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.LinkedList')

The internal [System.Collections.Generic.LinkedList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.LinkedList-1 'System.Collections.Generic.LinkedList`1').  
### Methods

***
[Add(T, Counter)](mxCBnlICWMpF+TKWW9vf+Q 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Add(T, MulticutInTrees.CountedDatastructures.Counter)')

Adds an item to this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').  

***
[ChangeElement(T, T, Counter)](bINW2EGtWTbhHYtXgcFcdA 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.ChangeElement(T, T, MulticutInTrees.CountedDatastructures.Counter)')

Change [oldElement](bINW2EGtWTbhHYtXgcFcdA#MulticutInTrees_CountedDatastructures_CountedCollection_T__ChangeElement(T_T_MulticutInTrees_CountedDatastructures_Counter)_oldElement 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.ChangeElement(T, T, MulticutInTrees.CountedDatastructures.Counter).oldElement') to [newElement](bINW2EGtWTbhHYtXgcFcdA#MulticutInTrees_CountedDatastructures_CountedCollection_T__ChangeElement(T_T_MulticutInTrees_CountedDatastructures_Counter)_newElement 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.ChangeElement(T, T, MulticutInTrees.CountedDatastructures.Counter).newElement').  

***
[Clear(Counter)](SyrsrGI6h7cIN2P5xHwJdA 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Clear(MulticutInTrees.CountedDatastructures.Counter)')

Removes all elements in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').  

***
[Contains(T, Counter)](E6uEt_Xm14PzekS4tbGTdA 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Contains(T, MulticutInTrees.CountedDatastructures.Counter)')

Checks whether this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') contains [item](E6uEt_Xm14PzekS4tbGTdA#MulticutInTrees_CountedDatastructures_CountedCollection_T__Contains(T_MulticutInTrees_CountedDatastructures_Counter)_item 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Contains(T, MulticutInTrees.CountedDatastructures.Counter).item').  

***
[Count(Counter)](lbxYO9Gtciq21KqFM+hTIQ 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Count(MulticutInTrees.CountedDatastructures.Counter)')

Returns the number of elements in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').  

***
[Count(Func&lt;T,bool&gt;, Counter)](YojTp8MBMtLiYtbZPL8egQ 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Count(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Counts the number of elements in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') that return [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') on [predicate](YojTp8MBMtLiYtbZPL8egQ#MulticutInTrees_CountedDatastructures_CountedCollection_T__Count(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Count(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).predicate').  

***
[ElementBeforeAndAfter(T, Counter)](k85OVR8NZ7zUATKhhr8PoA 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.ElementBeforeAndAfter(T, MulticutInTrees.CountedDatastructures.Counter)')

Returns the elements before and after [element](k85OVR8NZ7zUATKhhr8PoA#MulticutInTrees_CountedDatastructures_CountedCollection_T__ElementBeforeAndAfter(T_MulticutInTrees_CountedDatastructures_Counter)_element 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.ElementBeforeAndAfter(T, MulticutInTrees.CountedDatastructures.Counter).element') in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').  

***
[First(Counter)](MVg8qULY+_g2ZMvT+EbmPg 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.First(MulticutInTrees.CountedDatastructures.Counter)')

Returns the first element in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').  

***
[First(Func&lt;T,bool&gt;, Counter)](9mOOZ+Ess3jUGzOHfxWRLg 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.First(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Returns the first element in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') that fits [predicate](9mOOZ+Ess3jUGzOHfxWRLg#MulticutInTrees_CountedDatastructures_CountedCollection_T__First(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.First(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).predicate').  

***
[FirstOrDefault(Func&lt;T,bool&gt;, Counter)](IcczX2tTdCtlLYge6yPTYQ 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.FirstOrDefault(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Returns the first element in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') that fits [predicate](IcczX2tTdCtlLYge6yPTYQ#MulticutInTrees_CountedDatastructures_CountedCollection_T__FirstOrDefault(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.FirstOrDefault(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).predicate'), or [default](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/default 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/default') if no such element exists.  

***
[GetCountedEnumerable(Counter)](cmr4TOQ+Dqq6cE5xuh_FoA 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.GetCountedEnumerable(MulticutInTrees.CountedDatastructures.Counter)')

Returns an [CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;') that can be used to iterate over this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').  

***
[GetLinkedList()](GBwqfOWqQ+w+pVkwKTn6zQ 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.GetLinkedList()')

Returns the internal [System.Collections.Generic.LinkedList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.LinkedList-1 'System.Collections.Generic.LinkedList`1') this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') uses.  

***
[Last(Counter)](lEq7XNQBdqpOmoVIfe3i7g 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Last(MulticutInTrees.CountedDatastructures.Counter)')

Returns the last element in this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').  

***
[Remove(T, Counter)](FOUvdKMnOkrj7kOImb7YEw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Remove(T, MulticutInTrees.CountedDatastructures.Counter)')

Removes [item](FOUvdKMnOkrj7kOImb7YEw#MulticutInTrees_CountedDatastructures_CountedCollection_T__Remove(T_MulticutInTrees_CountedDatastructures_Counter)_item 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.Remove(T, MulticutInTrees.CountedDatastructures.Counter).item') from this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;').  

***
[RemoveFromEnd(int, Counter)](ce1aE6J1SzyeV1ij8VO6sw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromEnd(int, MulticutInTrees.CountedDatastructures.Counter)')

Remove [count](ce1aE6J1SzyeV1ij8VO6sw#MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromEnd(int_MulticutInTrees_CountedDatastructures_Counter)_count 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromEnd(int, MulticutInTrees.CountedDatastructures.Counter).count') elements from the end of this collection.  

***
[RemoveFromEndWhile(Func&lt;T,bool&gt;, Counter)](nPvmaVLQc5duRCHRdpkr6Q 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromEndWhile(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Removes elements from the end of this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') while [predicate](nPvmaVLQc5duRCHRdpkr6Q#MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromEndWhile(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromEndWhile(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).predicate') is [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').  

***
[RemoveFromStart(int, Counter)](aGUNG7svAEvItS9gN9iQDw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromStart(int, MulticutInTrees.CountedDatastructures.Counter)')

Remove [count](aGUNG7svAEvItS9gN9iQDw#MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromStart(int_MulticutInTrees_CountedDatastructures_Counter)_count 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromStart(int, MulticutInTrees.CountedDatastructures.Counter).count') elements from the start of this collection.  

***
[RemoveFromStartWhile(Func&lt;T,bool&gt;, Counter)](quxh8faUn0pHWwqCbvp0Rg 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromStartWhile(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Removes elements from the start of this [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') while [predicate](quxh8faUn0pHWwqCbvp0Rg#MulticutInTrees_CountedDatastructures_CountedCollection_T__RemoveFromStartWhile(System_Func_T_bool__MulticutInTrees_CountedDatastructures_Counter)_predicate 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;.RemoveFromStartWhile(System.Func&lt;T,bool&gt;, MulticutInTrees.CountedDatastructures.Counter).predicate') is [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').  
