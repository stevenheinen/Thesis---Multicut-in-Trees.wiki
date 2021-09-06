#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs')
## AbstractGraph&lt;TEdge,TNode&gt; Class
Implementation of a graph.  
```csharp
public abstract class AbstractGraph<TEdge,TNode>
    where TEdge : MulticutInTrees.Graphs.Edge<TNode>
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>
```
#### Type parameters
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge'></a>
`TEdge`  
The type of edges in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').
  
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode'></a>
`TNode`  
The type of nodes in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; AbstractGraph&lt;TEdge,TNode&gt;  

Derived  
&#8627; [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
&#8627; [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree')  
### Constructors

***
[AbstractGraph()](dGHNsHLePdaOrbWaAYZw0Q 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.AbstractGraph()')

Constructor for a [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  
### Properties

***
[InternalEdges](EE4P2RsycwgaX5O1utluAg 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.InternalEdges')

The internal [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of edges in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  

***
[InternalNodes](IwN6H39V2laTsmH4VuvB+Q 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.InternalNodes')

The internal [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of nodes in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  

***
[MockCounter](VK14+tODF1aXh9lnsVUZ_g 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.MockCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that can be used for operations that should not affect the performance of an [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') or [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  
            

***
[NodeTupleToEdge](wscsZUzUSZvS_QaIj9+oBQ 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.NodeTupleToEdge')

[System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') from a tuple of [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')s to the [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge') between them, if it exists.  
            
### Methods

***
[AddNode(TNode, Counter)](SSDaLyO2xRC1EXNrXC4fLQ 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.AddNode(TNode, MulticutInTrees.CountedDatastructures.Counter)')

Add a new [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')[node](SSDaLyO2xRC1EXNrXC4fLQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__AddNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.AddNode(TNode, MulticutInTrees.CountedDatastructures.Counter).node') to this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  

***
[ChangeEndpointOfEdge(TEdge, TNode, TNode, Counter)](N1KebhhOTQcx2oQr05akbQ 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.ChangeEndpointOfEdge(TEdge, TNode, TNode, MulticutInTrees.CountedDatastructures.Counter)')

Change the endpoint of [edge](N1KebhhOTQcx2oQr05akbQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__ChangeEndpointOfEdge(TEdge_TNode_TNode_MulticutInTrees_CountedDatastructures_Counter)_edge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.ChangeEndpointOfEdge(TEdge, TNode, TNode, MulticutInTrees.CountedDatastructures.Counter).edge') from [oldEndpoint](N1KebhhOTQcx2oQr05akbQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__ChangeEndpointOfEdge(TEdge_TNode_TNode_MulticutInTrees_CountedDatastructures_Counter)_oldEndpoint 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.ChangeEndpointOfEdge(TEdge, TNode, TNode, MulticutInTrees.CountedDatastructures.Counter).oldEndpoint') to [newEndpoint](N1KebhhOTQcx2oQr05akbQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__ChangeEndpointOfEdge(TEdge_TNode_TNode_MulticutInTrees_CountedDatastructures_Counter)_newEndpoint 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.ChangeEndpointOfEdge(TEdge, TNode, TNode, MulticutInTrees.CountedDatastructures.Counter).newEndpoint').  

***
[ChangeLeavesFromNodeToType(TNode, NodeType, NodeType)](BwzZLo_W02qSQ1SE3KaMTg 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.ChangeLeavesFromNodeToType(TNode, MulticutInTrees.Graphs.NodeType, MulticutInTrees.Graphs.NodeType)')

Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of all the leaves of [parentNode](BwzZLo_W02qSQ1SE3KaMTg#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__ChangeLeavesFromNodeToType(TNode_MulticutInTrees_Graphs_NodeType_MulticutInTrees_Graphs_NodeType)_parentNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.ChangeLeavesFromNodeToType(TNode, MulticutInTrees.Graphs.NodeType, MulticutInTrees.Graphs.NodeType).parentNode').  

***
[ContractEdge(TEdge, Counter)](qRIoXmTJPHOCqsMBJWs4kQ 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.ContractEdge(TEdge, MulticutInTrees.CountedDatastructures.Counter)')

Contract an edge.  

***
[DetermineTypesOfInternalNodes(HashSet&lt;TNode&gt;, List&lt;TNode&gt;)](SA4YrLxj4Gm+6gZdREViyA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.DetermineTypesOfInternalNodes(System.Collections.Generic.HashSet&lt;TNode&gt;, System.Collections.Generic.List&lt;TNode&gt;)')

Determines the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType') of all internal nodes.  

***
[DetermineTypesOfLeaves(List&lt;TNode&gt;)](j+xodMR6o24pI3kKXrla7g 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.DetermineTypesOfLeaves(System.Collections.Generic.List&lt;TNode&gt;)')

Determines the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType') of all leaves.  

***
[Edges(Counter)](gukbC653dmBH0bTreOA6Og 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.Edges(MulticutInTrees.CountedDatastructures.Counter)')

The publically visible collection of edges in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;'). Edges cannot be edited directly.  
<br />  
See also: , , ,  and .  

***
[FindLeaves(List&lt;TNode&gt;, HashSet&lt;TNode&gt;, List&lt;TNode&gt;)](GZZdsndf9tJwxmhHgM7v6Q 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.FindLeaves(System.Collections.Generic.List&lt;TNode&gt;, System.Collections.Generic.HashSet&lt;TNode&gt;, System.Collections.Generic.List&lt;TNode&gt;)')

Find all the leaves in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  

***
[GetEdgeBetween(TNode, TNode)](r8IwEN9V3MEIPRheYGd7EQ 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetEdgeBetween(TNode, TNode)')

Returns the [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge') between [endpoint1](r8IwEN9V3MEIPRheYGd7EQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetEdgeBetween(TNode_TNode)_endpoint1 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetEdgeBetween(TNode, TNode).endpoint1') and [endpoint2](r8IwEN9V3MEIPRheYGd7EQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetEdgeBetween(TNode_TNode)_endpoint2 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetEdgeBetween(TNode, TNode).endpoint2').  

***
[GetNeighbouringEdges(TNode, Counter)](lK7qGIVZOlGqc1oFHdOxUA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetNeighbouringEdges(TNode, MulticutInTrees.CountedDatastructures.Counter)')

Returns an [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') of [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge')s that are connected to [node](lK7qGIVZOlGqc1oFHdOxUA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetNeighbouringEdges(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetNeighbouringEdges(TNode, MulticutInTrees.CountedDatastructures.Counter).node').  

***
[HasNode(TNode, Counter)](xEU5Y8uUMdulIHTdWmcwxg 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.HasNode(TNode, MulticutInTrees.CountedDatastructures.Counter)')

Finds whether [node](xEU5Y8uUMdulIHTdWmcwxg#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__HasNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.HasNode(TNode, MulticutInTrees.CountedDatastructures.Counter).node') is part of this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  

***
[IsAcyclic(Counter)](GdHMdFAkUSA82AqWRzwOlQ 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.IsAcyclic(MulticutInTrees.CountedDatastructures.Counter)')

Checks whether this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') is acyclic.  

***
[IsConnected(Counter)](NdfxDxSZj2tRpbiVIdpEmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.IsConnected(MulticutInTrees.CountedDatastructures.Counter)')

Checks whether this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') is connected.  

***
[IsTree(Counter)](E+FBpcCiYMMNlVmPitREIw 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.IsTree(MulticutInTrees.CountedDatastructures.Counter)')

Checks whether this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') is a tree.  

***
[NodePathToEdgePath(IList&lt;TNode&gt;)](K49jDzY14gznOb4axM0b0A 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.NodePathToEdgePath(System.Collections.Generic.IList&lt;TNode&gt;)')

Transforms an [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') with [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')s representing a path to a [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') with tuples of two [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')s representing the edges on the path.  

***
[Nodes(Counter)](5Ttx+oIUnUK9JQT_ooLxRg 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.Nodes(MulticutInTrees.CountedDatastructures.Counter)')

The publically visible collection of nodes in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;'). Nodes cannot be edited directly.  
<br />  
See also: , ,  and .  

***
[NumberOfEdges(Counter)](Hl3JCbnSEtfhVm3j3jSnbA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.NumberOfEdges(MulticutInTrees.CountedDatastructures.Counter)')

The number of edges in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  

***
[NumberOfNodes(Counter)](fpCeV_bA60Lj6bTqUF9VzQ 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.NumberOfNodes(MulticutInTrees.CountedDatastructures.Counter)')

The number of nodes in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  

***
[RemoveAllEdges(Counter)](6Ht9cOJXPDt7DmIbmuRH9g 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.RemoveAllEdges(MulticutInTrees.CountedDatastructures.Counter)')

Removes all [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge')s from this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  

***
[RemoveAllNodes(Counter)](Op0KzVQl8gLYmsPBqcPD2A 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.RemoveAllNodes(MulticutInTrees.CountedDatastructures.Counter)')

Removes all [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')s from this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  

***
[ToString()](6G_1lhrC6k+K3hAqHqpYLg 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.ToString()')

Creates a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') representation of this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  
Looks like "Graph with n nodes and m edges", where "n" and "m" are numbers.  

***
[UpdateNodeTypes()](2hZUDiFtdTeSUFT1zyHC0g 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypes()')

Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType') for all the nodes in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  

***
[UpdateNodeTypesDuringEdgeContraction(TEdge, TNode)](eyFCT8K6jd_yWp0vgUAi0g 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContraction(TEdge, TNode)')

Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of the [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the instance when an edge is contracted.  

***
[UpdateNodeTypesDuringEdgeContractionI1Node(TNode, TNode, TNode)](ArVGwIZGcjZoEbxIFAf+fg 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContractionI1Node(TNode, TNode, TNode)')

Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of the [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the instance when an edge is contracted between an [I1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I1 'MulticutInTrees.Graphs.NodeType.I1')-node and any other node.  

***
[UpdateNodeTypesDuringEdgeContractionI2Node(TNode, TNode, TNode)](QvjJoOHnug30IPBOrVITsA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContractionI2Node(TNode, TNode, TNode)')

Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of the [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the instance when an edge is contracted between an [I2](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I2 'MulticutInTrees.Graphs.NodeType.I2')-node and any other node.  

***
[UpdateNodeTypesDuringEdgeContractionI3Node(TNode, TNode, TNode)](IfpwNTxO2Nvds2ICxzG6xw 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContractionI3Node(TNode, TNode, TNode)')

Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of the [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the instance when an edge is contracted between an [I3](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I3 'MulticutInTrees.Graphs.NodeType.I3')-node and any other node.  

***
[UpdateNodeTypesDuringEdgeContractionL1Node(TNode, TNode, TNode)](x2CcExpwFM4N8coBQHm1eA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContractionL1Node(TNode, TNode, TNode)')

Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of the [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the instance when an edge is contracted between an [L1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_L1 'MulticutInTrees.Graphs.NodeType.L1')-leaf and any other node.  

***
[UpdateNodeTypesDuringEdgeContractionL2Node(TNode, TNode, TNode)](Kn91Oy1LGFpBimIcf+XeRw 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContractionL2Node(TNode, TNode, TNode)')

Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of the [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the instance when an edge is contracted between an [L2](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_L2 'MulticutInTrees.Graphs.NodeType.L2')-leaf and any other node.  

***
[UpdateNodeTypesDuringEdgeContractionL3Node(TNode, TNode, TNode)](70n1yWTteP0dfw6s25dATA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesDuringEdgeContractionL3Node(TNode, TNode, TNode)')

Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of the [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in the instance when an edge is contracted between an [L3](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_L3 'MulticutInTrees.Graphs.NodeType.L3')-leaf and any other node.  

***
[UpdateNodeTypesEdgeContractionI1I3(TNode, TNode, TNode)](Pyqnd4G+zPaMLyERquUtsA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesEdgeContractionI1I3(TNode, TNode, TNode)')

Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of the [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')s in the instance when an edge between an [I1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I1 'MulticutInTrees.Graphs.NodeType.I1')-node and an [I3](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I3 'MulticutInTrees.Graphs.NodeType.I3')-node is contracted.  

***
[UpdateNodeTypesEdgeContractionL1I1(TNode, TNode)](zhet2FhJpDiZKSw4QBKkPw 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.UpdateNodeTypesEdgeContractionL1I1(TNode, TNode)')

Update the [NodeType](GoBQncyQ7ImkibcW4Ml4AQ 'MulticutInTrees.Graphs.NodeType')s of the [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')s in the instance when an edge between an [I1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I1 'MulticutInTrees.Graphs.NodeType.I1')-node and an [L1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_L1 'MulticutInTrees.Graphs.NodeType.L1')-leaf is contracted.  
