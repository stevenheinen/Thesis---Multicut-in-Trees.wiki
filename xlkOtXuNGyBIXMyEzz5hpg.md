#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms').[Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm')
## Algorithm.CutEdges(CountedList&lt;Edge&lt;Node&gt;&gt;, PerformanceMeasurements) Method
Add multiple edges to the solution, remove all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that go over these edges, and contract them.  
```csharp
internal void CutEdges(MulticutInTrees.CountedDatastructures.CountedList<MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node>> edges, MulticutInTrees.MulticutProblem.PerformanceMeasurements measurements);
```
#### Parameters
<a name='MulticutInTrees_Algorithms_Algorithm_CutEdges(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node___MulticutInTrees_MulticutProblem_PerformanceMeasurements)_edges'></a>
`edges` [MulticutInTrees.CountedDatastructures.CountedList&lt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')  
The [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1') of [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')s to be cut.
  
<a name='MulticutInTrees_Algorithms_Algorithm_CutEdges(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node___MulticutInTrees_MulticutProblem_PerformanceMeasurements)_measurements'></a>
`measurements` [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements')  
The set of [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') that should be used to count the operations needed during this modification.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [edges](xlkOtXuNGyBIXMyEzz5hpg#MulticutInTrees_Algorithms_Algorithm_CutEdges(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node___MulticutInTrees_MulticutProblem_PerformanceMeasurements)_edges 'MulticutInTrees.Algorithms.Algorithm.CutEdges(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements).edges') or [measurements](xlkOtXuNGyBIXMyEzz5hpg#MulticutInTrees_Algorithms_Algorithm_CutEdges(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node___MulticutInTrees_MulticutProblem_PerformanceMeasurements)_measurements 'MulticutInTrees.Algorithms.Algorithm.CutEdges(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements).measurements') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
