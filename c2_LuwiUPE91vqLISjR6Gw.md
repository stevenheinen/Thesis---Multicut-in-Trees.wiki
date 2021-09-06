#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;')
## AbstractNode&lt;TNode&gt;.AddNeighbour(TNode, Counter, bool) Method
Add another [TNode](t8Z6Al1tuqJHeuK_KT0TBQ#MulticutInTrees_Graphs_AbstractNode_TNode__TNode 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.TNode') as neighbour to this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').  


<b>NOTE:</b> If this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;') is part of a graph, the graph does not see this new neighbour. Please use [MulticutInTrees.Graphs.AbstractGraph&lt;&gt;.AddEdge(&lt;&gt;.CountedDatastructures.Counter)](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractGraph-2.AddEdge#MulticutInTrees_Graphs_AbstractGraph_2_AddEdge__0,MulticutInTrees_CountedDatastructures_Counter_ 'MulticutInTrees.Graphs.AbstractGraph`2.AddEdge(`0,MulticutInTrees.CountedDatastructures.Counter)') instead.  
```csharp
internal virtual void AddNeighbour(TNode neighbour, MulticutInTrees.CountedDatastructures.Counter counter, bool directed=false);
```
#### Parameters
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__AddNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour'></a>
`neighbour` [TNode](t8Z6Al1tuqJHeuK_KT0TBQ#MulticutInTrees_Graphs_AbstractNode_TNode__TNode 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.TNode')  
The new neighbour to be added.
  
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__AddNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter_bool)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') used for this operation.
  
<a name='MulticutInTrees_Graphs_AbstractNode_TNode__AddNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter_bool)_directed'></a>
`directed` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Wether the edge only goes in one direction.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when the parameter [neighbour](c2_LuwiUPE91vqLISjR6Gw#MulticutInTrees_Graphs_AbstractNode_TNode__AddNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.AddNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter, bool).neighbour') or [counter](c2_LuwiUPE91vqLISjR6Gw#MulticutInTrees_Graphs_AbstractNode_TNode__AddNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter_bool)_counter 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.AddNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter, bool).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[AddNeighbourToSelfException](K58f6Sh6Sm7uqKMN_Jn92w 'MulticutInTrees.Exceptions.AddNeighbourToSelfException')  
Thrown when parameter [neighbour](c2_LuwiUPE91vqLISjR6Gw#MulticutInTrees_Graphs_AbstractNode_TNode__AddNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.AddNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter, bool).neighbour') is the same [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;') as the [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;') this method is called from.
[AlreadyANeighbourException](yHvsdEaZ30lrncO1VI7qUg 'MulticutInTrees.Exceptions.AlreadyANeighbourException')  
Thrown when paramter [neighbour](c2_LuwiUPE91vqLISjR6Gw#MulticutInTrees_Graphs_AbstractNode_TNode__AddNeighbour(TNode_MulticutInTrees_CountedDatastructures_Counter_bool)_neighbour 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;.AddNeighbour(TNode, MulticutInTrees.CountedDatastructures.Counter, bool).neighbour') is already a neighbour of this [AbstractNode&lt;TNode&gt;](t8Z6Al1tuqJHeuK_KT0TBQ 'MulticutInTrees.Graphs.AbstractNode&lt;TNode&gt;').
