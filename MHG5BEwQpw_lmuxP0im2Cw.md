#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')
## RootedTreeNode.AddNeighbour(RootedTreeNode, Counter, bool) Method
Adds [neighbour](MHG5BEwQpw_lmuxP0im2Cw#MulticutInTrees_Graphs_RootedTreeNode_AddNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour 'MulticutInTrees.Graphs.RootedTreeNode.AddNeighbour(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter, bool).neighbour') as neighbour to this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode').  
```csharp
internal override void AddNeighbour(MulticutInTrees.Graphs.RootedTreeNode neighbour, MulticutInTrees.CountedDatastructures.Counter counter, bool directed=false);
```
#### Parameters
<a name='MulticutInTrees_Graphs_RootedTreeNode_AddNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour'></a>
`neighbour` [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')  
The [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') to be added as neighbour.
  
<a name='MulticutInTrees_Graphs_RootedTreeNode_AddNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for this operation.
  
<a name='MulticutInTrees_Graphs_RootedTreeNode_AddNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_directed'></a>
`directed` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Unused.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [neighbour](MHG5BEwQpw_lmuxP0im2Cw#MulticutInTrees_Graphs_RootedTreeNode_AddNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour 'MulticutInTrees.Graphs.RootedTreeNode.AddNeighbour(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter, bool).neighbour') or [counter](MHG5BEwQpw_lmuxP0im2Cw#MulticutInTrees_Graphs_RootedTreeNode_AddNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_counter 'MulticutInTrees.Graphs.RootedTreeNode.AddNeighbour(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter, bool).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[AddNeighbourToSelfException](K58f6Sh6Sm7uqKMN_Jn92w 'MulticutInTrees.Exceptions.AddNeighbourToSelfException')  
Thrown when [neighbour](MHG5BEwQpw_lmuxP0im2Cw#MulticutInTrees_Graphs_RootedTreeNode_AddNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour 'MulticutInTrees.Graphs.RootedTreeNode.AddNeighbour(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter, bool).neighbour') is the sa,e [RootedTree](YEn0FuRyBGMX_mvBMfBkWQ 'MulticutInTrees.Graphs.RootedTree') as this node.
[AddParentAsChildException](tVEabbyYR+vrYJKGVgTjjw 'MulticutInTrees.Exceptions.AddParentAsChildException')  
Thrown when parameter [neighbour](MHG5BEwQpw_lmuxP0im2Cw#MulticutInTrees_Graphs_RootedTreeNode_AddNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour 'MulticutInTrees.Graphs.RootedTreeNode.AddNeighbour(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter, bool).neighbour') is the parent of the [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') this method is called from.
[AlreadyANeighbourException](yHvsdEaZ30lrncO1VI7qUg 'MulticutInTrees.Exceptions.AlreadyANeighbourException')  
Thrown when [neighbour](MHG5BEwQpw_lmuxP0im2Cw#MulticutInTrees_Graphs_RootedTreeNode_AddNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour 'MulticutInTrees.Graphs.RootedTreeNode.AddNeighbour(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter, bool).neighbour') is already a neighbour of this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode').
