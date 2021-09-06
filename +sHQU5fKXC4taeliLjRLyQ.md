#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Graphs](qImwILKRwOQkRIoSP2FQhQ 'MulticutInTrees.Graphs').[Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')
## Edge&lt;TNode&gt;.ChangeEndpoint(TNode, TNode, Counter) Method
Change the endpoint of this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;').  
```csharp
internal void ChangeEndpoint(TNode oldEndpoint, TNode newEndpoint, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_Graphs_Edge_TNode__ChangeEndpoint(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter)_oldEndpoint'></a>
`oldEndpoint` [TNode](GJQ6kaf4mqip7T8Sc1_LGw#MulticutInTrees_Graphs_Edge_TNode__TNode 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.TNode')  
The old endpoint of this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;').
  
<a name='MulticutInTrees_Graphs_Edge_TNode__ChangeEndpoint(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter)_newEndpoint'></a>
`newEndpoint` [TNode](GJQ6kaf4mqip7T8Sc1_LGw#MulticutInTrees_Graphs_Edge_TNode__TNode 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.TNode')  
The new endpoint of this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;').
  
<a name='MulticutInTrees_Graphs_Edge_TNode__ChangeEndpoint(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for this operation.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [oldEndpoint](+sHQU5fKXC4taeliLjRLyQ#MulticutInTrees_Graphs_Edge_TNode__ChangeEndpoint(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter)_oldEndpoint 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.ChangeEndpoint(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter).oldEndpoint'), [newEndpoint](+sHQU5fKXC4taeliLjRLyQ#MulticutInTrees_Graphs_Edge_TNode__ChangeEndpoint(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter)_newEndpoint 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.ChangeEndpoint(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter).newEndpoint'), or [counter](+sHQU5fKXC4taeliLjRLyQ#MulticutInTrees_Graphs_Edge_TNode__ChangeEndpoint(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.ChangeEndpoint(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
Thrown when [oldEndpoint](+sHQU5fKXC4taeliLjRLyQ#MulticutInTrees_Graphs_Edge_TNode__ChangeEndpoint(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter)_oldEndpoint 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.ChangeEndpoint(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter).oldEndpoint') is not an endpoint of this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;'), or [newEndpoint](+sHQU5fKXC4taeliLjRLyQ#MulticutInTrees_Graphs_Edge_TNode__ChangeEndpoint(TNode_TNode_MulticutInTrees_CountedDatastructures_Counter)_newEndpoint 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;.ChangeEndpoint(TNode, TNode, MulticutInTrees.CountedDatastructures.Counter).newEndpoint') is the other endpoint from this [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;').
