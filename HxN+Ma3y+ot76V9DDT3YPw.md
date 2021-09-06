#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[DFS](0WKtN8tfrQA21GgdWdH6Nw 'MulticutInTrees.Utilities.DFS')
## DFS.IsAcyclic&lt;TGraph,TEdge,TNode&gt;(TGraph, Counter) Method
Checks if a given graph of type [TGraph](HxN+Ma3y+ot76V9DDT3YPw#MulticutInTrees_Utilities_DFS_IsAcyclic_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TGraph 'MulticutInTrees.Utilities.DFS.IsAcyclic&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TGraph') is acyclic.  
```csharp
public static bool IsAcyclic<TGraph,TEdge,TNode>(TGraph inputGraph, MulticutInTrees.CountedDatastructures.Counter graphCounter)
    where TGraph : MulticutInTrees.Graphs.AbstractGraph<TEdge, TNode>
    where TEdge : MulticutInTrees.Graphs.Edge<TNode>
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>;
```
#### Type parameters
<a name='MulticutInTrees_Utilities_DFS_IsAcyclic_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TGraph'></a>
`TGraph`  
The type of graph.
  
<a name='MulticutInTrees_Utilities_DFS_IsAcyclic_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TEdge'></a>
`TEdge`  
The type of edges in the graph.
  
<a name='MulticutInTrees_Utilities_DFS_IsAcyclic_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TNode'></a>
`TNode`  
The type of nodes in the graph.
  
#### Parameters
<a name='MulticutInTrees_Utilities_DFS_IsAcyclic_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_inputGraph'></a>
`inputGraph` [TGraph](HxN+Ma3y+ot76V9DDT3YPw#MulticutInTrees_Utilities_DFS_IsAcyclic_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TGraph 'MulticutInTrees.Utilities.DFS.IsAcyclic&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TGraph')  
The [TGraph](HxN+Ma3y+ot76V9DDT3YPw#MulticutInTrees_Utilities_DFS_IsAcyclic_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TGraph 'MulticutInTrees.Utilities.DFS.IsAcyclic&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TGraph') for which we want to know if it is acyclic.
  
<a name='MulticutInTrees_Utilities_DFS_IsAcyclic_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graphCounter'></a>
`graphCounter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') (for graph operations) that should be used during the DFS.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if [inputGraph](HxN+Ma3y+ot76V9DDT3YPw#MulticutInTrees_Utilities_DFS_IsAcyclic_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_inputGraph 'MulticutInTrees.Utilities.DFS.IsAcyclic&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).inputGraph') is acyclic, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if it is cyclic.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [inputGraph](HxN+Ma3y+ot76V9DDT3YPw#MulticutInTrees_Utilities_DFS_IsAcyclic_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_inputGraph 'MulticutInTrees.Utilities.DFS.IsAcyclic&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).inputGraph') or [graphCounter](HxN+Ma3y+ot76V9DDT3YPw#MulticutInTrees_Utilities_DFS_IsAcyclic_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_graphCounter 'MulticutInTrees.Utilities.DFS.IsAcyclic&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).graphCounter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
