#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[CommonFactor](+xi3viUw4T1llu1LDu8QpA 'MulticutInTrees.ReductionRules.CommonFactor')
## CommonFactor.CheckApplicabilitySinglePair(DemandPair) Method
Create the matching graph for the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[p0](Pq3jdbMITsjwPYADOHbP+Q#MulticutInTrees_ReductionRules_CommonFactor_CheckApplicabilitySinglePair(MulticutInTrees_MulticutProblem_DemandPair)_p0 'MulticutInTrees.ReductionRules.CommonFactor.CheckApplicabilitySinglePair(MulticutInTrees.MulticutProblem.DemandPair).p0') and check whether it has a matching of sufficient size.  
```csharp
private bool CheckApplicabilitySinglePair(MulticutInTrees.MulticutProblem.DemandPair p0);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_CommonFactor_CheckApplicabilitySinglePair(MulticutInTrees_MulticutProblem_DemandPair)_p0'></a>
`p0` [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')  
The current [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') we are checking.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if we can apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on [p0](Pq3jdbMITsjwPYADOHbP+Q#MulticutInTrees_ReductionRules_CommonFactor_CheckApplicabilitySinglePair(MulticutInTrees_MulticutProblem_DemandPair)_p0 'MulticutInTrees.ReductionRules.CommonFactor.CheckApplicabilitySinglePair(MulticutInTrees.MulticutProblem.DemandPair).p0'), [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
