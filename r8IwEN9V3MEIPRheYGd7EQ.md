#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')
## AbstractGraph&lt;TEdge,TNode&gt;.GetEdgeBetween(TNode, TNode) Method
Returns the [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge') between [endpoint1](r8IwEN9V3MEIPRheYGd7EQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetEdgeBetween(TNode_TNode)_endpoint1 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetEdgeBetween(TNode, TNode).endpoint1') and [endpoint2](r8IwEN9V3MEIPRheYGd7EQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetEdgeBetween(TNode_TNode)_endpoint2 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetEdgeBetween(TNode, TNode).endpoint2').  
```csharp
public TEdge GetEdgeBetween(TNode endpoint1, TNode endpoint2);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetEdgeBetween(TNode_TNode)_endpoint1'></a>
`endpoint1` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The first endpoint of the [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge').
  
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetEdgeBetween(TNode_TNode)_endpoint2'></a>
`endpoint2` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The second endpoint of the [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge').
  
#### Returns
[TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge')  
The [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge') between [endpoint1](r8IwEN9V3MEIPRheYGd7EQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetEdgeBetween(TNode_TNode)_endpoint1 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetEdgeBetween(TNode, TNode).endpoint1') and [endpoint2](r8IwEN9V3MEIPRheYGd7EQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetEdgeBetween(TNode_TNode)_endpoint2 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetEdgeBetween(TNode, TNode).endpoint2').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [endpoint1](r8IwEN9V3MEIPRheYGd7EQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetEdgeBetween(TNode_TNode)_endpoint1 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetEdgeBetween(TNode, TNode).endpoint1') or [endpoint2](r8IwEN9V3MEIPRheYGd7EQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetEdgeBetween(TNode_TNode)_endpoint2 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetEdgeBetween(TNode, TNode).endpoint2') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[NotInGraphException](4T83sH6GHFBrF7I61xGrBA 'MulticutInTrees.Exceptions.NotInGraphException')  
Thrown when the [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge') between [endpoint1](r8IwEN9V3MEIPRheYGd7EQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetEdgeBetween(TNode_TNode)_endpoint1 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetEdgeBetween(TNode, TNode).endpoint1') and [endpoint2](r8IwEN9V3MEIPRheYGd7EQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetEdgeBetween(TNode_TNode)_endpoint2 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetEdgeBetween(TNode, TNode).endpoint2') does not exist in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').
