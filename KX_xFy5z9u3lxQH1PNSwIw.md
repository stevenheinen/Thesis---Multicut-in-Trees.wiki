#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration')
## FixedDemandPairsReader Class
Class for reading [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s from a file.  
```csharp
public static class FixedDemandPairsReader
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; FixedDemandPairsReader  
### Methods

***
[ReadDemandPairs(Graph, string)](yZnD_b6yjkBnLtkRZ9b2gg 'MulticutInTrees.InstanceGeneration.FixedDemandPairsReader.ReadDemandPairs(MulticutInTrees.Graphs.Graph, string)')

Reads a list of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that is saved in the file on [filePath](yZnD_b6yjkBnLtkRZ9b2gg#MulticutInTrees_InstanceGeneration_FixedDemandPairsReader_ReadDemandPairs(MulticutInTrees_Graphs_Graph_string)_filePath 'MulticutInTrees.InstanceGeneration.FixedDemandPairsReader.ReadDemandPairs(MulticutInTrees.Graphs.Graph, string).filePath').  
<br />  
The file should contain a line with the number of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s, and then a line for each [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair'), with the IDs of the endpoints separated by a space, and nothing else.  
