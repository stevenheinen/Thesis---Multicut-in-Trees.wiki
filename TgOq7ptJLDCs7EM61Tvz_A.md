#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities').[DFS](0WKtN8tfrQA21GgdWdH6Nw 'MulticutInTrees.Utilities.DFS')
## DFS.AreConnected&lt;TNode&gt;(TNode, TNode, Counter, HashSet&lt;TNode&gt;) Method
Checks whether two [TNode](TgOq7ptJLDCs7EM61Tvz_A#MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode 'MulticutInTrees.Utilities.DFS.AreConnected&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).TNode')s are connected to each other.  
```csharp
public static bool AreConnected<TNode>(TNode node1, TNode node2, MulticutInTrees.CountedDatastructures.Counter graphCounter, System.Collections.Generic.HashSet<TNode> seen=null)
    where TNode : MulticutInTrees.Graphs.AbstractNode<TNode>;
```
#### Type parameters
<a name='MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode'></a>
`TNode`  
The type of nodes used.
  
#### Parameters
<a name='MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_node1'></a>
`node1` [TNode](TgOq7ptJLDCs7EM61Tvz_A#MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode 'MulticutInTrees.Utilities.DFS.AreConnected&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).TNode')  
The first [TNode](TgOq7ptJLDCs7EM61Tvz_A#MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode 'MulticutInTrees.Utilities.DFS.AreConnected&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).TNode').
  
<a name='MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_node2'></a>
`node2` [TNode](TgOq7ptJLDCs7EM61Tvz_A#MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode 'MulticutInTrees.Utilities.DFS.AreConnected&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).TNode')  
The second [TNode](TgOq7ptJLDCs7EM61Tvz_A#MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode 'MulticutInTrees.Utilities.DFS.AreConnected&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).TNode').
  
<a name='MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_graphCounter'></a>
`graphCounter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') (for graph operations) that should be used during the DFS.
  
<a name='MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_seen'></a>
`seen` [System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[TNode](TgOq7ptJLDCs7EM61Tvz_A#MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode 'MulticutInTrees.Utilities.DFS.AreConnected&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).TNode')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')  
Optional. Nodes in this [System.Collections.Generic.HashSet&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1') will be skipped during the DFS.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if [node1](TgOq7ptJLDCs7EM61Tvz_A#MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_node1 'MulticutInTrees.Utilities.DFS.AreConnected&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).node1') and [node2](TgOq7ptJLDCs7EM61Tvz_A#MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_node2 'MulticutInTrees.Utilities.DFS.AreConnected&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).node2') are connected, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [node1](TgOq7ptJLDCs7EM61Tvz_A#MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_node1 'MulticutInTrees.Utilities.DFS.AreConnected&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).node1'), [node2](TgOq7ptJLDCs7EM61Tvz_A#MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_node2 'MulticutInTrees.Utilities.DFS.AreConnected&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).node2') or [graphCounter](TgOq7ptJLDCs7EM61Tvz_A#MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_graphCounter 'MulticutInTrees.Utilities.DFS.AreConnected&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).graphCounter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
