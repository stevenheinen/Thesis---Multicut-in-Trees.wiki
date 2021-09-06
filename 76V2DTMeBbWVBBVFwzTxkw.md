#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[InstanceFromVertexCover](jsXlhibv71_iRVCEXGQEBQ 'MulticutInTrees.InstanceGeneration.InstanceFromVertexCover')
## InstanceFromVertexCover.ReadVertexCoverGraph(string, int) Method
Read a Vertex Cover instance from a file.  
```csharp
private static MulticutInTrees.Graphs.Graph ReadVertexCoverGraph(string fileName, out int optimalK);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_InstanceFromVertexCover_ReadVertexCoverGraph(string_int)_fileName'></a>
`fileName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The path to the file with the Vertex Cover instance.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceFromVertexCover_ReadVertexCoverGraph(string_int)_optimalK'></a>
`optimalK` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The optimal K value for this instance. Will be read from the file.
  
#### Returns
[Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
The Vertex Cover [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph').
#### Exceptions
[System.IO.FileNotFoundException](https://docs.microsoft.com/en-us/dotnet/api/System.IO.FileNotFoundException 'System.IO.FileNotFoundException')  
Thrown when the file with name [fileName](76V2DTMeBbWVBBVFwzTxkw#MulticutInTrees_InstanceGeneration_InstanceFromVertexCover_ReadVertexCoverGraph(string_int)_fileName 'MulticutInTrees.InstanceGeneration.InstanceFromVertexCover.ReadVertexCoverGraph(string, int).fileName') cannot be found.
[BadFileFormatException](bjZznvFRgXZW7etcLv3t5Q 'MulticutInTrees.Exceptions.BadFileFormatException')  
Thrown when a line in the file is not of correct format: e.g. does not start with the correct character, or a word cannot be converted to an integer.
[System.UnauthorizedAccessException](https://docs.microsoft.com/en-us/dotnet/api/System.UnauthorizedAccessException 'System.UnauthorizedAccessException')  
Thrown when we do not have access to the file.
