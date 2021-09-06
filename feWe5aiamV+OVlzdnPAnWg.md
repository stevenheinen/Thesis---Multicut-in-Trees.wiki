#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[DinicMaxFlow](T8EV7+AYqs6GzBukpgyk7A 'MulticutInTrees.Utilities.DinicMaxFlow')
## DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode) Method
Compute the maximum flow in [inputGraph](feWe5aiamV+OVlzdnPAnWg#MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_inputGraph 'MulticutInTrees.Utilities.DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode).inputGraph') with a single source and sink and unit capacities for each edge.  
```csharp
public static int MaxFlowUnitCapacities<TGraph,TEdge,TNode>(TGraph inputGraph, TNode source, TNode sink)
    where TGraph : MulticutInTrees.Graphs.AbstractGraph<TEdge, TNode>
    where TEdge : MulticutInTrees.Graphs.Edge<TNode>
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>;
```
#### Type parameters
<a name='MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_TGraph'></a>
`TGraph`  
The type of graph used.
  
<a name='MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_TEdge'></a>
`TEdge`  
The type of edges in the graph.
  
<a name='MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_TNode'></a>
`TNode`  
The type of nodes in the graph.
  
#### Parameters
<a name='MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_inputGraph'></a>
`inputGraph` [TGraph](feWe5aiamV+OVlzdnPAnWg#MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_TGraph 'MulticutInTrees.Utilities.DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode).TGraph')  
The [TGraph](feWe5aiamV+OVlzdnPAnWg#MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_TGraph 'MulticutInTrees.Utilities.DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode).TGraph') in which we want to compute the flow.
  
<a name='MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_source'></a>
`source` [TNode](feWe5aiamV+OVlzdnPAnWg#MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_TNode 'MulticutInTrees.Utilities.DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode).TNode')  
The [TNode](feWe5aiamV+OVlzdnPAnWg#MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_TNode 'MulticutInTrees.Utilities.DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode).TNode') that is the source of the flow.
  
<a name='MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_sink'></a>
`sink` [TNode](feWe5aiamV+OVlzdnPAnWg#MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_TNode 'MulticutInTrees.Utilities.DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode).TNode')  
The [TNode](feWe5aiamV+OVlzdnPAnWg#MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_TNode 'MulticutInTrees.Utilities.DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode).TNode') that is the sink of the flow.
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The maximum flow in [inputGraph](feWe5aiamV+OVlzdnPAnWg#MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_inputGraph 'MulticutInTrees.Utilities.DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode).inputGraph') between [source](feWe5aiamV+OVlzdnPAnWg#MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_source 'MulticutInTrees.Utilities.DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode).source') and [sink](feWe5aiamV+OVlzdnPAnWg#MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_sink 'MulticutInTrees.Utilities.DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode).sink').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [inputGraph](feWe5aiamV+OVlzdnPAnWg#MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_inputGraph 'MulticutInTrees.Utilities.DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode).inputGraph'), [sink](feWe5aiamV+OVlzdnPAnWg#MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_sink 'MulticutInTrees.Utilities.DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode).sink') or [source](feWe5aiamV+OVlzdnPAnWg#MulticutInTrees_Utilities_DinicMaxFlow_MaxFlowUnitCapacities_TGraph_TEdge_TNode_(TGraph_TNode_TNode)_source 'MulticutInTrees.Utilities.DinicMaxFlow.MaxFlowUnitCapacities&lt;TGraph,TEdge,TNode&gt;(TGraph, TNode, TNode).source') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
