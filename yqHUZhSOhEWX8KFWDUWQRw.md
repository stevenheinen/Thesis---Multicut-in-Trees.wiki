#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[InstanceFromVertexCover](jsXlhibv71_iRVCEXGQEBQ 'MulticutInTrees.InstanceGeneration.InstanceFromVertexCover')
## InstanceFromVertexCover.CreateDemandPairs(Graph, Node[], IEnumerable&lt;Edge&lt;Node&gt;&gt;) Method
Create the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s for the multicut instance.  
```csharp
private static MulticutInTrees.CountedDatastructures.CountedCollection<MulticutInTrees.MulticutProblem.DemandPair> CreateDemandPairs(MulticutInTrees.Graphs.Graph multicutTree, MulticutInTrees.Graphs.Node[] nodesInTree, System.Collections.Generic.IEnumerable<MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node>> edgesInVertexCoverGraph);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_InstanceFromVertexCover_CreateDemandPairs(MulticutInTrees_Graphs_Graph_MulticutInTrees_Graphs_Node___System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_multicutTree'></a>
`multicutTree` [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
The [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') with the Multicut tree.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceFromVertexCover_CreateDemandPairs(MulticutInTrees_Graphs_Graph_MulticutInTrees_Graphs_Node___System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_nodesInTree'></a>
`nodesInTree` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Array with [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the [multicutTree](yqHUZhSOhEWX8KFWDUWQRw#MulticutInTrees_InstanceGeneration_InstanceFromVertexCover_CreateDemandPairs(MulticutInTrees_Graphs_Graph_MulticutInTrees_Graphs_Node___System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_multicutTree 'MulticutInTrees.InstanceGeneration.InstanceFromVertexCover.CreateDemandPairs(MulticutInTrees.Graphs.Graph, MulticutInTrees.Graphs.Node[], System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;).multicutTree'), indexed by their [MulticutInTrees.Graphs.AbstractNode&lt;&gt;.ID](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractNode-1.ID 'MulticutInTrees.Graphs.AbstractNode`1.ID').
  
<a name='MulticutInTrees_InstanceGeneration_InstanceFromVertexCover_CreateDemandPairs(MulticutInTrees_Graphs_Graph_MulticutInTrees_Graphs_Node___System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edgesInVertexCoverGraph'></a>
`edgesInVertexCoverGraph` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')s in the Vertex Cover instance, to be converted into [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s.
  
#### Returns
[MulticutInTrees.CountedDatastructures.CountedCollection&lt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')  
A [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') with [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the Multicut instance.
