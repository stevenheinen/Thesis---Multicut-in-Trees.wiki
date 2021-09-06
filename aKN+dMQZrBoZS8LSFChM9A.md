#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;')
## AbstractNode&lt;TNode&gt;.HasNeighbour(TNode, Counter) Method
Checks whether the parameter [node](aKN+dMQZrBoZS8LSFChM9A#MulticutInTrees_Graphs_AbstractNode_TNode__HasNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.HasNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter).node') is a neighbour of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  
```csharp
public bool HasNeighbour(TNode node, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__HasNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter)_node'></a>
`node` [TNode](t8Z6Al1tuqJHeuK_KT0TBQ#MulticutInTrees_Graphs_AbstractNode_TNode__TNode 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.TNode')  
The [TNode](t8Z6Al1tuqJHeuK_KT0TBQ#MulticutInTrees_Graphs_AbstractNode_TNode__TNode 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.TNode') for which we want to know if it is a neighbour of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').
  
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__HasNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') used for this operation.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if parameter [node](aKN+dMQZrBoZS8LSFChM9A#MulticutInTrees_Graphs_AbstractNode_TNode__HasNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.HasNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter).node') is a neighbour of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;'), [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when the parameter [node](aKN+dMQZrBoZS8LSFChM9A#MulticutInTrees_Graphs_AbstractNode_TNode__HasNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.HasNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter).node') or [counter](aKN+dMQZrBoZS8LSFChM9A#MulticutInTrees_Graphs_AbstractNode_TNode__HasNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.HasNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
