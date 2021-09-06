#### [MulticutInTrees](home 'home')
### [MulticutInTrees.MulticutProblem](799Lf8pdYfCX5SUBMp3Kew 'MulticutInTrees.MulticutProblem').[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')
## DemandPair.EdgeIsPartOfPath(Edge&lt;Node&gt;, Counter) Method
Checks whether [edge](bK5z56pgX0QpWZtW9NVRmA#MulticutInTrees_MulticutProblem_DemandPair_EdgeIsPartOfPath(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_CountedDatastructures_Counter)_edge 'MulticutInTrees.MulticutProblem.DemandPair.EdgeIsPartOfPath(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.CountedDatastructures.Counter).edge') is on the path between the endpoints of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  
```csharp
public bool EdgeIsPartOfPath(MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node> edge, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_MulticutProblem_DemandPair_EdgeIsPartOfPath(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_CountedDatastructures_Counter)_edge'></a>
`edge` [MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')  
The [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;') for which we want to know whether it is part of this demand path.
  
<a name='MulticutInTrees_MulticutProblem_DemandPair_EdgeIsPartOfPath(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for this modification.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if [edge](bK5z56pgX0QpWZtW9NVRmA#MulticutInTrees_MulticutProblem_DemandPair_EdgeIsPartOfPath(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_CountedDatastructures_Counter)_edge 'MulticutInTrees.MulticutProblem.DemandPair.EdgeIsPartOfPath(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.CountedDatastructures.Counter).edge') is part of the path of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair'), [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [edge](bK5z56pgX0QpWZtW9NVRmA#MulticutInTrees_MulticutProblem_DemandPair_EdgeIsPartOfPath(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_CountedDatastructures_Counter)_edge 'MulticutInTrees.MulticutProblem.DemandPair.EdgeIsPartOfPath(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.CountedDatastructures.Counter).edge') or [counter](bK5z56pgX0QpWZtW9NVRmA#MulticutInTrees_MulticutProblem_DemandPair_EdgeIsPartOfPath(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.MulticutProblem.DemandPair.EdgeIsPartOfPath(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
