#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[UnitPath](BEoGvx11JTxhGL0scGsCKw 'MulticutInTrees.ReductionRules.UnitPath')
## UnitPath.DemandPathHasLengthOne(DemandPair) Method
Returns whether a given [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') has a path of length one.  
```csharp
private bool DemandPathHasLengthOne(MulticutInTrees.MulticutProblem.DemandPair demandPair);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_UnitPath_DemandPathHasLengthOne(MulticutInTrees_MulticutProblem_DemandPair)_demandPair'></a>
`demandPair` [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')  
The [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') for which we want to know if its path has length one.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the path of [demandPair](keTW1Uo_h5J78YZADgBS7w#MulticutInTrees_ReductionRules_UnitPath_DemandPathHasLengthOne(MulticutInTrees_MulticutProblem_DemandPair)_demandPair 'MulticutInTrees.ReductionRules.UnitPath.DemandPathHasLengthOne(MulticutInTrees.MulticutProblem.DemandPair).demandPair') has length one, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [demandPair](keTW1Uo_h5J78YZADgBS7w#MulticutInTrees_ReductionRules_UnitPath_DemandPathHasLengthOne(MulticutInTrees_MulticutProblem_DemandPair)_demandPair 'MulticutInTrees.ReductionRules.UnitPath.DemandPathHasLengthOne(MulticutInTrees.MulticutProblem.DemandPair).demandPair') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
