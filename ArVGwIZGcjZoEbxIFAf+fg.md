#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')
## AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContractionI1Node(TNode, TNode, TNode) Method
Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of the [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the instance when an edge is contracted between an [I1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I1 'MulticutInTrees.Graphs.NodeType.I1')-node and any other node.  
```csharp
private void UpdateNodeTypesDuringEdgeContractionI1Node(TNode i1Node, TNode otherNode, TNode newNode);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContractionI1Node(TNode_TNode_TNode)_i1Node'></a>
`i1Node` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The [I1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I1 'MulticutInTrees.Graphs.NodeType.I1')-node that is an endpoint of the edge that is being contracted.
  
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContractionI1Node(TNode_TNode_TNode)_otherNode'></a>
`otherNode` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The other endpoint of the edge that is being contracted.
  
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContractionI1Node(TNode_TNode_TNode)_newNode'></a>
`newNode` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') that is the result of the edge contraction.
  
#### Exceptions
[System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/System.NotSupportedException 'System.NotSupportedException')  
Then when the edge that is being contracted exists between two nodes that have the wrong [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType').
