#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[IdleEdge](CDUZIEDqr5251hkh_w5O4A 'MulticutInTrees.ReductionRules.IdleEdge')
## IdleEdge.CanEdgeBeContracted(Edge&lt;Node&gt;) Method
Checks whether an edge can be contracted. This is the case when no demand pairs use this edge.  
```csharp
private bool CanEdgeBeContracted(MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node> edge);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_IdleEdge_CanEdgeBeContracted(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_edge'></a>
`edge` [MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')  
The [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;') for which we want to know if it can be contracted.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if we can contract [edge](9S+DOK3R_ic7guv87tmc+A#MulticutInTrees_ReductionRules_IdleEdge_CanEdgeBeContracted(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_edge 'MulticutInTrees.ReductionRules.IdleEdge.CanEdgeBeContracted(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;).edge'), [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [edge](9S+DOK3R_ic7guv87tmc+A#MulticutInTrees_ReductionRules_IdleEdge_CanEdgeBeContracted(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_edge 'MulticutInTrees.ReductionRules.IdleEdge.CanEdgeBeContracted(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;).edge') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
