#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[InstanceFromCNFSAT](I+H_Bfhc68R2grqwJKB3+g 'MulticutInTrees.InstanceGeneration.InstanceFromCNFSAT')
## InstanceFromCNFSAT.CreateBackBoneStructure(int, Graph, Node, uint) Method
Create a path in the graph to attach either nodes, variable structures or clause structures to.  
```csharp
private static System.Collections.Generic.List<MulticutInTrees.Graphs.Node> CreateBackBoneStructure(int length, MulticutInTrees.Graphs.Graph graph, MulticutInTrees.Graphs.Node nodeToAttachTo, ref uint nodeCounter);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_InstanceFromCNFSAT_CreateBackBoneStructure(int_MulticutInTrees_Graphs_Graph_MulticutInTrees_Graphs_Node_uint)_length'></a>
`length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The length of the path.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceFromCNFSAT_CreateBackBoneStructure(int_MulticutInTrees_Graphs_Graph_MulticutInTrees_Graphs_Node_uint)_graph'></a>
`graph` [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
The [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') for the Multicut instance.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceFromCNFSAT_CreateBackBoneStructure(int_MulticutInTrees_Graphs_Graph_MulticutInTrees_Graphs_Node_uint)_nodeToAttachTo'></a>
`nodeToAttachTo` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') to attach the path to.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceFromCNFSAT_CreateBackBoneStructure(int_MulticutInTrees_Graphs_Graph_MulticutInTrees_Graphs_Node_uint)_nodeCounter'></a>
`nodeCounter` [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')  
Reference to the counter with [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') numbers, so no two [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s with the same [MulticutInTrees.Graphs.AbstractNode&lt;&gt;.ID](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractNode-1.ID 'MulticutInTrees.Graphs.AbstractNode`1.ID') will exist in the [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph').
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
A [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') with the created backbone. The [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s are shuffled, so iterating through them means walking over the backbone in a random order.
