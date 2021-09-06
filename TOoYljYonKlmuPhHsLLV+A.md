#### [MulticutInTrees](home 'home')
### [MulticutInTrees.MulticutProblem](799Lf8pdYfCX5SUBMp3Kew 'MulticutInTrees.MulticutProblem').[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')
## DemandPair.UpdateEdgesOnPathAfterEdgeContraction(Edge&lt;Node&gt;, Counter) Method
Update the edges on the path of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') after an edge was contracted.  
```csharp
private void UpdateEdgesOnPathAfterEdgeContraction(MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node> contractedEdge, MulticutInTrees.CountedDatastructures.Counter counter);
```
#### Parameters
<a name='MulticutInTrees_MulticutProblem_DemandPair_UpdateEdgesOnPathAfterEdgeContraction(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_CountedDatastructures_Counter)_contractedEdge'></a>
`contractedEdge` [MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')  
The [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;') that was contracted.
  
<a name='MulticutInTrees_MulticutProblem_DemandPair_UpdateEdgesOnPathAfterEdgeContraction(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_CountedDatastructures_Counter)_counter'></a>
`counter` [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter')  
The [Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') to be used for this modification.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [contractedEdge](TOoYljYonKlmuPhHsLLV+A#MulticutInTrees_MulticutProblem_DemandPair_UpdateEdgesOnPathAfterEdgeContraction(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_CountedDatastructures_Counter)_contractedEdge 'MulticutInTrees.MulticutProblem.DemandPair.UpdateEdgesOnPathAfterEdgeContraction(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.CountedDatastructures.Counter).contractedEdge') or [counter](TOoYljYonKlmuPhHsLLV+A#MulticutInTrees_MulticutProblem_DemandPair_UpdateEdgesOnPathAfterEdgeContraction(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_CountedDatastructures_Counter)_counter 'MulticutInTrees.MulticutProblem.DemandPair.UpdateEdgesOnPathAfterEdgeContraction(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.CountedDatastructures.Counter).counter') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[NotOnDemandPathException](KoDq7Ia5ZMNVRZk3tHVKdg 'MulticutInTrees.Exceptions.NotOnDemandPathException')  
Thrown when [contractedEdge](TOoYljYonKlmuPhHsLLV+A#MulticutInTrees_MulticutProblem_DemandPair_UpdateEdgesOnPathAfterEdgeContraction(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_CountedDatastructures_Counter)_contractedEdge 'MulticutInTrees.MulticutProblem.DemandPair.UpdateEdgesOnPathAfterEdgeContraction(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.CountedDatastructures.Counter).contractedEdge') was not part of this [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').
