#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[BFS](pDA1Yh9GZNY29l1JV2MsJg 'MulticutInTrees.Utilities.BFS')
## BFS.AllPairsShortestPathTree&lt;TGraph,TEdge,TNode&gt;(TGraph, Counter) Method
Computes all pairs shortest paths in a tree.  
```csharp
public static System.Collections.Concurrent.ConcurrentDictionary<(TNode,TNode),int> AllPairsShortestPathTree<TGraph,TEdge,TNode>(TGraph tree, MulticutInTrees.CountedDatastructures.Counter treeCounter)
    where TGraph : MulticutInTrees.Graphs.AbstractGraph<TEdge, TNode>
    where TEdge : MulticutInTrees.Graphs.Edge<TNode>
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>;
```
#### Type parameters
<a name='MulticutInTrees_Utilities_BFS_AllPairsShortestPathTree_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TGraph'></a>
`TGraph`  
The type of graph.
  
<a name='MulticutInTrees_Utilities_BFS_AllPairsShortestPathTree_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TEdge'></a>
`TEdge`  
The type of edges in the graph.
  
<a name='MulticutInTrees_Utilities_BFS_AllPairsShortestPathTree_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TNode'></a>
`TNode`  
The type of nodes in the tree.
  
#### Parameters
<a name='MulticutInTrees_Utilities_BFS_AllPairsShortestPathTree_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_tree'></a>
`tree` [TGraph](vQJFtgDZqhYfH0TWf5nO8Q#MulticutInTrees_Utilities_BFS_AllPairsShortestPathTree_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TGraph 'MulticutInTrees.Utilities.BFS.AllPairsShortestPathTree&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TGraph')  
The [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') for which we want to compute the all pairs shortest paths. Should be a tree.
  
<a name='MulticutInTrees_Utilities_BFS_AllPairsShortestPathTree_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_treeCounter'></a>
`treeCounter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') for the tree operations.
  
#### Returns
[System.Collections.Concurrent.ConcurrentDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Concurrent.ConcurrentDictionary-2 'System.Collections.Concurrent.ConcurrentDictionary`2')[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[TNode](vQJFtgDZqhYfH0TWf5nO8Q#MulticutInTrees_Utilities_BFS_AllPairsShortestPathTree_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TNode 'MulticutInTrees.Utilities.BFS.AllPairsShortestPathTree&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TNode')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[TNode](vQJFtgDZqhYfH0TWf5nO8Q#MulticutInTrees_Utilities_BFS_AllPairsShortestPathTree_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TNode 'MulticutInTrees.Utilities.BFS.AllPairsShortestPathTree&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TNode')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Concurrent.ConcurrentDictionary-2 'System.Collections.Concurrent.ConcurrentDictionary`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Concurrent.ConcurrentDictionary-2 'System.Collections.Concurrent.ConcurrentDictionary`2')  
A [System.Collections.Concurrent.ConcurrentDictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Concurrent.ConcurrentDictionary-2 'System.Collections.Concurrent.ConcurrentDictionary`2') with a tuple of [TNode](vQJFtgDZqhYfH0TWf5nO8Q#MulticutInTrees_Utilities_BFS_AllPairsShortestPathTree_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TNode 'MulticutInTrees.Utilities.BFS.AllPairsShortestPathTree&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TNode')s as key and as value the length of the path between those two [TNode](vQJFtgDZqhYfH0TWf5nO8Q#MulticutInTrees_Utilities_BFS_AllPairsShortestPathTree_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TNode 'MulticutInTrees.Utilities.BFS.AllPairsShortestPathTree&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TNode')s.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [tree](vQJFtgDZqhYfH0TWf5nO8Q#MulticutInTrees_Utilities_BFS_AllPairsShortestPathTree_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_tree 'MulticutInTrees.Utilities.BFS.AllPairsShortestPathTree&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).tree') or [treeCounter](vQJFtgDZqhYfH0TWf5nO8Q#MulticutInTrees_Utilities_BFS_AllPairsShortestPathTree_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_treeCounter 'MulticutInTrees.Utilities.BFS.AllPairsShortestPathTree&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).treeCounter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/System.NotSupportedException 'System.NotSupportedException')  
Thrown when [tree](vQJFtgDZqhYfH0TWf5nO8Q#MulticutInTrees_Utilities_BFS_AllPairsShortestPathTree_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_tree 'MulticutInTrees.Utilities.BFS.AllPairsShortestPathTree&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).tree') is not a tree.
