#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[UniqueDirection](4bN++fD6+sA9znsqlE88uQ 'MulticutInTrees.ReductionRules.UniqueDirection')
## UniqueDirection.CanContractNeighbouringEdge(Edge&lt;Node&gt;, HashSet&lt;Edge&lt;Node&gt;&gt;) Method
Checks for a given edge whether it can be contracted. This is the case when it is not used by a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') whose all other edges will be contracted.  
```csharp
private bool CanContractNeighbouringEdge(MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node> edge, System.Collections.Generic.HashSet<MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node>> edgesToBeContracted);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_UniqueDirection_CanContractNeighbouringEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__System_Collections_Generic_HashSet_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edge'></a>
`edge` [MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')  
The edge we will potentially contract.
  
<a name='MulticutInTrees_ReductionRules_UniqueDirection_CanContractNeighbouringEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__System_Collections_Generic_HashSet_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edgesToBeContracted'></a>
`edgesToBeContracted` [System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')  
The [System.Collections.Generic.HashSet&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1') with all edges that will be contracted.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if we can contract [edge](dskb0b_BKLGAk2X+DgD78g#MulticutInTrees_ReductionRules_UniqueDirection_CanContractNeighbouringEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__System_Collections_Generic_HashSet_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edge 'MulticutInTrees.ReductionRules.UniqueDirection.CanContractNeighbouringEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, System.Collections.Generic.HashSet&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;).edge'), [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
