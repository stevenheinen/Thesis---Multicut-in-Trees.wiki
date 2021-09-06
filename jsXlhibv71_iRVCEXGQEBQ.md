#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration')
## InstanceFromVertexCover Class
Class that creates a [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance') from a file with a Vertex Cover instance.  
<br />  
Based on the method in Proposition 3.1 in [https://link.springer.com/article/10.1007/BF02523685](https://link.springer.com/article/10.1007/BF02523685 'https://link.springer.com/article/10.1007/BF02523685').  
```csharp
public static class InstanceFromVertexCover
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; InstanceFromVertexCover  
### Fields

***
[MockCounter](XRidnk8X5MjC+OlGBmum9g 'MulticutInTrees.InstanceGeneration.InstanceFromVertexCover.MockCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that can be used for operations that should not affect performance.  
            
### Methods

***
[CreateDemandPairs(Graph, Node[], IEnumerable&lt;Edge&lt;Node&gt;&gt;)](yqHUZhSOhEWX8KFWDUWQRw 'MulticutInTrees.InstanceGeneration.InstanceFromVertexCover.CreateDemandPairs(MulticutInTrees.Graphs.Graph, MulticutInTrees.Graphs.Node[], System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;)')

Create the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s for the multicut instance.  

***
[CreateMulticutTree(IEnumerable&lt;Node&gt;, int, Node[])](EMWjMzHWj1d7jIrriNVmxA 'MulticutInTrees.InstanceGeneration.InstanceFromVertexCover.CreateMulticutTree(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Node&gt;, int, MulticutInTrees.Graphs.Node[])')

Create the [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') (star-graph) for the Multicut instance.  

***
[GenerateInstance(CommandLineOptions)](HknCrd8waM_7GXrXf+WiPw 'MulticutInTrees.InstanceGeneration.InstanceFromVertexCover.GenerateInstance(MulticutInTrees.CommandLineArguments.CommandLineOptions)')

Create an instance for MulticutInTrees from a file with a Vertex Cover instance.  

***
[ReadVertexCoverGraph(string, int)](76V2DTMeBbWVBBVFwzTxkw 'MulticutInTrees.InstanceGeneration.InstanceFromVertexCover.ReadVertexCoverGraph(string, int)')

Read a Vertex Cover instance from a file.  
