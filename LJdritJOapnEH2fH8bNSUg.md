#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule')
## ReductionRule.TryCutEdges(CountedList&lt;Edge&lt;Node&gt;&gt;) Method
Cut all edges in [edgesToBeCut](LJdritJOapnEH2fH8bNSUg#MulticutInTrees_ReductionRules_ReductionRule_TryCutEdges(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edgesToBeCut 'MulticutInTrees.ReductionRules.ReductionRule.TryCutEdges(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;).edgesToBeCut').  
```csharp
protected bool TryCutEdges(MulticutInTrees.CountedDatastructures.CountedList<MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node>> edgesToBeCut);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_ReductionRule_TryCutEdges(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edgesToBeCut'></a>
`edgesToBeCut` [MulticutInTrees.CountedDatastructures.CountedList&lt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;')  
The [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;') with all edges to be cut.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if [edgesToBeCut](LJdritJOapnEH2fH8bNSUg#MulticutInTrees_ReductionRules_ReductionRule_TryCutEdges(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edgesToBeCut 'MulticutInTrees.ReductionRules.ReductionRule.TryCutEdges(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;).edgesToBeCut') has any elements, [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [edgesToBeCut](LJdritJOapnEH2fH8bNSUg#MulticutInTrees_ReductionRules_ReductionRule_TryCutEdges(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edgesToBeCut 'MulticutInTrees.ReductionRules.ReductionRule.TryCutEdges(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;).edgesToBeCut') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
