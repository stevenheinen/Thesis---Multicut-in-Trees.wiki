#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration')
## LengthDistributionDemandPairs Class
Class that generates [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s according to a length distribution.  
```csharp
public static class LengthDistributionDemandPairs
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; LengthDistributionDemandPairs  
### Methods

***
[ComputeLengthToNodePairs(Graph, Counter, int)](pT+wluh6ZATmsoFlpYs3uA 'MulticutInTrees.InstanceGeneration.LengthDistributionDemandPairs.ComputeLengthToNodePairs(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.Counter, int)')

Computes a [System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') with per length value a [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') of tuples of [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s with the key as distance between them.  

***
[GetValueFromCumulativeChanceDistributionDictionary&lt;T&gt;(double, Dictionary&lt;double,T&gt;)](NBCzbG+SMtmFTejuYGjhrg 'MulticutInTrees.InstanceGeneration.LengthDistributionDemandPairs.GetValueFromCumulativeChanceDistributionDictionary&lt;T&gt;(double, System.Collections.Generic.Dictionary&lt;double,T&gt;)')

Grab the correct value from a [System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') with cumulative chance distribution.  
