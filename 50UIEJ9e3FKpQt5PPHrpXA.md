#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;')
## AbstractNode&lt;TNode&gt;.RemoveNeighbours(IEnumerable&lt;TNode&gt;, Counter, bool) Method
Removes multiple neighbours from this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;'). Uses [RemoveNeighbour(TNode, Counter, bool)](lVGmNVzL43BE0+mKEwnonw 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.RemoveNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter, bool)') internally to remove each neighbour individually.  
```csharp
internal void RemoveNeighbours(System.Collections.Generic.IEnumerable<TNode> neighbours, MulticutInTrees.CountedDatastructures.Counter counter, bool directed=false);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__RemoveNeighbours(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter_bool)_neighbours'></a>
`neighbours` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[TNode](t8Z6Al1tuqJHeuK_KT0TBQ#MulticutInTrees_Graphs_AbstractNode_TNode__TNode 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.TNode')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') with neighbours to be removed.
  
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__RemoveNeighbours(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter_bool)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') used for this operation.
  
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__RemoveNeighbours(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter_bool)_directed'></a>
`directed` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to remove only one direction of the connection.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [neighbours](50UIEJ9e3FKpQt5PPHrpXA#MulticutInTrees_Graphs_AbstractNode_TNode__RemoveNeighbours(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter_bool)_neighbours 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.RemoveNeighbours(System.Collections.Generic.IEnumerable&lt;TNode&gt;, MulticutInTrees.CountedDatastructures.Counter, bool).neighbours') or [counter](50UIEJ9e3FKpQt5PPHrpXA#MulticutInTrees_Graphs_AbstractNode_TNode__RemoveNeighbours(System_Collections_Generic_IEnumerable_TNode__MulticutInTrees_CountedDatastructures_Counter_bool)_counter 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.RemoveNeighbours(System.Collections.Generic.IEnumerable&lt;TNode&gt;, MulticutInTrees.CountedDatastructures.Counter, bool).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
