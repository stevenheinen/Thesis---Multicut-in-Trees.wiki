#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[FisherYates](y244eZJ3B3a0mhhnGQcPYA 'MulticutInTrees.Utilities.FisherYates')
## FisherYates.Shuffle&lt;T&gt;(IList&lt;T&gt;, Random) Method
Shuffles the indices of the elements in [list](oemvqrykeNx99fyZGzKqIA#MulticutInTrees_Utilities_FisherYates_Shuffle_T_(System_Collections_Generic_IList_T__System_Random)_list 'MulticutInTrees.Utilities.FisherYates.Shuffle&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;, System.Random).list') using the Fisher-Yates method.  
```csharp
public static void Shuffle<T>(this System.Collections.Generic.IList<T> list, System.Random random);
```
#### Type parameters
<a name='MulticutInTrees_Utilities_FisherYates_Shuffle_T_(System_Collections_Generic_IList_T__System_Random)_T'></a>
`T`  
The type of elements in [list](oemvqrykeNx99fyZGzKqIA#MulticutInTrees_Utilities_FisherYates_Shuffle_T_(System_Collections_Generic_IList_T__System_Random)_list 'MulticutInTrees.Utilities.FisherYates.Shuffle&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;, System.Random).list').
  
#### Parameters
<a name='MulticutInTrees_Utilities_FisherYates_Shuffle_T_(System_Collections_Generic_IList_T__System_Random)_list'></a>
`list` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[T](oemvqrykeNx99fyZGzKqIA#MulticutInTrees_Utilities_FisherYates_Shuffle_T_(System_Collections_Generic_IList_T__System_Random)_T 'MulticutInTrees.Utilities.FisherYates.Shuffle&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;, System.Random).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
The [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1') to be shuffled. Cannot be readonly.
  
<a name='MulticutInTrees_Utilities_FisherYates_Shuffle_T_(System_Collections_Generic_IList_T__System_Random)_random'></a>
`random` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
The [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random') used for random number generation.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [list](oemvqrykeNx99fyZGzKqIA#MulticutInTrees_Utilities_FisherYates_Shuffle_T_(System_Collections_Generic_IList_T__System_Random)_list 'MulticutInTrees.Utilities.FisherYates.Shuffle&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;, System.Random).list') or [random](oemvqrykeNx99fyZGzKqIA#MulticutInTrees_Utilities_FisherYates_Shuffle_T_(System_Collections_Generic_IList_T__System_Random)_random 'MulticutInTrees.Utilities.FisherYates.Shuffle&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;, System.Random).random') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/System.NotSupportedException 'System.NotSupportedException')  
Thrown when [list](oemvqrykeNx99fyZGzKqIA#MulticutInTrees_Utilities_FisherYates_Shuffle_T_(System_Collections_Generic_IList_T__System_Random)_list 'MulticutInTrees.Utilities.FisherYates.Shuffle&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;, System.Random).list') is readonly.
