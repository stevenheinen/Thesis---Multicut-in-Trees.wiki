#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[EdmondsMatching](BlEE4v7VL+Hj_51l9uNrXg 'MulticutInTrees.Utilities.EdmondsMatching')
## EdmondsMatching.FindMaximumMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, Counter) Method
Finds a maximum matching in [graph](qFq+TAeqQn+olxyHVfh8Wg#MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graph 'MulticutInTrees.Utilities.EdmondsMatching.FindMaximumMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).graph').  
<br /><b>NOTE:</b> This implementation is not bug-free. It only works on acyclic graphs (and mostly on general graphs, but no guarantees!).  
```csharp
public static System.Collections.Generic.List<(TNode,TNode)> FindMaximumMatching<TGraph,TEdge,TNode>(TGraph graph, MulticutInTrees.CountedDatastructures.Counter graphCounter)
    where TGraph : MulticutInTrees.Graphs.AbstractGraph<TEdge, TNode>
    where TEdge : MulticutInTrees.Graphs.Edge<TNode>
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>;
```
#### Type parameters
<a name='MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TGraph'></a>
`TGraph`  
The type of graph to find the matching in.
  
<a name='MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TEdge'></a>
`TEdge`  
The type of edges in the graph.
  
<a name='MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TNode'></a>
`TNode`  
The type of nodes in [graph](qFq+TAeqQn+olxyHVfh8Wg#MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graph 'MulticutInTrees.Utilities.EdmondsMatching.FindMaximumMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).graph').
  
#### Parameters
<a name='MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graph'></a>
`graph` [TGraph](qFq+TAeqQn+olxyHVfh8Wg#MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TGraph 'MulticutInTrees.Utilities.EdmondsMatching.FindMaximumMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TGraph')  
The [TGraph](qFq+TAeqQn+olxyHVfh8Wg#MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TGraph 'MulticutInTrees.Utilities.EdmondsMatching.FindMaximumMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TGraph') in which to find the matching.
  
<a name='MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graphCounter'></a>
`graphCounter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for performance measurement.
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[TNode](qFq+TAeqQn+olxyHVfh8Wg#MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TNode 'MulticutInTrees.Utilities.EdmondsMatching.FindMaximumMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TNode')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[TNode](qFq+TAeqQn+olxyHVfh8Wg#MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TNode 'MulticutInTrees.Utilities.EdmondsMatching.FindMaximumMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TNode')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
A [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') of tuples of two [TNode](qFq+TAeqQn+olxyHVfh8Wg#MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TNode 'MulticutInTrees.Utilities.EdmondsMatching.FindMaximumMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TNode')s that represent the edges in the maximum matching.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [graph](qFq+TAeqQn+olxyHVfh8Wg#MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graph 'MulticutInTrees.Utilities.EdmondsMatching.FindMaximumMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).graph') or [graphCounter](qFq+TAeqQn+olxyHVfh8Wg#MulticutInTrees_Utilities_EdmondsMatching_FindMaximumMatching_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graphCounter 'MulticutInTrees.Utilities.EdmondsMatching.FindMaximumMatching&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).graphCounter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
