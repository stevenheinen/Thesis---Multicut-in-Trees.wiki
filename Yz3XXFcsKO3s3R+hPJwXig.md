#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration')
## FixedTreeReader Class
Class for reading a [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') from a file.  
```csharp
public static class FixedTreeReader
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; FixedTreeReader  
### Methods

***
[ReadTree(string)](5cdaUoTuEMYkgfCbbmwizw 'MulticutInTrees.InstanceGeneration.FixedTreeReader.ReadTree(string)')

Reads a [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') that is saved in the file on [filePath](5cdaUoTuEMYkgfCbbmwizw#MulticutInTrees_InstanceGeneration_FixedTreeReader_ReadTree(string)_filePath 'MulticutInTrees.InstanceGeneration.FixedTreeReader.ReadTree(string).filePath').  
<br />  
The file should contain a line with the number of nodes in the tree, and then a line for each edge, with the IDs of the endpoints separated by a space, and nothing else.  
