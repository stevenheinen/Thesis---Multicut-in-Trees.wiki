#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')
## AbstractGraph&lt;TEdge,TNode&gt;.Edges(Counter) Method
The publically visible collection of edges in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;'). Edges cannot be edited directly.  
<br />  
See also: , , ,  and .  
```csharp
public MulticutInTrees.CountedDatastructures.CountedEnumerable<TEdge> Edges(MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__Edges(MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') used for performance measurement.
  
#### Returns
[MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;')[TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge')[&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;')  
A [CountedEnumerable&lt;T&gt;](_MC45ZAEDjFaBQfPmR_07w 'MulticutInTrees.CountedDatastructures.CountedEnumerable&lt;T&gt;') with all edges in this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [counter](gukbC653dmBH0bTreOA6Og#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__Edges(MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.Edges(MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
#### See Also
- [MulticutInTrees.Graphs.AbstractGraph&lt;&gt;.AddEdge(&lt;&gt;.CountedDatastructures.Counter)](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractGraph-2.AddEdge#MulticutInTrees_Graphs_AbstractGraph_2_AddEdge__0,MulticutInTrees_CountedDatastructures_Counter_ 'MulticutInTrees.Graphs.AbstractGraph`2.AddEdge(`0,MulticutInTrees.CountedDatastructures.Counter)')
- [MulticutInTrees.Graphs.AbstractGraph&lt;&gt;.AddEdges(System.Collections.Generic.IEnumerable{&lt;&gt;.CountedDatastructures.Counter)](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractGraph-2.AddEdges#MulticutInTrees_Graphs_AbstractGraph_2_AddEdges_System_Collections_Generic_IEnumerable{_0},MulticutInTrees_CountedDatastructures_Counter_ 'MulticutInTrees.Graphs.AbstractGraph`2.AddEdges(System.Collections.Generic.IEnumerable{`0},MulticutInTrees.CountedDatastructures.Counter)')
- [MulticutInTrees.Graphs.AbstractGraph&lt;&gt;.RemoveEdge(&lt;&gt;.CountedDatastructures.Counter)](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractGraph-2.RemoveEdge#MulticutInTrees_Graphs_AbstractGraph_2_RemoveEdge__0,MulticutInTrees_CountedDatastructures_Counter_ 'MulticutInTrees.Graphs.AbstractGraph`2.RemoveEdge(`0,MulticutInTrees.CountedDatastructures.Counter)')
- [MulticutInTrees.Graphs.AbstractGraph&lt;&gt;.RemoveEdges(System.Collections.Generic.IEnumerable{&lt;&gt;.CountedDatastructures.Counter)](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractGraph-2.RemoveEdges#MulticutInTrees_Graphs_AbstractGraph_2_RemoveEdges_System_Collections_Generic_IEnumerable{_0},MulticutInTrees_CountedDatastructures_Counter_ 'MulticutInTrees.Graphs.AbstractGraph`2.RemoveEdges(System.Collections.Generic.IEnumerable{`0},MulticutInTrees.CountedDatastructures.Counter)')
- [MulticutInTrees.Graphs.AbstractGraph&lt;&gt;.RemoveAllEdgesOfNode(&lt;&gt;.CountedDatastructures.Counter)](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractGraph-2.RemoveAllEdgesOfNode#MulticutInTrees_Graphs_AbstractGraph_2_RemoveAllEdgesOfNode__1,MulticutInTrees_CountedDatastructures_Counter_ 'MulticutInTrees.Graphs.AbstractGraph`2.RemoveAllEdgesOfNode(`1,MulticutInTrees.CountedDatastructures.Counter)')
