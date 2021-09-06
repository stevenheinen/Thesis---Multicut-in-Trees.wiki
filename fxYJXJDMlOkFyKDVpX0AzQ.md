#### [MulticutInTrees](home 'home')
### [MulticutInTrees.MulticutProblem](799Lf8pdYfCX5SUBMp3Kew 'MulticutInTrees.MulticutProblem')
## PerformanceMeasurements Class
Class that contains all information about the (running time) performance of an [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') or [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  
```csharp
public class PerformanceMeasurements
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; PerformanceMeasurements  
### Constructors

***
[PerformanceMeasurements(string)](VNDKAz91ULnUt5xLkQ1jww 'MulticutInTrees.MulticutProblem.PerformanceMeasurements.PerformanceMeasurements(string)')

Constructor for a [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements').  
### Properties

***
[DemandPairsOperationsCounter](n0g+Kc5diS3tCQzrFOb2pQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements.DemandPairsOperationsCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') for the number of operations on the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.  
            

***
[DemandPairsPerEdgeKeysCounter](bIFtq6r+BsnzDRs0sU_FHA 'MulticutInTrees.MulticutProblem.PerformanceMeasurements.DemandPairsPerEdgeKeysCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') for the number of operations on the keys of the [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') with information about the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s per edge.  
            

***
[DemandPairsPerEdgeValuesCounter](PRIJypVG3yq134EwAV33Lg 'MulticutInTrees.MulticutProblem.PerformanceMeasurements.DemandPairsPerEdgeValuesCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') for the number of operations on the values of the [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') with information about the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s per edge.  
            

***
[NumberOfChangedDemandPairsCounter](vhd_zI19VdWeWU3m9AV_CA 'MulticutInTrees.MulticutProblem.PerformanceMeasurements.NumberOfChangedDemandPairsCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') for the total number of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that were changed by the owner of this [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements').  
            

***
[NumberOfContractedEdgesCounter](gpZDPtvtjfG0IJepGKq2mw 'MulticutInTrees.MulticutProblem.PerformanceMeasurements.NumberOfContractedEdgesCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') for the total number of edges contracted by the owner of this [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements').  
            

***
[NumberOfRemovedDemandPairsCounter](Xj__5dmMe2FRMCIz+8zfOg 'MulticutInTrees.MulticutProblem.PerformanceMeasurements.NumberOfRemovedDemandPairsCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') for the total number of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that were removed by the owner of this [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements').  
            

***
[Owner](ZUg9031qa5Bq_60YtOa9oA 'MulticutInTrees.MulticutProblem.PerformanceMeasurements.Owner')

The name of the user of this [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements').  

***
[TimeSpentCheckingApplicability](v5ZhdpCd67I4MBqCo6Md2g 'MulticutInTrees.MulticutProblem.PerformanceMeasurements.TimeSpentCheckingApplicability')

[System.Diagnostics.Stopwatch](https://docs.microsoft.com/en-us/dotnet/api/System.Diagnostics.Stopwatch 'System.Diagnostics.Stopwatch') that counts the time the owner of this [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') spent on checking whether it could be applied.  
            

***
[TimeSpentModifyingInstance](xoVhYtBA1GqHKbMRT5yU+Q 'MulticutInTrees.MulticutProblem.PerformanceMeasurements.TimeSpentModifyingInstance')

[System.Diagnostics.Stopwatch](https://docs.microsoft.com/en-us/dotnet/api/System.Diagnostics.Stopwatch 'System.Diagnostics.Stopwatch') that counts the time the owner of this [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') spent on modifying the instance.  
            

***
[TreeOperationsCounter](dMa3HT5ZL1b_gvQ293ZDNQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements.TreeOperationsCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') for the number of operations on the [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') in the instance.  
            
### Methods

***
[ToString()](ZageTz6ByvhbEPhhSrbD9g 'MulticutInTrees.MulticutProblem.PerformanceMeasurements.ToString()')

Returns a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') with the performance measured by this [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements').  
