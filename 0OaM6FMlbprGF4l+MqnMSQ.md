#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[DominatedEdge](cSbKBFJeSUz08mQngMpoHQ 'MulticutInTrees.ReductionRules.DominatedEdge')
## DominatedEdge.TryApplyReductionRule(IEnumerable&lt;Edge&lt;Node&gt;&gt;) Method
Try to apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on the edges in [edgesToCheck](0OaM6FMlbprGF4l+MqnMSQ#MulticutInTrees_ReductionRules_DominatedEdge_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edgesToCheck 'MulticutInTrees.ReductionRules.DominatedEdge.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;).edgesToCheck').  
```csharp
protected virtual bool TryApplyReductionRule(System.Collections.Generic.IEnumerable<MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node>> edgesToCheck);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_DominatedEdge_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edgesToCheck'></a>
`edgesToCheck` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') with edges we want to check.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if we were able to apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') successfully, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
