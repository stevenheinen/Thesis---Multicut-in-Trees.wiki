#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;')
## AbstractNode&lt;TNode&gt;.RemoveAllNeighbours(Counter, bool) Method
Removes all neighbours from this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  


<b>NOTE:</b> If this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;') is part of a graph, the graph does not see this new neighbour. Please use [MulticutInTrees.Graphs.AbstractGraph&lt;&gt;.RemoveAllEdgesOfNode(&lt;&gt;.CountedDatastructures.Counter)](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractGraph-2.RemoveAllEdgesOfNode#MulticutInTrees_Graphs_AbstractGraph_2_RemoveAllEdgesOfNode__1,MulticutInTrees_CountedDatastructures_Counter_ 'MulticutInTrees.Graphs.AbstractGraph`2.RemoveAllEdgesOfNode(`1,MulticutInTrees.CountedDatastructures.Counter)') instead.  
```csharp
internal void RemoveAllNeighbours(MulticutInTrees.CountedDatastructures.Counter counter, bool directed=false);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__RemoveAllNeighbours(MulticutInTrees_CountedDatastructures_Counter_bool)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') used for this operation.
  
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__RemoveAllNeighbours(MulticutInTrees_CountedDatastructures_Counter_bool)_directed'></a>
`directed` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to remove only one direction of the connection.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [counter](2UG00Au9jpq1DF27hgFGBg#MulticutInTrees_Graphs_AbstractNode_TNode__RemoveAllNeighbours(MulticutInTrees_CountedDatastructures_Counter_bool)_counter 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.RemoveAllNeighbours(MulticutInTrees.CountedDatastructures.Counter, bool).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
