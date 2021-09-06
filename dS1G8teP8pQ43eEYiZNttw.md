#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')
## RootedTreeNode.RemoveNeighbour(RootedTreeNode, Counter, bool) Method
Remove a [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') from the neighbours of this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode').  
```csharp
internal override void RemoveNeighbour(MulticutInTrees.Graphs.RootedTreeNode neighbour, MulticutInTrees.CountedDatastructures.Counter counter, bool directed=false);
```
#### Parameters
<a name='MulticutInTrees_Graphs_RootedTreeNode_RemoveNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour'></a>
`neighbour` [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')  
The neighbour to be removed.
  
<a name='MulticutInTrees_Graphs_RootedTreeNode_RemoveNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for this operation.
  
<a name='MulticutInTrees_Graphs_RootedTreeNode_RemoveNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_directed'></a>
`directed` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Unused.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [neighbour](dS1G8teP8pQ43eEYiZNttw#MulticutInTrees_Graphs_RootedTreeNode_RemoveNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour 'MulticutInTrees.Graphs.RootedTreeNode.RemoveNeighbour(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter, bool).neighbour') or [counter](dS1G8teP8pQ43eEYiZNttw#MulticutInTrees_Graphs_RootedTreeNode_RemoveNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_counter 'MulticutInTrees.Graphs.RootedTreeNode.RemoveNeighbour(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter, bool).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[NotANeighbourException](XeC4CcS4+8AsvXRkDhbIMA 'MulticutInTrees.Exceptions.NotANeighbourException')  
Thrown when [neighbour](dS1G8teP8pQ43eEYiZNttw#MulticutInTrees_Graphs_RootedTreeNode_RemoveNeighbour(MulticutInTrees_Graphs_RootedTreeNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour 'MulticutInTrees.Graphs.RootedTreeNode.RemoveNeighbour(MulticutInTrees.Graphs.RootedTreeNode, MulticutInTrees.CountedDatastructures.Counter, bool).neighbour') is not a neighbour of this [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode').
