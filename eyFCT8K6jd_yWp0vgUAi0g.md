#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')
## AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContraction(TEdge, TNode) Method
Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of the [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the instance when an edge is contracted.  
```csharp
private void UpdateNodeTypesDuringEdgeContraction(TEdge contractedEdge, TNode newNode);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContraction(TEdge_TNode)_contractedEdge'></a>
`contractedEdge` [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge')  
The [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge') that is being contracted.
  
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContraction(TEdge_TNode)_newNode'></a>
`newNode` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') that is the result of the edge contraction.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [contractedEdge](eyFCT8K6jd_yWp0vgUAi0g#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContraction(TEdge_TNode)_contractedEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContraction(TEdge, TNode).contractedEdge') or [newNode](eyFCT8K6jd_yWp0vgUAi0g#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContraction(TEdge_TNode)_newNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContraction(TEdge, TNode).newNode') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/System.NotSupportedException 'System.NotSupportedException')  
Thrown when the [Type](zcWo0sw7Tga8U3ff82k0UA 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.Type') of either endpoint of [contractedEdge](eyFCT8K6jd_yWp0vgUAi0g#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContraction(TEdge_TNode)_contractedEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContraction(TEdge, TNode).contractedEdge') is [Other](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_Other 'MulticutInTrees.Graphs.NodeType.Other'). In that case, please update the types of the nodes by calling . Or, when [contractedEdge](eyFCT8K6jd_yWp0vgUAi0g#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContraction(TEdge_TNode)_contractedEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContraction(TEdge, TNode).contractedEdge') exists between two nodes that have the wrong [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType').
#### See Also
- [UpdateNodeTypes()](2hZUDiFtdTeSUFT1zyHC0g 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypes()')
