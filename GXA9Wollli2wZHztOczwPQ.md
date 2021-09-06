#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[BidimensionalDominatingWingspan](XmH4KpT9ITto_+6nSLUibg 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan')
## BidimensionalDominatingWingspan.TryApplyReductionRule(IEnumerable&lt;Node&gt;) Method
Try to apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on all [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in [nodesToCheck](GXA9Wollli2wZHztOczwPQ#MulticutInTrees_ReductionRules_BidimensionalDominatingWingspan_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Node_)_nodesToCheck 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Node&gt;).nodesToCheck').  
<br /><b>NOTE:</b> This [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') is only applied on a single node per application!  
```csharp
private bool TryApplyReductionRule(System.Collections.Generic.IEnumerable<MulticutInTrees.Graphs.Node> nodesToCheck);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_BidimensionalDominatingWingspan_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Node_)_nodesToCheck'></a>
`nodesToCheck` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') with all [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s to check.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if we can apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'), [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
