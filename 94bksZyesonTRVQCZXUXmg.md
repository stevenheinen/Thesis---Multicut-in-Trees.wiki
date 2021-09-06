#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[OverloadedL3Leaves](Ce8Fte+H29Bv+cweHVj_YA 'MulticutInTrees.ReductionRules.OverloadedL3Leaves')
## OverloadedL3Leaves.FindOverloadedL3Leaves() Method
Determines the first group of L3-Leaves on which this reduction rule is applicable.  
```csharp
private MulticutInTrees.CountedDatastructures.CountedList<(MulticutInTrees.Graphs.Node,MulticutInTrees.CountedDatastructures.CountedList<MulticutInTrees.MulticutProblem.DemandPair>,MulticutInTrees.Graphs.Node)> FindOverloadedL3Leaves();
```
#### Returns
[MulticutInTrees.CountedDatastructures.CountedList&lt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MulticutInTrees.CountedDatastructures.CountedList&lt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')  
A [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;') with the parent, overloaded [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s and the other endpoint of the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s.
