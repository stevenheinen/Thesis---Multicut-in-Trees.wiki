#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[Utils](OnLD2n9biR5Tk2788ViGcQ 'MulticutInTrees.Utilities.Utils')
## Utils.Print&lt;T&gt;(IEnumerable&lt;T&gt;) Method
Creates a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') from an [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') like Python does.  
<br />  
Looks like: "IEnumerable with {n} elements: [elem1, elem2, ..., elemn]" where n is a number, and elemi are elements of [list](BO1ITjwD7ZvzW3CIWr2+nw#MulticutInTrees_Utilities_Utils_Print_T_(System_Collections_Generic_IEnumerable_T_)_list 'MulticutInTrees.Utilities.Utils.Print&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;).list').  
```csharp
public static string Print<T>(this System.Collections.Generic.IEnumerable<T> list);
```
#### Type parameters
<a name='MulticutInTrees_Utilities_Utils_Print_T_(System_Collections_Generic_IEnumerable_T_)_T'></a>
`T`  
The type of elements in [list](BO1ITjwD7ZvzW3CIWr2+nw#MulticutInTrees_Utilities_Utils_Print_T_(System_Collections_Generic_IEnumerable_T_)_list 'MulticutInTrees.Utilities.Utils.Print&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;).list').
  
#### Parameters
<a name='MulticutInTrees_Utilities_Utils_Print_T_(System_Collections_Generic_IEnumerable_T_)_list'></a>
`list` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](BO1ITjwD7ZvzW3CIWr2+nw#MulticutInTrees_Utilities_Utils_Print_T_(System_Collections_Generic_IEnumerable_T_)_T 'MulticutInTrees.Utilities.Utils.Print&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') we want to print.
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A Python-like [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') representation of [list](BO1ITjwD7ZvzW3CIWr2+nw#MulticutInTrees_Utilities_Utils_Print_T_(System_Collections_Generic_IEnumerable_T_)_list 'MulticutInTrees.Utilities.Utils.Print&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;).list').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [list](BO1ITjwD7ZvzW3CIWr2+nw#MulticutInTrees_Utilities_Utils_Print_T_(System_Collections_Generic_IEnumerable_T_)_list 'MulticutInTrees.Utilities.Utils.Print&lt;T&gt;(System.Collections.Generic.IEnumerable&lt;T&gt;).list') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
