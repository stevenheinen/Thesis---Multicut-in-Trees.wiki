#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[InstanceFromVertexCover](jsXlhibv71_iRVCEXGQEBQ 'MulticutInTrees.InstanceGeneration.InstanceFromVertexCover')
## InstanceFromVertexCover.CreateMulticutTree(IEnumerable&lt;Node&gt;, int, Node[]) Method
Create the [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') (star-graph) for the Multicut instance.  
```csharp
private static MulticutInTrees.Graphs.Graph CreateMulticutTree(System.Collections.Generic.IEnumerable<MulticutInTrees.Graphs.Node> nodesInVertexCoverGraph, int numberOfNodes, out MulticutInTrees.Graphs.Node[] nodesInTree);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_InstanceFromVertexCover_CreateMulticutTree(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Node__int_MulticutInTrees_Graphs_Node__)_nodesInVertexCoverGraph'></a>
`nodesInVertexCoverGraph` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the Vertex Cover instance.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceFromVertexCover_CreateMulticutTree(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Node__int_MulticutInTrees_Graphs_Node__)_numberOfNodes'></a>
`numberOfNodes` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of nodes in the Vertex Cover instance.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceFromVertexCover_CreateMulticutTree(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Node__int_MulticutInTrees_Graphs_Node__)_nodesInTree'></a>
`nodesInTree` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array with [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the Multicut tree, indexed on their [MulticutInTrees.Graphs.AbstractNode&lt;&gt;.ID](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractNode-1.ID 'MulticutInTrees.Graphs.AbstractNode`1.ID').
  
#### Returns
[Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
A [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') that is the Multicut tree/star-graph.
