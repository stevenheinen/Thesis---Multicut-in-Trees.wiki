#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[Utils](OnLD2n9biR5Tk2788ViGcQ 'MulticutInTrees.Utilities.Utils')
## Utils.NullCheck&lt;T&gt;(T, string, string) Method
Method that checks whether [parameter](gI8Y1IANB6pQmjprEp+Wbg#MulticutInTrees_Utilities_Utils_NullCheck_T_(T_string_string)_parameter 'MulticutInTrees.Utilities.Utils.NullCheck&lt;T&gt;(T, string, string).parameter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null'). Throws an [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException') if it is.  
```csharp
internal static void NullCheck<T>(T parameter, string paramName, string message=null);
```
#### Type parameters
<a name='MulticutInTrees_Utilities_Utils_NullCheck_T_(T_string_string)_T'></a>
`T`  
The type of [parameter](gI8Y1IANB6pQmjprEp+Wbg#MulticutInTrees_Utilities_Utils_NullCheck_T_(T_string_string)_parameter 'MulticutInTrees.Utilities.Utils.NullCheck&lt;T&gt;(T, string, string).parameter').
  
#### Parameters
<a name='MulticutInTrees_Utilities_Utils_NullCheck_T_(T_string_string)_parameter'></a>
`parameter` [T](gI8Y1IANB6pQmjprEp+Wbg#MulticutInTrees_Utilities_Utils_NullCheck_T_(T_string_string)_T 'MulticutInTrees.Utilities.Utils.NullCheck&lt;T&gt;(T, string, string).T')  
The [T](gI8Y1IANB6pQmjprEp+Wbg#MulticutInTrees_Utilities_Utils_NullCheck_T_(T_string_string)_T 'MulticutInTrees.Utilities.Utils.NullCheck&lt;T&gt;(T, string, string).T') for which we want to check if it is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
  
<a name='MulticutInTrees_Utilities_Utils_NullCheck_T_(T_string_string)_paramName'></a>
`paramName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of [parameter](gI8Y1IANB6pQmjprEp+Wbg#MulticutInTrees_Utilities_Utils_NullCheck_T_(T_string_string)_parameter 'MulticutInTrees.Utilities.Utils.NullCheck&lt;T&gt;(T, string, string).parameter') in the method this is called from.
  
<a name='MulticutInTrees_Utilities_Utils_NullCheck_T_(T_string_string)_message'></a>
`message` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Optional. The custom message that should be given to the [System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException').
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [parameter](gI8Y1IANB6pQmjprEp+Wbg#MulticutInTrees_Utilities_Utils_NullCheck_T_(T_string_string)_parameter 'MulticutInTrees.Utilities.Utils.NullCheck&lt;T&gt;(T, string, string).parameter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
