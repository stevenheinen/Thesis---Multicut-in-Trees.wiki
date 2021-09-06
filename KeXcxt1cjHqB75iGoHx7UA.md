#### [MulticutInTrees](home 'home')
### [MulticutInTrees.MulticutProblem](799Lf8pdYfCX5SUBMp3Kew 'MulticutInTrees.MulticutProblem').[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')
## DemandPair.UpdateEndpointsAfterEdgeContraction(Edge&lt;Node&gt;, Node) Method
Update [Node1](Ks4xwK4eOi3hswP4++DjfQ 'MulticutInTrees.MulticutProblem.DemandPair.Node1') and [Node2](SroZFItQFlDa8zWfXooQig 'MulticutInTrees.MulticutProblem.DemandPair.Node2') after an edge was contracted.  
```csharp
public void UpdateEndpointsAfterEdgeContraction(MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node> contractedEdge, MulticutInTrees.Graphs.Node newNode);
```
#### Parameters
<a name='MulticutInTrees_MulticutProblem_DemandPair_UpdateEndpointsAfterEdgeContraction(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node)_contractedEdge'></a>
`contractedEdge` [MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')  
The [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;') that was contracted.
  
<a name='MulticutInTrees_MulticutProblem_DemandPair_UpdateEndpointsAfterEdgeContraction(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node)_newNode'></a>
`newNode` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') that is the result of the contraction of [contractedEdge](KeXcxt1cjHqB75iGoHx7UA#MulticutInTrees_MulticutProblem_DemandPair_UpdateEndpointsAfterEdgeContraction(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node)_contractedEdge 'MulticutInTrees.MulticutProblem.DemandPair.UpdateEndpointsAfterEdgeContraction(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Node).contractedEdge').
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [contractedEdge](KeXcxt1cjHqB75iGoHx7UA#MulticutInTrees_MulticutProblem_DemandPair_UpdateEndpointsAfterEdgeContraction(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node)_contractedEdge 'MulticutInTrees.MulticutProblem.DemandPair.UpdateEndpointsAfterEdgeContraction(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Node).contractedEdge') or [newNode](KeXcxt1cjHqB75iGoHx7UA#MulticutInTrees_MulticutProblem_DemandPair_UpdateEndpointsAfterEdgeContraction(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Node)_newNode 'MulticutInTrees.MulticutProblem.DemandPair.UpdateEndpointsAfterEdgeContraction(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Node).newNode') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
