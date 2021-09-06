#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')
## AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContractionL1Node(TNode, TNode, TNode) Method
Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of the [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the instance when an edge is contracted between an [L1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_L1 'MulticutInTrees.Graphs.NodeType.L1')-leaf and any other node.  
```csharp
private void UpdateNodeTypesDuringEdgeContractionL1Node(TNode l1Leaf, TNode otherNode, TNode newNode);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContractionL1Node(TNode_TNode_TNode)_l1Leaf'></a>
`l1Leaf` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The [L1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_L1 'MulticutInTrees.Graphs.NodeType.L1')-leaf that is an endpoint of the edge that is being contracted.
  
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContractionL1Node(TNode_TNode_TNode)_otherNode'></a>
`otherNode` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The other endpoint of the edge that is being contracted.
  
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContractionL1Node(TNode_TNode_TNode)_newNode'></a>
`newNode` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') that is the result of the edge contraction.
  
#### Exceptions
[System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/System.NotSupportedException 'System.NotSupportedException')  
Then when the edge that is being contracted exists between two nodes that have the wrong [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType').
