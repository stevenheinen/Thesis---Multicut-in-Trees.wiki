#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[Utils](OnLD2n9biR5Tk2788ViGcQ 'MulticutInTrees.Utilities.Utils')
## Utils.PickRandom&lt;T&gt;(IEnumerable&lt;T&gt;, Random) Method
Picks a random element from an [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')
```csharp
public static T PickRandom<T>(this System.Collections.Generic.IEnumerable<T> list, System.Random random);
```
#### Type parameters
<a name='MulticutInTrees_Utilities_Utils_PickRandom_T_(System_Collections_Generic_IEnumerable_T__System_Random)_T'></a>
`T`  
The type of the elements in the [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1').
  
#### Parameters
<a name='MulticutInTrees_Utilities_Utils_PickRandom_T_(System_Collections_Generic_IEnumerable_T__System_Random)_list'></a>
`list` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](f16kpNftX7bUWOcGrJ_X4w#MulticutInTrees_Utilities_Utils_PickRandom_T_(System_Collections_Generic_IEnumerable_T__System_Random)_T 'MulticutInTrees.Utilities.Utils.PickRandom&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Random).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') we want to pick a random element from.
  
<a name='MulticutInTrees_Utilities_Utils_PickRandom_T_(System_Collections_Generic_IEnumerable_T__System_Random)_random'></a>
`random` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
The [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random') used to pick an arbitrary element.
  
#### Returns
[T](f16kpNftX7bUWOcGrJ_X4w#MulticutInTrees_Utilities_Utils_PickRandom_T_(System_Collections_Generic_IEnumerable_T__System_Random)_T 'MulticutInTrees.Utilities.Utils.PickRandom&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Random).T')  
A uniform randomly picked [T](f16kpNftX7bUWOcGrJ_X4w#MulticutInTrees_Utilities_Utils_PickRandom_T_(System_Collections_Generic_IEnumerable_T__System_Random)_T 'MulticutInTrees.Utilities.Utils.PickRandom&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Random).T') from [list](f16kpNftX7bUWOcGrJ_X4w#MulticutInTrees_Utilities_Utils_PickRandom_T_(System_Collections_Generic_IEnumerable_T__System_Random)_list 'MulticutInTrees.Utilities.Utils.PickRandom&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Random).list').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [list](f16kpNftX7bUWOcGrJ_X4w#MulticutInTrees_Utilities_Utils_PickRandom_T_(System_Collections_Generic_IEnumerable_T__System_Random)_list 'MulticutInTrees.Utilities.Utils.PickRandom&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Random).list') or [random](f16kpNftX7bUWOcGrJ_X4w#MulticutInTrees_Utilities_Utils_PickRandom_T_(System_Collections_Generic_IEnumerable_T__System_Random)_random 'MulticutInTrees.Utilities.Utils.PickRandom&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Random).random') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
