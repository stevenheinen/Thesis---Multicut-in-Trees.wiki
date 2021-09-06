#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[Utils](OnLD2n9biR5Tk2788ViGcQ 'MulticutInTrees.Utilities.Utils')
## Utils.IsSubsetOf&lt;T&gt;(IEnumerable&lt;T&gt;, IEnumerable&lt;T&gt;) Method
Checks whether this [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1') is a subset of another [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1').  
```csharp
public static bool IsSubsetOf<T>(this System.Collections.Generic.IEnumerable<T> subset, System.Collections.Generic.IEnumerable<T> largerSet);
```
#### Type parameters
<a name='MulticutInTrees_Utilities_Utils_IsSubsetOf_T_(System_Collections_Generic_IEnumerable_T__System_Collections_Generic_IEnumerable_T_)_T'></a>
`T`  
The type of elements in the [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')s.
  
#### Parameters
<a name='MulticutInTrees_Utilities_Utils_IsSubsetOf_T_(System_Collections_Generic_IEnumerable_T__System_Collections_Generic_IEnumerable_T_)_subset'></a>
`subset` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](6wGFFaz_XAsX9dx1BPWDBA#MulticutInTrees_Utilities_Utils_IsSubsetOf_T_(System_Collections_Generic_IEnumerable_T__System_Collections_Generic_IEnumerable_T_)_T 'MulticutInTrees.Utilities.Utils.IsSubsetOf&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Collections.Generic.IEnumerable&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The current [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1'), the potential subset.
  
<a name='MulticutInTrees_Utilities_Utils_IsSubsetOf_T_(System_Collections_Generic_IEnumerable_T__System_Collections_Generic_IEnumerable_T_)_largerSet'></a>
`largerSet` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](6wGFFaz_XAsX9dx1BPWDBA#MulticutInTrees_Utilities_Utils_IsSubsetOf_T_(System_Collections_Generic_IEnumerable_T__System_Collections_Generic_IEnumerable_T_)_T 'MulticutInTrees.Utilities.Utils.IsSubsetOf&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Collections.Generic.IEnumerable&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The other [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1'), the potential superset.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if [subset](6wGFFaz_XAsX9dx1BPWDBA#MulticutInTrees_Utilities_Utils_IsSubsetOf_T_(System_Collections_Generic_IEnumerable_T__System_Collections_Generic_IEnumerable_T_)_subset 'MulticutInTrees.Utilities.Utils.IsSubsetOf&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Collections.Generic.IEnumerable&lt;T&gt;).subset') is a subset of [largerSet](6wGFFaz_XAsX9dx1BPWDBA#MulticutInTrees_Utilities_Utils_IsSubsetOf_T_(System_Collections_Generic_IEnumerable_T__System_Collections_Generic_IEnumerable_T_)_largerSet 'MulticutInTrees.Utilities.Utils.IsSubsetOf&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Collections.Generic.IEnumerable&lt;T&gt;).largerSet'), [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when either [subset](6wGFFaz_XAsX9dx1BPWDBA#MulticutInTrees_Utilities_Utils_IsSubsetOf_T_(System_Collections_Generic_IEnumerable_T__System_Collections_Generic_IEnumerable_T_)_subset 'MulticutInTrees.Utilities.Utils.IsSubsetOf&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Collections.Generic.IEnumerable&lt;T&gt;).subset') or[largerSet](6wGFFaz_XAsX9dx1BPWDBA#MulticutInTrees_Utilities_Utils_IsSubsetOf_T_(System_Collections_Generic_IEnumerable_T__System_Collections_Generic_IEnumerable_T_)_largerSet 'MulticutInTrees.Utilities.Utils.IsSubsetOf&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;, System.Collections.Generic.IEnumerable&lt;T&gt;).largerSet') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
