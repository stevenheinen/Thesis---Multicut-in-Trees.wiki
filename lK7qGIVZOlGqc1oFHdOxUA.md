#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')
## AbstractGraph&lt;TEdge,TNode&gt;.GetNeighbouringEdges(TNode, Counter) Method
Returns an [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') of [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge')s that are connected to [node](lK7qGIVZOlGqc1oFHdOxUA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetNeighbouringEdges(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetNeighbouringEdges(TNode, MulticutInTrees.CountedDatastructures.Counter).node').  
```csharp
public virtual System.Collections.Generic.IEnumerable<TEdge> GetNeighbouringEdges(TNode node, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetNeighbouringEdges(TNode_MulticutInTrees_CountedDatastructures_Counter)_node'></a>
`node` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode') for which we want to get its connected edges.
  
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetNeighbouringEdges(TNode_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') used for performance measurement.
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') of [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge')s that are connected to [node](lK7qGIVZOlGqc1oFHdOxUA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetNeighbouringEdges(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetNeighbouringEdges(TNode, MulticutInTrees.CountedDatastructures.Counter).node').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [node](lK7qGIVZOlGqc1oFHdOxUA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetNeighbouringEdges(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetNeighbouringEdges(TNode, MulticutInTrees.CountedDatastructures.Counter).node') or [counter](lK7qGIVZOlGqc1oFHdOxUA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetNeighbouringEdges(TNode_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetNeighbouringEdges(TNode, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[NotInGraphException](4T83sH6GHFBrF7I61xGrBA 'MulticutInTrees.Exceptions.NotInGraphException')  
Thrown when [node](lK7qGIVZOlGqc1oFHdOxUA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__GetNeighbouringEdges(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.GetNeighbouringEdges(TNode, MulticutInTrees.CountedDatastructures.Counter).node') is not part of this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').
