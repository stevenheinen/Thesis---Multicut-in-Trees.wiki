#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')
## Edge&lt;TNode&gt;.Edge(TNode, TNode, bool) Constructor
Constructor for an [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;').  
```csharp
public Edge(TNode endpoint1, TNode endpoint2, bool directed=false);
```
#### Parameters
<a name='MulticutInTrees_Graphs_Edge_TNode__Edge(TNode_TNode_bool)_endpoint1'></a>
`endpoint1` [TNode](GJQ6kaf4mqip7T8Sc1_LGw#MulticutInTrees_Graphs_Edge_TNode__TNode 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.TNode')  
The first endpoint of this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;').
  
<a name='MulticutInTrees_Graphs_Edge_TNode__Edge(TNode_TNode_bool)_endpoint2'></a>
`endpoint2` [TNode](GJQ6kaf4mqip7T8Sc1_LGw#MulticutInTrees_Graphs_Edge_TNode__TNode 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.TNode')  
The second endpoint of this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;').
  
<a name='MulticutInTrees_Graphs_Edge_TNode__Edge(TNode_TNode_bool)_directed'></a>
`directed` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Optional. Whether this edge is directed.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [endpoint1](URjAMo2_EeUnDk6mnR+zWw#MulticutInTrees_Graphs_Edge_TNode__Edge(TNode_TNode_bool)_endpoint1 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.Edge(TNode, TNode, bool).endpoint1') or [endpoint2](URjAMo2_EeUnDk6mnR+zWw#MulticutInTrees_Graphs_Edge_TNode__Edge(TNode_TNode_bool)_endpoint2 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.Edge(TNode, TNode, bool).endpoint2') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Thrown when [endpoint1](URjAMo2_EeUnDk6mnR+zWw#MulticutInTrees_Graphs_Edge_TNode__Edge(TNode_TNode_bool)_endpoint1 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.Edge(TNode, TNode, bool).endpoint1') and [endpoint2](URjAMo2_EeUnDk6mnR+zWw#MulticutInTrees_Graphs_Edge_TNode__Edge(TNode_TNode_bool)_endpoint2 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.Edge(TNode, TNode, bool).endpoint2') are the same [TNode](GJQ6kaf4mqip7T8Sc1_LGw#MulticutInTrees_Graphs_Edge_TNode__TNode 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.TNode').
