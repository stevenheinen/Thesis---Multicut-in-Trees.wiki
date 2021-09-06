#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms').[Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm')
## Algorithm.RemoveDemandPairFromNode(Node, DemandPair, PerformanceMeasurements) Method
Removes a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') from a given edge in [DemandPairsPerNode](lv5DoNQrTD_PzzniP5s5rw 'MulticutInTrees.Algorithms.Algorithm.DemandPairsPerNode').  
```csharp
private void RemoveDemandPairFromNode(MulticutInTrees.Graphs.Node node, MulticutInTrees.MulticutProblem.DemandPair demandPair, MulticutInTrees.MulticutProblem.PerformanceMeasurements measurements);
```
#### Parameters
<a name='MulticutInTrees_Algorithms_Algorithm_RemoveDemandPairFromNode(MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_node'></a>
`node` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The node from which [demandPair](2nNFlWokJWWl15kg8AHxlQ#MulticutInTrees_Algorithms_Algorithm_RemoveDemandPairFromNode(MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_demandPair 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPairFromNode(MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.PerformanceMeasurements).demandPair') should be removed.
  
<a name='MulticutInTrees_Algorithms_Algorithm_RemoveDemandPairFromNode(MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_demandPair'></a>
`demandPair` [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')  
The [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') that should be removed from [node](2nNFlWokJWWl15kg8AHxlQ#MulticutInTrees_Algorithms_Algorithm_RemoveDemandPairFromNode(MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_node 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPairFromNode(MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.PerformanceMeasurements).node').
  
<a name='MulticutInTrees_Algorithms_Algorithm_RemoveDemandPairFromNode(MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_measurements'></a>
`measurements` [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements')  
The [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') to be used for this modification.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [node](2nNFlWokJWWl15kg8AHxlQ#MulticutInTrees_Algorithms_Algorithm_RemoveDemandPairFromNode(MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_node 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPairFromNode(MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.PerformanceMeasurements).node'), [demandPair](2nNFlWokJWWl15kg8AHxlQ#MulticutInTrees_Algorithms_Algorithm_RemoveDemandPairFromNode(MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_demandPair 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPairFromNode(MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.PerformanceMeasurements).demandPair') or [measurements](2nNFlWokJWWl15kg8AHxlQ#MulticutInTrees_Algorithms_Algorithm_RemoveDemandPairFromNode(MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_measurements 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPairFromNode(MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.PerformanceMeasurements).measurements') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
