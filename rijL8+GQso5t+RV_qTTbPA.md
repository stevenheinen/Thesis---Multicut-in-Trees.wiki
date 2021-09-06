#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[GreedyMatching](qHFfUpkAX_eeCXj4Qd2IoA 'MulticutInTrees.Utilities.GreedyMatching')
## GreedyMatching.FindGreedyMaximalMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, Counter) Method
Find a maximal matching in [graph](rijL8+GQso5t+RV_qTTbPA#MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graph 'MulticutInTrees.Utilities.GreedyMatching.FindGreedyMaximalMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).graph') using a greedy approach.  
```csharp
public static System.Collections.Generic.List<(TNode,TNode)> FindGreedyMaximalMatching<TGraph,TEdge,TNode>(TGraph graph, MulticutInTrees.CountedDatastructures.Counter graphCounter)
    where TGraph : MulticutInTrees.Graphs.AbstractGraph<TEdge, TNode>
    where TEdge : MulticutInTrees.Graphs.Edge<TNode>
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>;
```
#### Type parameters
<a name='MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TGraph'></a>
`TGraph`  
The type of graph to find the matching in.
  
<a name='MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TEdge'></a>
`TEdge`  
The type of edges in the graph.
  
<a name='MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TNode'></a>
`TNode`  
The type of nodes in [graph](rijL8+GQso5t+RV_qTTbPA#MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graph 'MulticutInTrees.Utilities.GreedyMatching.FindGreedyMaximalMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).graph').
  
#### Parameters
<a name='MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graph'></a>
`graph` [TGraph](rijL8+GQso5t+RV_qTTbPA#MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TGraph 'MulticutInTrees.Utilities.GreedyMatching.FindGreedyMaximalMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TGraph')  
The [TGraph](rijL8+GQso5t+RV_qTTbPA#MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TGraph 'MulticutInTrees.Utilities.GreedyMatching.FindGreedyMaximalMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TGraph') in which to find the matching.
  
<a name='MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graphCounter'></a>
`graphCounter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to use for performance measurement.
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[TNode](rijL8+GQso5t+RV_qTTbPA#MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TNode 'MulticutInTrees.Utilities.GreedyMatching.FindGreedyMaximalMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TNode')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[TNode](rijL8+GQso5t+RV_qTTbPA#MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TNode 'MulticutInTrees.Utilities.GreedyMatching.FindGreedyMaximalMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TNode')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
A [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[TEdge](rijL8+GQso5t+RV_qTTbPA#MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TEdge 'MulticutInTrees.Utilities.GreedyMatching.FindGreedyMaximalMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TEdge')s that represent the edges in the maximal matching.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [graph](rijL8+GQso5t+RV_qTTbPA#MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graph 'MulticutInTrees.Utilities.GreedyMatching.FindGreedyMaximalMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).graph') or [graphCounter](rijL8+GQso5t+RV_qTTbPA#MulticutInTrees_Utilities_GreedyMatching_FindGreedyMaximalMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graphCounter 'MulticutInTrees.Utilities.GreedyMatching.FindGreedyMaximalMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).graphCounter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
