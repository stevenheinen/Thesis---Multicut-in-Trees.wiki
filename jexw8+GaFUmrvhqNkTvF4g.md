#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[MaximumMultiCommodityFlowInTrees](ke3SBDf0C_jydQc4kaHv6A 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees')
## MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt; Class
Representation of a single source-sink pair in the instance.  
```csharp
private class MaximumMultiCommodityFlowInTrees.Commodity<TNode>
    where TNode : MulticutInTrees.Graphs.RootedTreeNode
```
#### Type parameters
<a name='MulticutInTrees_Utilities_MaximumMultiCommodityFlowInTrees_Commodity_TNode__TNode'></a>
`TNode`  
The type of node in the problem.
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Commodity&lt;TNode&gt;  
### Constructors

***
[Commodity(TNode, TNode, Commodity&lt;TNode&gt;)](A9w9syelP2nNnQ8Q_FYjMQ 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.Commodity(TNode, TNode, MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;)')

Constructor for a [Commodity&lt;TNode&gt;](jexw8+GaFUmrvhqNkTvF4g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;') that is a copy of another existing [Commodity&lt;TNode&gt;](jexw8+GaFUmrvhqNkTvF4g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;').  

***
[Commodity(TNode, TNode)](JHggViDpuMicCbG56DxIjQ 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.Commodity(TNode, TNode)')

Constructor for a [Commodity&lt;TNode&gt;](jexw8+GaFUmrvhqNkTvF4g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;').  
### Properties

***
[EndPoint1](buyqIwEU0PsHHvfp8ZOs3A 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.EndPoint1')

The first endpoint of this commodity.  

***
[EndPoint2](e6rDwJ9ubE17bCvIPAMsAw 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.EndPoint2')

The second endpoint of this commodity.  

***
[OriginalCommodity](9W7fBgoSh15U86zuVvvAkA 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.OriginalCommodity')

The original [Commodity&lt;TNode&gt;](jexw8+GaFUmrvhqNkTvF4g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;') this [Commodity&lt;TNode&gt;](jexw8+GaFUmrvhqNkTvF4g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;') once was.  

***
[Path](yl+alTQDHV6od7NuYODwiw 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.Path')

The [TNode](jexw8+GaFUmrvhqNkTvF4g#MulticutInTrees_Utilities_MaximumMultiCommodityFlowInTrees_Commodity_TNode__TNode 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.TNode')s on the unique path between [EndPoint1](buyqIwEU0PsHHvfp8ZOs3A 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.EndPoint1') and [EndPoint2](e6rDwJ9ubE17bCvIPAMsAw 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.EndPoint2').  
### Methods

***
[EndpointInSubtree(HashSet&lt;TNode&gt;)](6VDAsplJDz259TFFT7_dZw 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.EndpointInSubtree(System.Collections.Generic.HashSet&lt;TNode&gt;)')

Returns the [TNode](jexw8+GaFUmrvhqNkTvF4g#MulticutInTrees_Utilities_MaximumMultiCommodityFlowInTrees_Commodity_TNode__TNode 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.TNode') that is the endpoint of this [Commodity&lt;TNode&gt;](jexw8+GaFUmrvhqNkTvF4g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;').  

***
[IsBetween(HashSet&lt;TNode&gt;)](szHFiT5tfwpcn+IZY3aO8w 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.IsBetween(System.Collections.Generic.HashSet&lt;TNode&gt;)')

Returns whether this [Commodity&lt;TNode&gt;](jexw8+GaFUmrvhqNkTvF4g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;') is between two [TNode](jexw8+GaFUmrvhqNkTvF4g#MulticutInTrees_Utilities_MaximumMultiCommodityFlowInTrees_Commodity_TNode__TNode 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.TNode')s in [nodes](szHFiT5tfwpcn+IZY3aO8w#MulticutInTrees_Utilities_MaximumMultiCommodityFlowInTrees_Commodity_TNode__IsBetween(System_Collections_Generic_HashSet_TNode_)_nodes 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.IsBetween(System.Collections.Generic.HashSet&lt;TNode&gt;).nodes').  

***
[IsBetween(TNode, HashSet&lt;TNode&gt;)](lNHQoHsBquHy4sHJ_9q0LA 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.IsBetween(TNode, System.Collections.Generic.HashSet&lt;TNode&gt;)')

Returns whether this [Commodity&lt;TNode&gt;](jexw8+GaFUmrvhqNkTvF4g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;') is between [node](lNHQoHsBquHy4sHJ_9q0LA#MulticutInTrees_Utilities_MaximumMultiCommodityFlowInTrees_Commodity_TNode__IsBetween(TNode_System_Collections_Generic_HashSet_TNode_)_node 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.IsBetween(TNode, System.Collections.Generic.HashSet&lt;TNode&gt;).node') and an [TNode](jexw8+GaFUmrvhqNkTvF4g#MulticutInTrees_Utilities_MaximumMultiCommodityFlowInTrees_Commodity_TNode__TNode 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.TNode') in [otherNodes](lNHQoHsBquHy4sHJ_9q0LA#MulticutInTrees_Utilities_MaximumMultiCommodityFlowInTrees_Commodity_TNode__IsBetween(TNode_System_Collections_Generic_HashSet_TNode_)_otherNodes 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.IsBetween(TNode, System.Collections.Generic.HashSet&lt;TNode&gt;).otherNodes').  

***
[IsPartlyInSubtree(HashSet&lt;TNode&gt;, TNode, Counter)](mbDYhzGPpieqlzdq1jXuJw 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.IsPartlyInSubtree(System.Collections.Generic.HashSet&lt;TNode&gt;, TNode, MulticutInTrees.CountedDatastructures.Counter)')

Returns whether this [Commodity&lt;TNode&gt;](jexw8+GaFUmrvhqNkTvF4g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;') has one endpoint in [nodesInSubtree](mbDYhzGPpieqlzdq1jXuJw#MulticutInTrees_Utilities_MaximumMultiCommodityFlowInTrees_Commodity_TNode__IsPartlyInSubtree(System_Collections_Generic_HashSet_TNode__TNode_MulticutInTrees_CountedDatastructures_Counter)_nodesInSubtree 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.IsPartlyInSubtree(System.Collections.Generic.HashSet&lt;TNode&gt;, TNode, MulticutInTrees.CountedDatastructures.Counter).nodesInSubtree') and leaves the subtree via [root](mbDYhzGPpieqlzdq1jXuJw#MulticutInTrees_Utilities_MaximumMultiCommodityFlowInTrees_Commodity_TNode__IsPartlyInSubtree(System_Collections_Generic_HashSet_TNode__TNode_MulticutInTrees_CountedDatastructures_Counter)_root 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.IsPartlyInSubtree(System.Collections.Generic.HashSet&lt;TNode&gt;, TNode, MulticutInTrees.CountedDatastructures.Counter).root').  

***
[ToString()](Dy90tVyERUfCRr9ucRROoA 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.ToString()')

Returns a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') representation of this [Commodity&lt;TNode&gt;](jexw8+GaFUmrvhqNkTvF4g 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;'). Looks like "([ep1], [ep2])", where ep1 is the [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') representation of [EndPoint1](buyqIwEU0PsHHvfp8ZOs3A 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.EndPoint1'), and ep2 the [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') representation of [EndPoint2](e6rDwJ9ubE17bCvIPAMsAw 'MulticutInTrees.Utilities.MaximumMultiCommodityFlowInTrees.Commodity&lt;TNode&gt;.EndPoint2').  
