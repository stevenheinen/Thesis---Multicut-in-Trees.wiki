#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[OverloadedEdge](yMH56WbTlPr3R_F+xIpVww 'MulticutInTrees.ReductionRules.OverloadedEdge')
## OverloadedEdge.TryApplyReductionRule(IEnumerable&lt;DemandPair&gt;) Method
Try to apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in [demandPairsToCheck](GmrBN1Uy4AHYyG7H2cQCpQ#MulticutInTrees_ReductionRules_OverloadedEdge_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_demandPairsToCheck 'MulticutInTrees.ReductionRules.OverloadedEdge.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).demandPairsToCheck').  
```csharp
private bool TryApplyReductionRule(System.Collections.Generic.IEnumerable<MulticutInTrees.MulticutProblem.DemandPair> demandPairsToCheck);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_OverloadedEdge_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_demandPairsToCheck'></a>
`demandPairsToCheck` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') with edges we want to check.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if we were able to apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') successfully, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
