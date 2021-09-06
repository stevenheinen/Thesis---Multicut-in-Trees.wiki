#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms').[Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm')
## Algorithm.RemoveDemandPairs(CountedList&lt;DemandPair&gt;, PerformanceMeasurements) Method
Remove multiple [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s from the problem instance.  
```csharp
internal void RemoveDemandPairs(MulticutInTrees.CountedDatastructures.CountedList<MulticutInTrees.MulticutProblem.DemandPair> demandPairs, MulticutInTrees.MulticutProblem.PerformanceMeasurements measurements);
```
#### Parameters
<a name='MulticutInTrees_Algorithms_Algorithm_RemoveDemandPairs(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_MulticutProblem_DemandPair__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_demandPairs'></a>
`demandPairs` [MulticutInTrees.CountedDatastructures.CountedList&lt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')  
The [System.Collections.Generic.IList&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s to be removed.
  
<a name='MulticutInTrees_Algorithms_Algorithm_RemoveDemandPairs(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_MulticutProblem_DemandPair__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_measurements'></a>
`measurements` [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements')  
The set of [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') that should be used to count the operations needed during this modification.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [demandPairs](ThRCf3_przTUStzLB9ytPA#MulticutInTrees_Algorithms_Algorithm_RemoveDemandPairs(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_MulticutProblem_DemandPair__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_demandPairs 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPairs(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements).demandPairs') or [measurements](ThRCf3_przTUStzLB9ytPA#MulticutInTrees_Algorithms_Algorithm_RemoveDemandPairs(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_MulticutProblem_DemandPair__MulticutInTrees_MulticutProblem_PerformanceMeasurements)_measurements 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPairs(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements).measurements') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
