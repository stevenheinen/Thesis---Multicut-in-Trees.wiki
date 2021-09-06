#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree')
## RootedTree.AddChildrenToParent(RootedTreeNode, Counter) Method
Adds the children of [node](EcSOpTwADQJ_PFONKyAn5A#MulticutInTrees_Graphs_RootedTree_AddChildrenToParent(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.RootedTree.AddChildrenToParent(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).node') as children to the parent of [node](EcSOpTwADQJ_PFONKyAn5A#MulticutInTrees_Graphs_RootedTree_AddChildrenToParent(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.RootedTree.AddChildrenToParent(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).node').  
```csharp
protected void AddChildrenToParent(MulticutInTrees.Graphs.RootedTreeNode node, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_Graphs_RootedTree_AddChildrenToParent(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node'></a>
`node` [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')  
The [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') whose children we want to connect to its parent.
  
<a name='MulticutInTrees_Graphs_RootedTree_AddChildrenToParent(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for this operation.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [node](EcSOpTwADQJ_PFONKyAn5A#MulticutInTrees_Graphs_RootedTree_AddChildrenToParent(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.RootedTree.AddChildrenToParent(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).node') or [counter](EcSOpTwADQJ_PFONKyAn5A#MulticutInTrees_Graphs_RootedTree_AddChildrenToParent(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.Graphs.RootedTree.AddChildrenToParent(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[MultipleRootsException](uA4_qducZXqN2c2gQxvpHA 'MulticutInTrees.Exceptions.MultipleRootsException')  
Thrown when [node](EcSOpTwADQJ_PFONKyAn5A#MulticutInTrees_Graphs_RootedTree_AddChildrenToParent(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.RootedTree.AddChildrenToParent(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter).node') is the root of this [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree').
