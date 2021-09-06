#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[Utils](OnLD2n9biR5Tk2788ViGcQ 'MulticutInTrees.Utilities.Utils')
## Utils.BinarySearchGetFirstTrue(int, int, Func&lt;int,bool&gt;) Method
Finds the smallest [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') for which [function](6i1_5VzQBdIc4fckPDfynw#MulticutInTrees_Utilities_Utils_BinarySearchGetFirstTrue(int_int_System_Func_int_bool_)_function 'MulticutInTrees.Utilities.Utils.BinarySearchGetFirstTrue(int, int, System.Func&lt;int,bool&gt;).function') returns [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').  
```csharp
public static int BinarySearchGetFirstTrue(int minValue, int maxValue, System.Func<int,bool> function);
```
#### Parameters
<a name='MulticutInTrees_Utilities_Utils_BinarySearchGetFirstTrue(int_int_System_Func_int_bool_)_minValue'></a>
`minValue` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The smallest value to check.
  
<a name='MulticutInTrees_Utilities_Utils_BinarySearchGetFirstTrue(int_int_System_Func_int_bool_)_maxValue'></a>
`maxValue` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The largest value to check.
  
<a name='MulticutInTrees_Utilities_Utils_BinarySearchGetFirstTrue(int_int_System_Func_int_bool_)_function'></a>
`function` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
[System.Func&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2') from [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') to [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean'). Given the numbers in the range between [minValue](6i1_5VzQBdIc4fckPDfynw#MulticutInTrees_Utilities_Utils_BinarySearchGetFirstTrue(int_int_System_Func_int_bool_)_minValue 'MulticutInTrees.Utilities.Utils.BinarySearchGetFirstTrue(int, int, System.Func&lt;int,bool&gt;).minValue') and [maxValue](6i1_5VzQBdIc4fckPDfynw#MulticutInTrees_Utilities_Utils_BinarySearchGetFirstTrue(int_int_System_Func_int_bool_)_maxValue 'MulticutInTrees.Utilities.Utils.BinarySearchGetFirstTrue(int, int, System.Func&lt;int,bool&gt;).maxValue'), should return any number of [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') results, followed by any number of [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') results.
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The smallest [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') for which [function](6i1_5VzQBdIc4fckPDfynw#MulticutInTrees_Utilities_Utils_BinarySearchGetFirstTrue(int_int_System_Func_int_bool_)_function 'MulticutInTrees.Utilities.Utils.BinarySearchGetFirstTrue(int, int, System.Func&lt;int,bool&gt;).function') returns [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [function](6i1_5VzQBdIc4fckPDfynw#MulticutInTrees_Utilities_Utils_BinarySearchGetFirstTrue(int_int_System_Func_int_bool_)_function 'MulticutInTrees.Utilities.Utils.BinarySearchGetFirstTrue(int, int, System.Func&lt;int,bool&gt;).function') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Thrown when [minValue](6i1_5VzQBdIc4fckPDfynw#MulticutInTrees_Utilities_Utils_BinarySearchGetFirstTrue(int_int_System_Func_int_bool_)_minValue 'MulticutInTrees.Utilities.Utils.BinarySearchGetFirstTrue(int, int, System.Func&lt;int,bool&gt;).minValue') is larger than [maxValue](6i1_5VzQBdIc4fckPDfynw#MulticutInTrees_Utilities_Utils_BinarySearchGetFirstTrue(int_int_System_Func_int_bool_)_maxValue 'MulticutInTrees.Utilities.Utils.BinarySearchGetFirstTrue(int, int, System.Func&lt;int,bool&gt;).maxValue').
