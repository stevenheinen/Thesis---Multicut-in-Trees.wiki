#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[Utils](OnLD2n9biR5Tk2788ViGcQ 'MulticutInTrees.Utilities.Utils')
## Utils.CreateRootedTreeFromGraph&lt;TGraph,TEdge,TNode&gt;(TGraph) Method
Create a [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree') from [graph](FA6P9WbbEZ0UxJRBVnouBw#MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_graph 'MulticutInTrees.Utilities.Utils.CreateRootedTreeFromGraph&lt;TGraph,TEdge,TNode&gt;(TGraph).graph').  
```csharp
public static (MulticutInTrees.Graphs.RootedTree,System.Collections.Generic.Dictionary<TNode,MulticutInTrees.Graphs.RootedTreeNode>) CreateRootedTreeFromGraph<TGraph,TEdge,TNode>(TGraph graph)
    where TGraph : MulticutInTrees.Graphs.AbstractGraph<TEdge, TNode>
    where TEdge : MulticutInTrees.Graphs.Edge<TNode>
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>;
```
#### Type parameters
<a name='MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_TGraph'></a>
`TGraph`  
The type of graph to create the rooted tree from.
  
<a name='MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_TEdge'></a>
`TEdge`  
The type of edges in the graph.
  
<a name='MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_TNode'></a>
`TNode`  
The type of nodes in the graph.
  
#### Parameters
<a name='MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_graph'></a>
`graph` [TGraph](FA6P9WbbEZ0UxJRBVnouBw#MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_TGraph 'MulticutInTrees.Utilities.Utils.CreateRootedTreeFromGraph&lt;TGraph,TEdge,TNode&gt;(TGraph).TGraph')  
The [TGraph](FA6P9WbbEZ0UxJRBVnouBw#MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_TGraph 'MulticutInTrees.Utilities.Utils.CreateRootedTreeFromGraph&lt;TGraph,TEdge,TNode&gt;(TGraph).TGraph') to create the [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree') from.
  
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[TNode](FA6P9WbbEZ0UxJRBVnouBw#MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_TNode 'MulticutInTrees.Utilities.Utils.CreateRootedTreeFromGraph&lt;TGraph,TEdge,TNode&gt;(TGraph).TNode')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
A [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree') created from [graph](FA6P9WbbEZ0UxJRBVnouBw#MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_graph 'MulticutInTrees.Utilities.Utils.CreateRootedTreeFromGraph&lt;TGraph,TEdge,TNode&gt;(TGraph).graph'), and a [System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') from the original [TNode](FA6P9WbbEZ0UxJRBVnouBw#MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_TNode 'MulticutInTrees.Utilities.Utils.CreateRootedTreeFromGraph&lt;TGraph,TEdge,TNode&gt;(TGraph).TNode')s in [graph](FA6P9WbbEZ0UxJRBVnouBw#MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_graph 'MulticutInTrees.Utilities.Utils.CreateRootedTreeFromGraph&lt;TGraph,TEdge,TNode&gt;(TGraph).graph') to the newly created [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')s in the tree.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [graph](FA6P9WbbEZ0UxJRBVnouBw#MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_graph 'MulticutInTrees.Utilities.Utils.CreateRootedTreeFromGraph&lt;TGraph,TEdge,TNode&gt;(TGraph).graph') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Thrown when [graph](FA6P9WbbEZ0UxJRBVnouBw#MulticutInTrees_Utilities_Utils_CreateRootedTreeFromGraph_TGraph_TEdge_TNode_(TGraph)_graph 'MulticutInTrees.Utilities.Utils.CreateRootedTreeFromGraph&lt;TGraph,TEdge,TNode&gt;(TGraph).graph') is not a tree.
