#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[Utils](OnLD2n9biR5Tk2788ViGcQ 'MulticutInTrees.Utilities.Utils')
## Utils.AllSubsetsOfSize&lt;T&gt;(IEnumerable&lt;T&gt;, int) Method
Find all subsets of size [subsetSize](QAytGfi2pxadXN8GTawzOA#MulticutInTrees_Utilities_Utils_AllSubsetsOfSize_T_(System_Collections_Generic_IEnumerable_T__int)_subsetSize 'MulticutInTrees.Utilities.Utils.AllSubsetsOfSize&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, int).subsetSize') in [list](QAytGfi2pxadXN8GTawzOA#MulticutInTrees_Utilities_Utils_AllSubsetsOfSize_T_(System_Collections_Generic_IEnumerable_T__int)_list 'MulticutInTrees.Utilities.Utils.AllSubsetsOfSize&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, int).list').  
<br />  
Source: [https://stackoverflow.com/questions/23974569/how-to-generate-all-subsets-of-a-given-size](https://stackoverflow.com/questions/23974569/how-to-generate-all-subsets-of-a-given-size 'https://stackoverflow.com/questions/23974569/how-to-generate-all-subsets-of-a-given-size')
```csharp
public static System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<T>> AllSubsetsOfSize<T>(this System.Collections.Generic.IEnumerable<T> list, int subsetSize);
```
#### Type parameters
<a name='MulticutInTrees_Utilities_Utils_AllSubsetsOfSize_T_(System_Collections_Generic_IEnumerable_T__int)_T'></a>
`T`  
The type of elements in the [list](QAytGfi2pxadXN8GTawzOA#MulticutInTrees_Utilities_Utils_AllSubsetsOfSize_T_(System_Collections_Generic_IEnumerable_T__int)_list 'MulticutInTrees.Utilities.Utils.AllSubsetsOfSize&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, int).list').
  
#### Parameters
<a name='MulticutInTrees_Utilities_Utils_AllSubsetsOfSize_T_(System_Collections_Generic_IEnumerable_T__int)_list'></a>
`list` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](QAytGfi2pxadXN8GTawzOA#MulticutInTrees_Utilities_Utils_AllSubsetsOfSize_T_(System_Collections_Generic_IEnumerable_T__int)_T 'MulticutInTrees.Utilities.Utils.AllSubsetsOfSize&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, int).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') in which to find subsets.
  
<a name='MulticutInTrees_Utilities_Utils_AllSubsetsOfSize_T_(System_Collections_Generic_IEnumerable_T__int)_subsetSize'></a>
`subsetSize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The required size of the subsets.
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](QAytGfi2pxadXN8GTawzOA#MulticutInTrees_Utilities_Utils_AllSubsetsOfSize_T_(System_Collections_Generic_IEnumerable_T__int)_T 'MulticutInTrees.Utilities.Utils.AllSubsetsOfSize&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, int).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') with subsets of [list](QAytGfi2pxadXN8GTawzOA#MulticutInTrees_Utilities_Utils_AllSubsetsOfSize_T_(System_Collections_Generic_IEnumerable_T__int)_list 'MulticutInTrees.Utilities.Utils.AllSubsetsOfSize&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, int).list').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [list](QAytGfi2pxadXN8GTawzOA#MulticutInTrees_Utilities_Utils_AllSubsetsOfSize_T_(System_Collections_Generic_IEnumerable_T__int)_list 'MulticutInTrees.Utilities.Utils.AllSubsetsOfSize&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, int).list') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Thrown when [subsetSize](QAytGfi2pxadXN8GTawzOA#MulticutInTrees_Utilities_Utils_AllSubsetsOfSize_T_(System_Collections_Generic_IEnumerable_T__int)_subsetSize 'MulticutInTrees.Utilities.Utils.AllSubsetsOfSize&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, int).subsetSize') is negative.
