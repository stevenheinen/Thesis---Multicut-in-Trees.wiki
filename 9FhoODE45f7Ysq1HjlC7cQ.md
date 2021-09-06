#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[DominatedEdge](cSbKBFJeSUz08mQngMpoHQ 'MulticutInTrees.ReductionRules.DominatedEdge')
## DominatedEdge.FindEdgesOnShortestDemandPathThroughEdge(Edge&lt;Node&gt;) Method
Finds all edges that are on the shortest [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') through [edge](9FhoODE45f7Ysq1HjlC7cQ#MulticutInTrees_ReductionRules_DominatedEdge_FindEdgesOnShortestDemandPathThroughEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_edge 'MulticutInTrees.ReductionRules.DominatedEdge.FindEdgesOnShortestDemandPathThroughEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;).edge').  
```csharp
protected System.Collections.Generic.IEnumerable<MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node>> FindEdgesOnShortestDemandPathThroughEdge(MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node> edge);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_DominatedEdge_FindEdgesOnShortestDemandPathThroughEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_edge'></a>
`edge` [MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')  
The [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;') for which we want to know the edges on the shortest [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') through it.
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') with all edges on the shortest [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') through [edge](9FhoODE45f7Ysq1HjlC7cQ#MulticutInTrees_ReductionRules_DominatedEdge_FindEdgesOnShortestDemandPathThroughEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_edge 'MulticutInTrees.ReductionRules.DominatedEdge.FindEdgesOnShortestDemandPathThroughEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;).edge').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [edge](9FhoODE45f7Ysq1HjlC7cQ#MulticutInTrees_ReductionRules_DominatedEdge_FindEdgesOnShortestDemandPathThroughEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_edge 'MulticutInTrees.ReductionRules.DominatedEdge.FindEdgesOnShortestDemandPathThroughEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;).edge') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
