#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms').[GurobiMIPAlgorithm](qJMjQ784yBVgScW8992GKQ 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm')
## GurobiMIPAlgorithm.GurobiMIPAlgorithm(Graph, IEnumerable&lt;DemandPair&gt;) Constructor
Constructor for the [GurobiMIPAlgorithm](qJMjQ784yBVgScW8992GKQ 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm') directly from a [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') and [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s instead of a [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance').  
```csharp
internal GurobiMIPAlgorithm(MulticutInTrees.Graphs.Graph tree, System.Collections.Generic.IEnumerable<MulticutInTrees.MulticutProblem.DemandPair> demandPairs);
```
#### Parameters
<a name='MulticutInTrees_Algorithms_GurobiMIPAlgorithm_GurobiMIPAlgorithm(MulticutInTrees_Graphs_Graph_System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_tree'></a>
`tree` [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
The tree to run the algorithm on.
  
<a name='MulticutInTrees_Algorithms_GurobiMIPAlgorithm_GurobiMIPAlgorithm(MulticutInTrees_Graphs_Graph_System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_demandPairs'></a>
`demandPairs` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [tree](pjq_LX+7Jgk3XTkfpRyzhA#MulticutInTrees_Algorithms_GurobiMIPAlgorithm_GurobiMIPAlgorithm(MulticutInTrees_Graphs_Graph_System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_tree 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm.GurobiMIPAlgorithm(MulticutInTrees.Graphs.Graph, System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).tree') or [demandPairs](pjq_LX+7Jgk3XTkfpRyzhA#MulticutInTrees_Algorithms_GurobiMIPAlgorithm_GurobiMIPAlgorithm(MulticutInTrees_Graphs_Graph_System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_demandPairs 'MulticutInTrees.Algorithms.GurobiMIPAlgorithm.GurobiMIPAlgorithm(MulticutInTrees.Graphs.Graph, System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).demandPairs') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
