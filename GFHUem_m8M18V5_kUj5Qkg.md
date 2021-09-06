#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree')
## RootedTree.RemoveNode(RootedTreeNode, Counter) Method
Add all children of [node](GFHUem_m8M18V5_kUj5Qkg#MulticutInTrees_Graphs_RootedTree_RemoveNode(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.RootedTree.RemoveNode(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).node') to its parent, and then deletes [node](GFHUem_m8M18V5_kUj5Qkg#MulticutInTrees_Graphs_RootedTree_RemoveNode(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.RootedTree.RemoveNode(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).node') from this [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree').  
```csharp
public override void RemoveNode(MulticutInTrees.Graphs.RootedTreeNode node, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_Graphs_RootedTree_RemoveNode(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node'></a>
`node` [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')  
The [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') to be removed.
  
<a name='MulticutInTrees_Graphs_RootedTree_RemoveNode(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for this operation.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [node](GFHUem_m8M18V5_kUj5Qkg#MulticutInTrees_Graphs_RootedTree_RemoveNode(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.RootedTree.RemoveNode(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).node') or [counter](GFHUem_m8M18V5_kUj5Qkg#MulticutInTrees_Graphs_RootedTree_RemoveNode(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.Graphs.RootedTree.RemoveNode(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
Thrown when we try to delete a node from an invalid [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree').
[NotInGraphException](4T83sH6GHFBrF7I61xGrBA 'MulticutInTrees.Exceptions.NotInGraphException')  
Thrown when [node](GFHUem_m8M18V5_kUj5Qkg#MulticutInTrees_Graphs_RootedTree_RemoveNode(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.RootedTree.RemoveNode(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).node') is not part of this [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree').
