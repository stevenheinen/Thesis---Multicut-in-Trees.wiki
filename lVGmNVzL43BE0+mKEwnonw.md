#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;')
## AbstractNode&lt;TNode&gt;.RemoveNeighbour(TNode, Counter, bool) Method
Removes a neighbour from this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  
```csharp
internal virtual void RemoveNeighbour(TNode neighbour, MulticutInTrees.CountedDatastructures.Counter counter, bool directed=false);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__RemoveNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour'></a>
`neighbour` [TNode](t8Z6Al1tuqJHeuK_KT0TBQ#MulticutInTrees_Graphs_AbstractNode_TNode__TNode 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.TNode')  
The [TNode](t8Z6Al1tuqJHeuK_KT0TBQ#MulticutInTrees_Graphs_AbstractNode_TNode__TNode 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.TNode') that should be removed from this neighbours of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').
  
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__RemoveNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter_bool)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') used for this operation.
  
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__RemoveNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter_bool)_directed'></a>
`directed` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to remove only one direction of the connection.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when the parameter [neighbour](lVGmNVzL43BE0+mKEwnonw#MulticutInTrees_Graphs_AbstractNode_TNode__RemoveNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.RemoveNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter, bool).neighbour') or [counter](lVGmNVzL43BE0+mKEwnonw#MulticutInTrees_Graphs_AbstractNode_TNode__RemoveNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter_bool)_counter 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.RemoveNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter, bool).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[NotANeighbourException](XeC4CcS4+8AsvXRkDhbIMA 'MulticutInTrees.Exceptions.NotANeighbourException')  
Thrown when the parameter [neighbour](lVGmNVzL43BE0+mKEwnonw#MulticutInTrees_Graphs_AbstractNode_TNode__RemoveNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.RemoveNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter, bool).neighbour') is not a neighbour of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').
