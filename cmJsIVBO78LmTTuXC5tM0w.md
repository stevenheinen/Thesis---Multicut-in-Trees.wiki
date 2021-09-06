#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[DFS](0WKtN8tfrQA21GgdWdH6Nw 'MulticutInTrees.Utilities.DFS')
## DFS.FindConnectedComponent&lt;TEdge,TNode&gt;(TNode, Counter, HashSet&lt;TEdge&gt;) Method
Find all nodes that are connected to the given startnode.  
```csharp
public static System.Collections.Generic.List<TNode> FindConnectedComponent<TEdge,TNode>(TNode startNode, MulticutInTrees.CountedDatastructures.Counter graphCounter, System.Collections.Generic.HashSet<TEdge> seen=null)
    where TEdge : MulticutInTrees.Graphs.Edge<TNode>
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>;
```
#### Type parameters
<a name='MulticutInTrees_Utilities_DFS_FindConnectedComponent_TEdge_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TEdge_)_TEdge'></a>
`TEdge`  
The type of edges used.
  
<a name='MulticutInTrees_Utilities_DFS_FindConnectedComponent_TEdge_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TEdge_)_TNode'></a>
`TNode`  
The type of nodes used.
  
#### Parameters
<a name='MulticutInTrees_Utilities_DFS_FindConnectedComponent_TEdge_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TEdge_)_startNode'></a>
`startNode` [TNode](cmJsIVBO78LmTTuXC5tM0w#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TEdge_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TEdge_)_TNode 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TEdge,TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TEdge&gt;).TNode')  
The node to start with.
  
<a name='MulticutInTrees_Utilities_DFS_FindConnectedComponent_TEdge_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TEdge_)_graphCounter'></a>
`graphCounter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') (for graph operations) that should be used during the DFS.
  
<a name='MulticutInTrees_Utilities_DFS_FindConnectedComponent_TEdge_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TEdge_)_seen'></a>
`seen` [System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[TEdge](cmJsIVBO78LmTTuXC5tM0w#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TEdge_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TEdge_)_TEdge 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TEdge,TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TEdge&gt;).TEdge')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')  
Optional. Nodes in this [System.Collections.Generic.HashSet&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1') will be skipped during the DFS.
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[TNode](cmJsIVBO78LmTTuXC5tM0w#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TEdge_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TEdge_)_TNode 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TEdge,TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TEdge&gt;).TNode')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
A [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') with all [TNode](cmJsIVBO78LmTTuXC5tM0w#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TEdge_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TEdge_)_TNode 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TEdge,TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TEdge&gt;).TNode')s that are connected to [startNode](cmJsIVBO78LmTTuXC5tM0w#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TEdge_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TEdge_)_startNode 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TEdge,TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TEdge&gt;).startNode').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [startNode](cmJsIVBO78LmTTuXC5tM0w#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TEdge_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TEdge_)_startNode 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TEdge,TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TEdge&gt;).startNode') or [graphCounter](cmJsIVBO78LmTTuXC5tM0w#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TEdge_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TEdge_)_graphCounter 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TEdge,TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TEdge&gt;).graphCounter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
