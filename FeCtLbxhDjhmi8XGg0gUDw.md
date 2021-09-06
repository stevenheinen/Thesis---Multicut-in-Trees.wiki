#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms').[Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm')
## Algorithm.ContractEdge(Edge&lt;Node&gt;, PerformanceMeasurements) Method
Contract an edge.  
```csharp
protected internal MulticutInTrees.Graphs.Node ContractEdge(MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node> edge, MulticutInTrees.MulticutProblem.PerformanceMeasurements measurements);
```
#### Parameters
<a name='MulticutInTrees_Algorithms_Algorithm_ContractEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_edge'></a>
`edge` [MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')  
The [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;') to be contracted.
  
<a name='MulticutInTrees_Algorithms_Algorithm_ContractEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_measurements'></a>
`measurements` [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements')  
The set of [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') that should be used to count the operations needed during this modification.
  
#### Returns
[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') that is the resulting node of the edge contraction.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [edge](FeCtLbxhDjhmi8XGg0gUDw#MulticutInTrees_Algorithms_Algorithm_ContractEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_edge 'MulticutInTrees.Algorithms.Algorithm.ContractEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements).edge') or [measurements](FeCtLbxhDjhmi8XGg0gUDw#MulticutInTrees_Algorithms_Algorithm_ContractEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_measurements 'MulticutInTrees.Algorithms.Algorithm.ContractEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements).measurements') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[NotInGraphException](4T83sH6GHFBrF7I61xGrBA 'MulticutInTrees.Exceptions.NotInGraphException')  
Thrown when [edge](FeCtLbxhDjhmi8XGg0gUDw#MulticutInTrees_Algorithms_Algorithm_ContractEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_edge 'MulticutInTrees.Algorithms.Algorithm.ContractEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements).edge') is not part of the input.
[InvalidEdgeException](LALBHzaCnkGAc1gbU0RU0A 'MulticutInTrees.Exceptions.InvalidEdgeException')  
Thrown when [edge](FeCtLbxhDjhmi8XGg0gUDw#MulticutInTrees_Algorithms_Algorithm_ContractEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_edge 'MulticutInTrees.Algorithms.Algorithm.ContractEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements).edge') is a self-loop.
