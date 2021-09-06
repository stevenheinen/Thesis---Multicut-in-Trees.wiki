#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms').[Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm')
## Algorithm.RemoveDemandPair(DemandPair, PerformanceMeasurements) Method
Remove a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') from the problem instance.  
```csharp
protected internal void RemoveDemandPair(MulticutInTrees.MulticutProblem.DemandPair demandPair, MulticutInTrees.MulticutProblem.PerformanceMeasurements measurements);
```
#### Parameters
<a name='MulticutInTrees_Algorithms_Algorithm_RemoveDemandPair(MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_demandPair'></a>
`demandPair` [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')  
The [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') to be removed.
  
<a name='MulticutInTrees_Algorithms_Algorithm_RemoveDemandPair(MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_measurements'></a>
`measurements` [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements')  
The set of [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') that should be used to count the operations needed during this modification.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [demandPair](+cS3FYVjKV6lPcFXa94oRw#MulticutInTrees_Algorithms_Algorithm_RemoveDemandPair(MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_demandPair 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPair(MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.PerformanceMeasurements).demandPair') or [measurements](+cS3FYVjKV6lPcFXa94oRw#MulticutInTrees_Algorithms_Algorithm_RemoveDemandPair(MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_PerformanceMeasurements)_measurements 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPair(MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.PerformanceMeasurements).measurements') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
