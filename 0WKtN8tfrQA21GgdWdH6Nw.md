#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Utilities](cGBQAArElxQIFl2voZzO0A 'MulticutInTrees.Utilities')
## DFS Class
Class for Depth First Search  
```csharp
public static class DFS
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; DFS  
### Methods

***
[AreConnected&lt;TNode&gt;(TNode, TNode, Counter, HashSet&lt;TNode&gt;)](TgOq7ptJLDCs7EM61Tvz_A 'MulticutInTrees.Utilities.DFS.AreConnected&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;)')

Checks whether two [TNode](TgOq7ptJLDCs7EM61Tvz_A#MulticutInTrees_Utilities_DFS_AreConnected_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode 'MulticutInTrees.Utilities.DFS.AreConnected&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).TNode')s are connected to each other.  

***
[DetermineCaterpillarComponents&lt;TNode&gt;(IEnumerable&lt;TNode&gt;, Counter)](9ODqODIK5mYZ_WsTqg8L8w 'MulticutInTrees.Utilities.DFS.DetermineCaterpillarComponents&lt;TNode&gt;(System.Collections.Generic.IEnumerable&lt;TNode&gt;, MulticutInTrees.CountedDatastructures.Counter)')

Computes the different caterpillar components in a set of nodes.  

***
[FindAllConnectedComponents&lt;TNode&gt;(IEnumerable&lt;TNode&gt;, Counter, HashSet&lt;TNode&gt;)](HJldt5xMyAyywPQrqqCpGQ 'MulticutInTrees.Utilities.DFS.FindAllConnectedComponents&lt;TNode&gt;(System.Collections.Generic.IEnumerable&lt;TNode&gt;, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;)')

Find all connected components for an [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') of [TNode](HJldt5xMyAyywPQrqqCpGQ#MulticutInTrees_Utilities_DFS_FindAllConnectedComponents_TNode_(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode 'MulticutInTrees.Utilities.DFS.FindAllConnectedComponents&lt;TNode&gt;(System.Collections.Generic.IEnumerable&lt;TNode&gt;, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).TNode')s.  

***
[FindConnectedComponent&lt;TEdge,TNode&gt;(TNode, Counter, HashSet&lt;TEdge&gt;)](cmJsIVBO78LmTTuXC5tM0w 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TEdge,TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TEdge&gt;)')

Find all nodes that are connected to the given startnode.  

***
[FindConnectedComponent&lt;TNode&gt;(TNode, Counter, HashSet&lt;TNode&gt;)](v37aJtPJrmhAqGPMXJzJxA 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TNode&gt;(TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;)')

Find all nodes that are connected to the given startnode.  

***
[FindConnectedComponent&lt;TNode&gt;(TNode, TNode, Counter, HashSet&lt;TNode&gt;, bool, bool)](McnSxLUMApT_KWfCKhf5sA 'MulticutInTrees.Utilities.DFS.FindConnectedComponent&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;, bool, bool)')

Find all nodes that are connected to the given startnode.  

***
[FindPathBetween&lt;TNode&gt;(TNode, TNode, Counter, HashSet&lt;TNode&gt;)](yeLV740In6ZIhgDLZpOr3Q 'MulticutInTrees.Utilities.DFS.FindPathBetween&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;)')

Finds all [TNode](yeLV740In6ZIhgDLZpOr3Q#MulticutInTrees_Utilities_DFS_FindPathBetween_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_TNode 'MulticutInTrees.Utilities.DFS.FindPathBetween&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).TNode')s on the path from [node1](yeLV740In6ZIhgDLZpOr3Q#MulticutInTrees_Utilities_DFS_FindPathBetween_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_node1 'MulticutInTrees.Utilities.DFS.FindPathBetween&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).node1') to [node2](yeLV740In6ZIhgDLZpOr3Q#MulticutInTrees_Utilities_DFS_FindPathBetween_TNode_(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter_System_Collections_Generic_HashSet_TNode_)_node2 'MulticutInTrees.Utilities.DFS.FindPathBetween&lt;TNode&gt;(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter, System.Collections.Generic.HashSet&lt;TNode&gt;).node2').  

***
[IsAcyclic&lt;TGraph,TEdge,TNode&gt;(TGraph, Counter)](HxN+Ma3y+ot76V9DDT3YPw 'MulticutInTrees.Utilities.DFS.IsAcyclic&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter)')

Checks if a given graph of type [TGraph](HxN+Ma3y+ot76V9DDT3YPw#MulticutInTrees_Utilities_DFS_IsAcyclic_TGraph_TEdge_TNode_(TGraph_MulticutInTrees_CountedDatastructures_Counter)_TGraph 'MulticutInTrees.Utilities.DFS.IsAcyclic&lt;TGraph,TEdge,TNode&gt;(TGraph, MulticutInTrees.CountedDatastructures.Counter).TGraph') is acyclic.  
