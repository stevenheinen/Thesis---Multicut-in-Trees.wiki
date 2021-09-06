#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[FixedTreeReader](Yz3XXFcsKO3s3R+hPJwXig 'MulticutInTrees.InstanceGeneration.FixedTreeReader')
## FixedTreeReader.ReadTree(string) Method
Reads a [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') that is saved in the file on [filePath](5cdaUoTuEMYkgfCbbmwizw#MulticutInTrees_InstanceGeneration_FixedTreeReader_ReadTree(string)_filePath 'MulticutInTrees.InstanceGeneration.FixedTreeReader.ReadTree(string).filePath').  
<br />  
The file should contain a line with the number of nodes in the tree, and then a line for each edge, with the IDs of the endpoints separated by a space, and nothing else.  
```csharp
public static MulticutInTrees.Graphs.Graph ReadTree(string filePath);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_FixedTreeReader_ReadTree(string)_filePath'></a>
`filePath` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The path of the file where the [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') is stored.
  
#### Returns
[Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
A [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') as read from [filePath](5cdaUoTuEMYkgfCbbmwizw#MulticutInTrees_InstanceGeneration_FixedTreeReader_ReadTree(string)_filePath 'MulticutInTrees.InstanceGeneration.FixedTreeReader.ReadTree(string).filePath').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [filePath](5cdaUoTuEMYkgfCbbmwizw#MulticutInTrees_InstanceGeneration_FixedTreeReader_ReadTree(string)_filePath 'MulticutInTrees.InstanceGeneration.FixedTreeReader.ReadTree(string).filePath') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.IO.FileNotFoundException](https://docs.microsoft.com/en-us/dotnet/api/System.IO.FileNotFoundException 'System.IO.FileNotFoundException')  
Thrown when [filePath](5cdaUoTuEMYkgfCbbmwizw#MulticutInTrees_InstanceGeneration_FixedTreeReader_ReadTree(string)_filePath 'MulticutInTrees.InstanceGeneration.FixedTreeReader.ReadTree(string).filePath') is not a valid file.
[BadFileFormatException](bjZznvFRgXZW7etcLv3t5Q 'MulticutInTrees.Exceptions.BadFileFormatException')  
Thrown when a line in the file cannot be parsed to a number.
