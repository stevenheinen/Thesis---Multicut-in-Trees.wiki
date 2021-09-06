#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[DFS](0WKtN8tfrQA21GgdWdH6Nw 'MulticutInTrees.Utilities.DFS')
## DFS.FindConnectedComponent&lt;TNode&gt;(TNode, Counter, HashSet&lt;TNode&gt;) Method
Find all nodes that are connected to the given startnode.  
```csharp
public static System.Collections.Generic.List<TNode> FindConnectedComponent<TNode>(TNode startNode, MulticutInTrees.CountedDatastructures.Counter graphCounter, System.Collections.Generic.HashSet<TNode> seen=null)
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>;
```
#### Type parameters
<a name='MulticutInTrees_Utilities_DFS_FindConnectedComponent_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode'></a>
`TNode`  
The type of nodes used.
  
#### Parameters
<a name='MulticutInTrees_Utilities_DFS_FindConnectedComponent_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_startNode'></a>
`startNode` [TNode](v37aJtPJrmhAqGPMXJzJxA#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).TNode')  
The node to start with.
  
<a name='MulticutInTrees_Utilities_DFS_FindConnectedComponent_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_graphCounter'></a>
`graphCounter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') (for graph operations) that should be used during the DFS.
  
<a name='MulticutInTrees_Utilities_DFS_FindConnectedComponent_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_seen'></a>
`seen` [System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[TNode](v37aJtPJrmhAqGPMXJzJxA#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).TNode')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')  
Optional. Nodes in this [System.Collections.Generic.HashSet&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1') will be skipped during the DFS.
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[TNode](v37aJtPJrmhAqGPMXJzJxA#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).TNode')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
A [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') with all [TNode](v37aJtPJrmhAqGPMXJzJxA#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).TNode')s that are connected to [startNode](v37aJtPJrmhAqGPMXJzJxA#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_startNode 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).startNode').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [startNode](v37aJtPJrmhAqGPMXJzJxA#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_startNode 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).startNode') or [graphCounter](v37aJtPJrmhAqGPMXJzJxA#MulticutInTrees_Utilities_DFS_FindConnectedComponent_TNode_(TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_graphCounter 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).graphCounter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
