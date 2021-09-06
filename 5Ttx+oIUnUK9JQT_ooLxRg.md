#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')
## AbstractGraph&lt;TEdge,TNode&gt;.Nodes(Counter) Method
The publically visible collection of nodes in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;'). Nodes cannot be edited directly.  
<br />  
See also: , ,  and .  
```csharp
public MulticutInTrees.CountedDatastructures.CountedEnumerable<TNode> Nodes(MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__Nodes(MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') used for performance measurement.
  
#### Returns
[MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;')[TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')[&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;')  
A [CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;') with all nodes in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [counter](5Ttx+oIUnUK9JQT_ooLxRg#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__Nodes(MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.Nodes(MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
#### See Also
- [AddNode(TNode, Counter)](SSDaLyO2xRC1EXNrXC4fLQ 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.AddNode(TNode, MulticutInTrees.CountedDatastructures.Counter)')
- [MulticutInTrees.Graphs.AbstractGraph&lt;&gt;.AddNodes(System.Collections.Generic.IEnumerable{&lt;&gt;.CountedDatastructures.Counter)](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractGraph-2.AddNodes#MulticutInTrees_Graphs_AbstractGraph_2_AddNodes_System_Collections_Generic_IEnumerable{_1},MulticutInTrees_CountedDatastructures_Counter_ 'MulticutInTrees.Graphs.AbstractGraph`2.AddNodes(System.Collections.Generic.IEnumerable{`1},MulticutInTrees.CountedDatastructures.Counter)')
- [MulticutInTrees.Graphs.AbstractGraph&lt;&gt;.RemoveNode(&lt;&gt;.CountedDatastructures.Counter)](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractGraph-2.RemoveNode#MulticutInTrees_Graphs_AbstractGraph_2_RemoveNode__1,MulticutInTrees_CountedDatastructures_Counter_ 'MulticutInTrees.Graphs.AbstractGraph`2.RemoveNode(`1,MulticutInTrees.CountedDatastructures.Counter)')
- [MulticutInTrees.Graphs.AbstractGraph&lt;&gt;.RemoveNodes(System.Collections.Generic.IEnumerable{&lt;&gt;.CountedDatastructures.Counter)](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractGraph-2.RemoveNodes#MulticutInTrees_Graphs_AbstractGraph_2_RemoveNodes_System_Collections_Generic_IEnumerable{_1},MulticutInTrees_CountedDatastructures_Counter_ 'MulticutInTrees.Graphs.AbstractGraph`2.RemoveNodes(System.Collections.Generic.IEnumerable{`1},MulticutInTrees.CountedDatastructures.Counter)')
