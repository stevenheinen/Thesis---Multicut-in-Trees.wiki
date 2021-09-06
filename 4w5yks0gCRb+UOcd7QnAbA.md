#### [MulticutInTrees](home 'home')
### [MulticutInTrees.MulticutProblem](799Lf8pdYfCX5SUBMp3Kew 'MulticutInTrees.MulticutProblem').[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')
## DemandPair.NodeIsPartOfPath(Node, Counter) Method
Checks whether [node](4w5yks0gCRb+UOcd7QnAbA#MulticutInTrees_MulticutProblem_DemandPair_NodeIsPartOfPath(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.MulticutProblem.DemandPair.NodeIsPartOfPath(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).node') is on the path between the endpoints of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  
```csharp
public bool NodeIsPartOfPath(MulticutInTrees.Graphs.Node node, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_MulticutProblem_DemandPair_NodeIsPartOfPath(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_node'></a>
`node` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') for which we want to know whether it is part of this demand path.
  
<a name='MulticutInTrees_MulticutProblem_DemandPair_NodeIsPartOfPath(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for this modification.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if [node](4w5yks0gCRb+UOcd7QnAbA#MulticutInTrees_MulticutProblem_DemandPair_NodeIsPartOfPath(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.MulticutProblem.DemandPair.NodeIsPartOfPath(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).node') is part of the path of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair'), [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [node](4w5yks0gCRb+UOcd7QnAbA#MulticutInTrees_MulticutProblem_DemandPair_NodeIsPartOfPath(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_node 'MulticutInTrees.MulticutProblem.DemandPair.NodeIsPartOfPath(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).node') or [counter](4w5yks0gCRb+UOcd7QnAbA#MulticutInTrees_MulticutProblem_DemandPair_NodeIsPartOfPath(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.MulticutProblem.DemandPair.NodeIsPartOfPath(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
