#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms').[Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm')
## Algorithm.UpdateCaterpillarComponentsI1I3Node(Node, PerformanceMeasurements) Method
Update the caterpillar components when an edge between a [I1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I1 'MulticutInTrees.Graphs.NodeType.I1')-node and a [I3](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I3 'MulticutInTrees.Graphs.NodeType.I3')-node is contracted.  
```csharp
private bool UpdateCaterpillarComponentsI1I3Node(MulticutInTrees.Graphs.Node i3Node, MulticutInTrees.MulticutProblem.PerformanceMeasurements measurements);
```
#### Parameters
<a name='MulticutInTrees_Algorithms_Algorithm_UpdateCaterpillarComponentsI1I3Node(MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_i3Node'></a>
`i3Node` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The [I3](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I3 'MulticutInTrees.Graphs.NodeType.I3')-node of the contracted edge.
  
<a name='MulticutInTrees_Algorithms_Algorithm_UpdateCaterpillarComponentsI1I3Node(MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_measurements'></a>
`measurements` [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements')  
The [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') that need to be used.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the caterpillar components have to be recomputed after the edge contraction.
