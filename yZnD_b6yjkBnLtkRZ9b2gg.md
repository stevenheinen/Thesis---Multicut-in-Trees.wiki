#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[FixedDemandPairsReader](KX_xFy5z9u3lxQH1PNSwIw 'MulticutInTrees.InstanceGeneration.FixedDemandPairsReader')
## FixedDemandPairsReader.ReadDemandPairs(Graph, string) Method
Reads a list of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that is saved in the file on [filePath](yZnD_b6yjkBnLtkRZ9b2gg#MulticutInTrees_InstanceGeneration_FixedDemandPairsReader_ReadDemandPairs(MulticutInTrees_Graphs_Graph_string)_filePath 'MulticutInTrees.InstanceGeneration.FixedDemandPairsReader.ReadDemandPairs(MulticutInTrees.Graphs.Graph, string).filePath').  
<br />  
The file should contain a line with the number of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s, and then a line for each [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair'), with the IDs of the endpoints separated by a space, and nothing else.  
```csharp
public static MulticutInTrees.CountedDatastructures.CountedCollection<MulticutInTrees.MulticutProblem.DemandPair> ReadDemandPairs(MulticutInTrees.Graphs.Graph tree, string filePath);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_FixedDemandPairsReader_ReadDemandPairs(MulticutInTrees_Graphs_Graph_string)_tree'></a>
`tree` [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
The [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') in which to create the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s.
  
<a name='MulticutInTrees_InstanceGeneration_FixedDemandPairsReader_ReadDemandPairs(MulticutInTrees_Graphs_Graph_string)_filePath'></a>
`filePath` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The path of the file where the list is stored.
  
#### Returns
[MulticutInTrees.CountedDatastructures.CountedCollection&lt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')  
A [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') with [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s as read from [filePath](yZnD_b6yjkBnLtkRZ9b2gg#MulticutInTrees_InstanceGeneration_FixedDemandPairsReader_ReadDemandPairs(MulticutInTrees_Graphs_Graph_string)_filePath 'MulticutInTrees.InstanceGeneration.FixedDemandPairsReader.ReadDemandPairs(MulticutInTrees.Graphs.Graph, string).filePath').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [tree](yZnD_b6yjkBnLtkRZ9b2gg#MulticutInTrees_InstanceGeneration_FixedDemandPairsReader_ReadDemandPairs(MulticutInTrees_Graphs_Graph_string)_tree 'MulticutInTrees.InstanceGeneration.FixedDemandPairsReader.ReadDemandPairs(MulticutInTrees.Graphs.Graph, string).tree') or [filePath](yZnD_b6yjkBnLtkRZ9b2gg#MulticutInTrees_InstanceGeneration_FixedDemandPairsReader_ReadDemandPairs(MulticutInTrees_Graphs_Graph_string)_filePath 'MulticutInTrees.InstanceGeneration.FixedDemandPairsReader.ReadDemandPairs(MulticutInTrees.Graphs.Graph, string).filePath') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.IO.FileNotFoundException](https://docs.microsoft.com/en-us/dotnet/api/System.IO.FileNotFoundException 'System.IO.FileNotFoundException')  
Thrown when [filePath](yZnD_b6yjkBnLtkRZ9b2gg#MulticutInTrees_InstanceGeneration_FixedDemandPairsReader_ReadDemandPairs(MulticutInTrees_Graphs_Graph_string)_filePath 'MulticutInTrees.InstanceGeneration.FixedDemandPairsReader.ReadDemandPairs(MulticutInTrees.Graphs.Graph, string).filePath') is not a valid file.
[BadFileFormatException](bjZznvFRgXZW7etcLv3t5Q 'MulticutInTrees.Exceptions.BadFileFormatException')  
Thrown when a line in the file cannot be parsed to a number.
