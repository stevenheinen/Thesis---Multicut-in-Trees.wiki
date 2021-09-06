#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms').[Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm')
## Algorithm.CutEdge(Edge&lt;Node&gt;, PerformanceMeasurements) Method
Add this edge to the solution, remove all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that go over this edge, and contract it.  
```csharp
protected internal MulticutInTrees.Graphs.Node CutEdge(MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node> edge, MulticutInTrees.MulticutProblem.PerformanceMeasurements measurements);
```
#### Parameters
<a name='MulticutInTrees_Algorithms_Algorithm_CutEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_edge'></a>
`edge` [MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')  
The tuple of [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s representing the edge to be cut.
  
<a name='MulticutInTrees_Algorithms_Algorithm_CutEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_measurements'></a>
`measurements` [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements')  
The set of [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') that should be used to count the operations needed during this modification.
  
#### Returns
[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') that is the resulting node of the edge contraction.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [edge](9HwTbfOFtNgrQ2WXxgwgMw#MulticutInTrees_Algorithms_Algorithm_CutEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_edge 'MulticutInTrees.Algorithms.Algorithm.CutEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements).edge') or [measurements](9HwTbfOFtNgrQ2WXxgwgMw#MulticutInTrees_Algorithms_Algorithm_CutEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_measurements 'MulticutInTrees.Algorithms.Algorithm.CutEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements).measurements') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[NotInGraphException](4T83sH6GHFBrF7I61xGrBA 'MulticutInTrees.Exceptions.NotInGraphException')  
Thrown when [edge](9HwTbfOFtNgrQ2WXxgwgMw#MulticutInTrees_Algorithms_Algorithm_CutEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_edge 'MulticutInTrees.Algorithms.Algorithm.CutEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements).edge') is not part of the tree.
[InvalidEdgeException](LALBHzaCnkGAc1gbU0RU0A 'MulticutInTrees.Exceptions.InvalidEdgeException')  
Thrown when [edge](9HwTbfOFtNgrQ2WXxgwgMw#MulticutInTrees_Algorithms_Algorithm_CutEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_edge 'MulticutInTrees.Algorithms.Algorithm.CutEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements).edge') is not a valid edge.
