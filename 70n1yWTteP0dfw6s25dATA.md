#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')
## AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContractionL3Node(TNode, TNode, TNode) Method
Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of the [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the instance when an edge is contracted between an [L3](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_L3 'MulticutInTrees.Graphs.NodeType.L3')-leaf and any other node.  
```csharp
private static void UpdateNodeTypesDuringEdgeContractionL3Node(TNode l3Leaf, TNode otherNode, TNode newNode);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContractionL3Node(TNode_TNode_TNode)_l3Leaf'></a>
`l3Leaf` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The [L3](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_L3 'MulticutInTrees.Graphs.NodeType.L3')-leaf that is an endpoint of the edge that is being contracted.
  
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContractionL3Node(TNode_TNode_TNode)_otherNode'></a>
`otherNode` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The other endpoint of the edge that is being contracted.
  
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__UpdateNodeTypesDuringEdgeContractionL3Node(TNode_TNode_TNode)_newNode'></a>
`newNode` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') that is the result of the edge contraction.
  
#### Exceptions
[System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/System.NotSupportedException 'System.NotSupportedException')  
Then when the edge that is being contracted exists between two nodes that have the wrong [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType').
