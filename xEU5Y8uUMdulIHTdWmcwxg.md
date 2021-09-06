#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')
## AbstractGraph&lt;TEdge,TNode&gt;.HasNode(TNode, Counter) Method
Finds whether [node](xEU5Y8uUMdulIHTdWmcwxg#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__HasNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.HasNode(TNode, MulticutInTrees.CountedDatastructures.Counter).node') is part of this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  
```csharp
public bool HasNode(TNode node, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__HasNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_node'></a>
`node` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode') for which we want to know if it is part of this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').
  
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__HasNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') used for performance measurement.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if [node](xEU5Y8uUMdulIHTdWmcwxg#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__HasNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.HasNode(TNode, MulticutInTrees.CountedDatastructures.Counter).node') is part of this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;'), [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [node](xEU5Y8uUMdulIHTdWmcwxg#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__HasNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.HasNode(TNode, MulticutInTrees.CountedDatastructures.Counter).node') or [counter](xEU5Y8uUMdulIHTdWmcwxg#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__HasNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.HasNode(TNode, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
