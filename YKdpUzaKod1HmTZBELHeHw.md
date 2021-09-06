#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[Utils](OnLD2n9biR5Tk2788ViGcQ 'MulticutInTrees.Utilities.Utils')
## Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge) Method
Orders a [TEdge](YKdpUzaKod1HmTZBELHeHw#MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_TEdge 'MulticutInTrees.Utilities.Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge).TEdge') in such a way that the [TNode](YKdpUzaKod1HmTZBELHeHw#MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_TNode 'MulticutInTrees.Utilities.Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge).TNode') with the smallest [MulticutInTrees.Graphs.AbstractNode&lt;&gt;.ID](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractNode-1.ID 'MulticutInTrees.Graphs.AbstractNode`1.ID') is the first element of the resulting tuple.  
```csharp
public static (TNode,TNode) OrderEdgeSmallToLarge<TEdge,TNode>(TEdge edge)
    where TEdge : MulticutInTrees.Graphs.Edge<TNode>
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>;
```
#### Type parameters
<a name='MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_TEdge'></a>
`TEdge`  
The type of edge.
  
<a name='MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_TNode'></a>
`TNode`  
The type of nodes the edge is between.
  
#### Parameters
<a name='MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_edge'></a>
`edge` [TEdge](YKdpUzaKod1HmTZBELHeHw#MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_TEdge 'MulticutInTrees.Utilities.Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge).TEdge')  
The tuple of [TNode](YKdpUzaKod1HmTZBELHeHw#MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_TNode 'MulticutInTrees.Utilities.Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge).TNode')s representing the edge we want to order.
  
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[TNode](YKdpUzaKod1HmTZBELHeHw#MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_TNode 'MulticutInTrees.Utilities.Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge).TNode')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[TNode](YKdpUzaKod1HmTZBELHeHw#MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_TNode 'MulticutInTrees.Utilities.Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge).TNode')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
A tuple with the same [TNode](YKdpUzaKod1HmTZBELHeHw#MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_TNode 'MulticutInTrees.Utilities.Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge).TNode')s as [edge](YKdpUzaKod1HmTZBELHeHw#MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_edge 'MulticutInTrees.Utilities.Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge).edge'), such that the [TNode](YKdpUzaKod1HmTZBELHeHw#MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_TNode 'MulticutInTrees.Utilities.Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge).TNode') with the smallest [MulticutInTrees.Graphs.AbstractNode&lt;&gt;.ID](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractNode-1.ID 'MulticutInTrees.Graphs.AbstractNode`1.ID') is the first element in the result.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown whein either endpoint of [edge](YKdpUzaKod1HmTZBELHeHw#MulticutInTrees_Utilities_Utils_OrderEdgeSmallToLarge_TEdge_TNode_(TEdge)_edge 'MulticutInTrees.Utilities.Utils.OrderEdgeSmallToLarge&lt;TEdge,TNode&gt;(TEdge).edge') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
