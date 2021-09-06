#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs')
## RootedTree Class
Implementation of a rooted tree.  
```csharp
public class RootedTree : MulticutInTrees.Graphs.AbstractGraph<MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.RootedTreeNode>, MulticutInTrees.Graphs.RootedTreeNode>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MulticutInTrees.Graphs.AbstractGraph&lt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[,](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')[RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')[&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') &#129106; RootedTree  
### Constructors

***
[RootedTree()](xHhIubfEud1C6xRLnmAB5Q 'MulticutInTrees.Graphs.RootedTree.RootedTree()')

Constructor for a [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree').  
### Properties

***
[Root](_UkgLQqOYHmv7UoRzuHM3w 'MulticutInTrees.Graphs.RootedTree.Root')

The root of this [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree').  
### Methods

***
[AddChildrenToParent(RootedTreeNode, Counter)](EcSOpTwADQJ_PFONKyAn5A 'MulticutInTrees.Graphs.RootedTree.AddChildrenToParent(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter)')

Adds the children of [node](EcSOpTwADQJ_PFONKyAn5A#MulticutInTrees_Graphs_RootedTree_AddChildrenToParent(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.RootedTree.AddChildrenToParent(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).node') as children to the parent of [node](EcSOpTwADQJ_PFONKyAn5A#MulticutInTrees_Graphs_RootedTree_AddChildrenToParent(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.RootedTree.AddChildrenToParent(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).node').  

***
[FindRoot(Counter)](mCjT5o+4L_pas9sD6tkxYw 'MulticutInTrees.Graphs.RootedTree.FindRoot(MulticutInTrees.CountedDatastructures.Counter)')

Get the root with information from [Nodes(Counter)](5Ttx+oIUnUK9JQT_ooLxRg 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.Nodes(MulticutInTrees.CountedDatastructures.Counter)').  

***
[GetRoot(Counter)](hrLV0fKh6GXnqJQ_1RZanw 'MulticutInTrees.Graphs.RootedTree.GetRoot(MulticutInTrees.CountedDatastructures.Counter)')

Returns the root of this [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree').  

***
[Height(Counter)](II6iv+PrM_oPx6Na9l10gw 'MulticutInTrees.Graphs.RootedTree.Height(MulticutInTrees.CountedDatastructures.Counter)')

The height of this [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree'). Equal to the height of the subtree of the [Root](_UkgLQqOYHmv7UoRzuHM3w 'MulticutInTrees.Graphs.RootedTree.Root') of this [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree').  

***
[IsValid()](kqN9O4VX599cifdlXZCCYA 'MulticutInTrees.Graphs.RootedTree.IsValid()')

Checks if this [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree') is valid: it has exactly 1 root, is acyclic, and is connected.  

***
[RemoveEdge(Edge&lt;RootedTreeNode&gt;, Counter)](iQYePnLqI1HS5WRiQvA3tQ 'MulticutInTrees.Graphs.RootedTree.RemoveEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.RootedTreeNode&gt;, MulticutInTrees.CountedDatastructures.Counter)')

DO NOT USE THIS METHOD!!! Method to remove an edge from this [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree').  

***
[RemoveNode(RootedTreeNode, Counter)](GFHUem_m8M18V5_kUj5Qkg 'MulticutInTrees.Graphs.RootedTree.RemoveNode(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter)')

Add all children of [node](GFHUem_m8M18V5_kUj5Qkg#MulticutInTrees_Graphs_RootedTree_RemoveNode(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.RootedTree.RemoveNode(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).node') to its parent, and then deletes [node](GFHUem_m8M18V5_kUj5Qkg#MulticutInTrees_Graphs_RootedTree_RemoveNode(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.RootedTree.RemoveNode(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).node') from this [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree').  

***
[SetRoot(RootedTreeNode, Counter)](8BOXGhydEbofwONIMlj_IQ 'MulticutInTrees.Graphs.RootedTree.SetRoot(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter)')

Sets the root of this [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree') to [newRoot](8BOXGhydEbofwONIMlj_IQ#MulticutInTrees_Graphs_RootedTree_SetRoot(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_newRoot 'MulticutInTrees.Graphs.RootedTree.SetRoot(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).newRoot').  

***
[ToString()](qhF5YHeuV1NtVMb+BekcfA 'MulticutInTrees.Graphs.RootedTree.ToString()')

Creates a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') representation of this [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree').  
Looks like "RootedTree with n nodes, m edges and height h", where "n", "m" and "h" are numbers.  
