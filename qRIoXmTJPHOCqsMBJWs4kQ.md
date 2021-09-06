#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')
## AbstractGraph&lt;TEdge,TNode&gt;.ContractEdge(TEdge, Counter) Method
Contract an edge.  
```csharp
public TNode ContractEdge(TEdge edge, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__ContractEdge(TEdge_MulticutInTrees_CountedDatastructures_Counter)_edge'></a>
`edge` [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge')  
The [TEdge](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TEdge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TEdge') to be contracted.
  
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__ContractEdge(TEdge_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used during this operation.
  
#### Returns
[TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [edge](qRIoXmTJPHOCqsMBJWs4kQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__ContractEdge(TEdge_MulticutInTrees_CountedDatastructures_Counter)_edge 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.ContractEdge(TEdge, MulticutInTrees.CountedDatastructures.Counter).edge') or [counter](qRIoXmTJPHOCqsMBJWs4kQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__ContractEdge(TEdge_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.ContractEdge(TEdge, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
