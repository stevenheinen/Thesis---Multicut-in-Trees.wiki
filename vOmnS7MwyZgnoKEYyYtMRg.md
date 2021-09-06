#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[UniqueDirection](4bN++fD6+sA9znsqlE88uQ 'MulticutInTrees.ReductionRules.UniqueDirection')
## UniqueDirection.CheckApplicabilityInternalNode(Node, HashSet&lt;Edge&lt;Node&gt;&gt;) Method
Determine for a given internal [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') which edges can be contracted according to this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  
```csharp
private void CheckApplicabilityInternalNode(MulticutInTrees.Graphs.Node node, System.Collections.Generic.HashSet<MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node>> edgesToBeContracted);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_UniqueDirection_CheckApplicabilityInternalNode(MulticutInTrees_Graphs_Node_System_Collections_Generic_HashSet_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_node'></a>
`node` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') for which we want to determine which edges can be contracted.
  
<a name='MulticutInTrees_ReductionRules_UniqueDirection_CheckApplicabilityInternalNode(MulticutInTrees_Graphs_Node_System_Collections_Generic_HashSet_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edgesToBeContracted'></a>
`edgesToBeContracted` [System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')  
[System.Collections.Generic.HashSet&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1') containing all edges that can be contracted in this application of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').
  
