#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[EdmondsMatching](BlEE4v7VL+Hj_51l9uNrXg 'MulticutInTrees.Utilities.EdmondsMatching')
## EdmondsMatching.HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, Counter) Method
Finds whether a matching of size at least [requiredSize](PYB5ZG4q0gUJyQjBY1qMGQ#MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_requiredSize 'MulticutInTrees.Utilities.EdmondsMatching.HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, MulticutInTrees.CountedDatastructures.Counter).requiredSize') exists in [graph](PYB5ZG4q0gUJyQjBY1qMGQ#MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_graph 'MulticutInTrees.Utilities.EdmondsMatching.HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, MulticutInTrees.CountedDatastructures.Counter).graph').  
<br /><b>NOTE:</b> This implementation is not bug-free. It only works on acyclic graphs (and mostly on general graphs, but no guarantees!).  
```csharp
public static bool HasMatchingOfSize<TGraph,TEdge,TNode>(TGraph graph, int requiredSize, MulticutInTrees.CountedDatastructures.Counter graphCounter)
    where TGraph : MulticutInTrees.Graphs.AbstractGraph<TEdge, TNode>
    where TEdge : MulticutInTrees.Graphs.Edge<TNode>
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>;
```
#### Type parameters
<a name='MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_TGraph'></a>
`TGraph`  
The type of graph to find the matching in.
  
<a name='MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_TEdge'></a>
`TEdge`  
The type of edges in the graph.
  
<a name='MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_TNode'></a>
`TNode`  
The type of nodes in [graph](PYB5ZG4q0gUJyQjBY1qMGQ#MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_graph 'MulticutInTrees.Utilities.EdmondsMatching.HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, MulticutInTrees.CountedDatastructures.Counter).graph').
  
#### Parameters
<a name='MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_graph'></a>
`graph` [TGraph](PYB5ZG4q0gUJyQjBY1qMGQ#MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_TGraph 'MulticutInTrees.Utilities.EdmondsMatching.HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, MulticutInTrees.CountedDatastructures.Counter).TGraph')  
The [TGraph](PYB5ZG4q0gUJyQjBY1qMGQ#MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_TGraph 'MulticutInTrees.Utilities.EdmondsMatching.HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, MulticutInTrees.CountedDatastructures.Counter).TGraph') in which to find the matching.
  
<a name='MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_requiredSize'></a>
`requiredSize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The required size of the matching.
  
<a name='MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_graphCounter'></a>
`graphCounter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for performance measurement.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if a matching of size [requiredSize](PYB5ZG4q0gUJyQjBY1qMGQ#MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_requiredSize 'MulticutInTrees.Utilities.EdmondsMatching.HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, MulticutInTrees.CountedDatastructures.Counter).requiredSize') exists in [graph](PYB5ZG4q0gUJyQjBY1qMGQ#MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_graph 'MulticutInTrees.Utilities.EdmondsMatching.HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, MulticutInTrees.CountedDatastructures.Counter).graph'), [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [graph](PYB5ZG4q0gUJyQjBY1qMGQ#MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_graph 'MulticutInTrees.Utilities.EdmondsMatching.HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, MulticutInTrees.CountedDatastructures.Counter).graph') or [graphCounter](PYB5ZG4q0gUJyQjBY1qMGQ#MulticutInTrees_Utilities_EdmondsMatching_HasMatchingOfSize_TGraph_TEdge_TNode_(TGraph_int_MulticutInTrees_CountedDatastructures_Counter)_graphCounter 'MulticutInTrees.Utilities.EdmondsMatching.HasMatchingOfSize&lt;TGraph,TEdge,TNode&gt;(TGraph, int, MulticutInTrees.CountedDatastructures.Counter).graphCounter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
