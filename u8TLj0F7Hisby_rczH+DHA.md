#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[InstanceFromCNFSAT](I+H_Bfhc68R2grqwJKB3+g 'MulticutInTrees.InstanceGeneration.InstanceFromCNFSAT')
## InstanceFromCNFSAT.ReadCNFSATInstance(string, Random) Method
Read the CNF-SAT instance from its file.  
```csharp
private static (int numberOfVariables,System.Collections.Generic.List<System.Collections.Generic.List<int>> clauses) ReadCNFSATInstance(string fileName, out System.Random random);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_InstanceFromCNFSAT_ReadCNFSATInstance(string_System_Random)_fileName'></a>
`fileName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The path to the file with the CNF-SAT instance.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceFromCNFSAT_ReadCNFSATInstance(string_System_Random)_random'></a>
`random` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
The [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random') used for shuffling. Is seeded with all digits in the file name, or 0 if there are none.
  
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
A tuple with the number of variables and a [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') of clauses.
#### Exceptions
[System.IO.FileNotFoundException](https://docs.microsoft.com/en-us/dotnet/api/System.IO.FileNotFoundException 'System.IO.FileNotFoundException')  
Thrown when the file with name [fileName](u8TLj0F7Hisby_rczH+DHA#MulticutInTrees_InstanceGeneration_InstanceFromCNFSAT_ReadCNFSATInstance(string_System_Random)_fileName 'MulticutInTrees.InstanceGeneration.InstanceFromCNFSAT.ReadCNFSATInstance(string, System.Random).fileName') cannot be found.
[BadFileFormatException](bjZznvFRgXZW7etcLv3t5Q 'MulticutInTrees.Exceptions.BadFileFormatException')  
Thrown when a line in the file is not of correct format: e.g. a word cannot be converted to an integer.
[System.UnauthorizedAccessException](https://docs.microsoft.com/en-us/dotnet/api/System.UnauthorizedAccessException 'System.UnauthorizedAccessException')  
Thrown when we do not have access to the file.
