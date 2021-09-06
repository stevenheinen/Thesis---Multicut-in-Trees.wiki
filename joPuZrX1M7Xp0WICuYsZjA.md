#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule')
## ReductionRule.TryRemoveDemandPairs(CountedList&lt;DemandPair&gt;) Method
Remove all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in [pairsToBeRemoved](joPuZrX1M7Xp0WICuYsZjA#MulticutInTrees_ReductionRules_ReductionRule_TryRemoveDemandPairs(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_MulticutProblem_DemandPair_)_pairsToBeRemoved 'MulticutInTrees.ReductionRules.ReductionRule.TryRemoveDemandPairs(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).pairsToBeRemoved').  
```csharp
protected bool TryRemoveDemandPairs(MulticutInTrees.CountedDatastructures.CountedList<MulticutInTrees.MulticutProblem.DemandPair> pairsToBeRemoved);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_ReductionRule_TryRemoveDemandPairs(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_MulticutProblem_DemandPair_)_pairsToBeRemoved'></a>
`pairsToBeRemoved` [MulticutInTrees.CountedDatastructures.CountedList&lt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')  
The [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;') with all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s to be removed.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if [pairsToBeRemoved](joPuZrX1M7Xp0WICuYsZjA#MulticutInTrees_ReductionRules_ReductionRule_TryRemoveDemandPairs(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_MulticutProblem_DemandPair_)_pairsToBeRemoved 'MulticutInTrees.ReductionRules.ReductionRule.TryRemoveDemandPairs(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).pairsToBeRemoved') has any elements, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [pairsToBeRemoved](joPuZrX1M7Xp0WICuYsZjA#MulticutInTrees_ReductionRules_ReductionRule_TryRemoveDemandPairs(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_MulticutProblem_DemandPair_)_pairsToBeRemoved 'MulticutInTrees.ReductionRules.ReductionRule.TryRemoveDemandPairs(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).pairsToBeRemoved') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
