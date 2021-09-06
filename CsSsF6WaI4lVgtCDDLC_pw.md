#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[UniqueDirection](4bN++fD6+sA9znsqlE88uQ 'MulticutInTrees.ReductionRules.UniqueDirection')
## UniqueDirection.TryApplyReductionRule(IEnumerable&lt;Node&gt;) Method
Finds and contracts all edges that can be contracted by checking all [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in [nodesToCheck](CsSsF6WaI4lVgtCDDLC_pw#MulticutInTrees_ReductionRules_UniqueDirection_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Node_)_nodesToCheck 'MulticutInTrees.ReductionRules.UniqueDirection.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Node&gt;).nodesToCheck').  
```csharp
private bool TryApplyReductionRule(System.Collections.Generic.IEnumerable<MulticutInTrees.Graphs.Node> nodesToCheck);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_UniqueDirection_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Node_)_nodesToCheck'></a>
`nodesToCheck` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') with [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s to check.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') was applicable.
