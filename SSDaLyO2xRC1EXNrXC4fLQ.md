#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;')
## AbstractGraph&lt;TEdge,TNode&gt;.AddNode(TNode, Counter) Method
Add a new [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')[node](SSDaLyO2xRC1EXNrXC4fLQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__AddNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.AddNode(TNode, MulticutInTrees.CountedDatastructures.Counter).node') to this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  
```csharp
public virtual void AddNode(TNode node, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__AddNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_node'></a>
`node` [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode')  
The [TNode](o984yKl1hQoRQb6hQHQXmA#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__TNode 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.TNode') to be added.
  
<a name='MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__AddNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') used for performance measurement.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [node](SSDaLyO2xRC1EXNrXC4fLQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__AddNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.AddNode(TNode, MulticutInTrees.CountedDatastructures.Counter).node') or [counter](SSDaLyO2xRC1EXNrXC4fLQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__AddNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.AddNode(TNode, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[AlreadyInGraphException](+xbSgcXSxhpNfPSj7m0y0w 'MulticutInTrees.Exceptions.AlreadyInGraphException')  
Thrown when [node](SSDaLyO2xRC1EXNrXC4fLQ#MulticutInTrees_Graphs_AbstractGraph_TEdge_TNode__AddNode(TNode_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;.AddNode(TNode, MulticutInTrees.CountedDatastructures.Counter).node') is already part of this [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').
