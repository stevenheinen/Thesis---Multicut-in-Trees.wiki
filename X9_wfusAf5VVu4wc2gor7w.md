#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[CommonFactor](+xi3viUw4T1llu1LDu8QpA 'MulticutInTrees.ReductionRules.CommonFactor')
## CommonFactor.CheckApplicability(IEnumerable&lt;DemandPair&gt;) Method
Checks whether this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') is applicable on any of the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in [demandPairsToCheck](X9_wfusAf5VVu4wc2gor7w#MulticutInTrees_ReductionRules_CommonFactor_CheckApplicability(System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_demandPairsToCheck 'MulticutInTrees.ReductionRules.CommonFactor.CheckApplicability(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).demandPairsToCheck'), and applies it.  
```csharp
private bool CheckApplicability(System.Collections.Generic.IEnumerable<MulticutInTrees.MulticutProblem.DemandPair> demandPairsToCheck);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_CommonFactor_CheckApplicability(System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_demandPairsToCheck'></a>
`demandPairsToCheck` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s we want to try this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if we were able to apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'), [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
