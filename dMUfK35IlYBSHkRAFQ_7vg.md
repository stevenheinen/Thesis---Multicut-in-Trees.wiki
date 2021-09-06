#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[CommonFactor](+xi3viUw4T1llu1LDu8QpA 'MulticutInTrees.ReductionRules.CommonFactor')
## CommonFactor.FindSetY(DemandPair, HashSet&lt;Edge&lt;Node&gt;&gt;, HashSet&lt;DemandPair&gt;) Method
Find the set Y: the set of edges in Z, such that there starts a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') at a node on P_0 that goes through this edge.  
```csharp
private System.Collections.Generic.HashSet<MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node>> FindSetY(MulticutInTrees.MulticutProblem.DemandPair p0, System.Collections.Generic.HashSet<MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node>> z, System.Collections.Generic.HashSet<MulticutInTrees.MulticutProblem.DemandPair> dps);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_CommonFactor_FindSetY(MulticutInTrees_MulticutProblem_DemandPair_System_Collections_Generic_HashSet_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node___System_Collections_Generic_HashSet_MulticutInTrees_MulticutProblem_DemandPair_)_p0'></a>
`p0` [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')  
The current [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') we are checking.
  
<a name='MulticutInTrees_ReductionRules_CommonFactor_FindSetY(MulticutInTrees_MulticutProblem_DemandPair_System_Collections_Generic_HashSet_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node___System_Collections_Generic_HashSet_MulticutInTrees_MulticutProblem_DemandPair_)_z'></a>
`z` [System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')  
The set Z.
  
<a name='MulticutInTrees_ReductionRules_CommonFactor_FindSetY(MulticutInTrees_MulticutProblem_DemandPair_System_Collections_Generic_HashSet_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node___System_Collections_Generic_HashSet_MulticutInTrees_MulticutProblem_DemandPair_)_dps'></a>
`dps` [System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')  
The set with [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that start at a node in P_0.
  
#### Returns
[System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')  
The [System.Collections.Generic.HashSet&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1') Y.
