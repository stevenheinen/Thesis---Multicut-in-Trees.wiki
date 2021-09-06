#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[GeneralisedDominatingWingspan](uQdmTM4Qm7cu+wuyHzSfGw 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan')
## GeneralisedDominatingWingspan.LeafCoversItsWingspan(Node, Node, DemandPair, DemandPair) Method
Checks whether the caterpillar component of a [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') is covered by that node given the extremities of the wingspan and the minimal [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s going left and right.  
```csharp
private bool LeafCoversItsWingspan(MulticutInTrees.Graphs.Node extremity1, MulticutInTrees.Graphs.Node extremity2, MulticutInTrees.MulticutProblem.DemandPair leftDP, MulticutInTrees.MulticutProblem.DemandPair rightDP);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_LeafCoversItsWingspan(MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_DemandPair)_extremity1'></a>
`extremity1` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
One of the extremities of the wingspan.
  
<a name='MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_LeafCoversItsWingspan(MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_DemandPair)_extremity2'></a>
`extremity2` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The other extremity of the wingspan.
  
<a name='MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_LeafCoversItsWingspan(MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_DemandPair)_leftDP'></a>
`leftDP` [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')  
The minimal [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') going left.
  
<a name='MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_LeafCoversItsWingspan(MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_DemandPair)_rightDP'></a>
`rightDP` [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')  
The minimal [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') going right.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
[true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') if the caterpillar component between [extremity1](6hveKTOG2I_3CFZ1XewS8g#MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_LeafCoversItsWingspan(MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_DemandPair)_extremity1 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.LeafCoversItsWingspan(MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.DemandPair).extremity1') and [extremity2](6hveKTOG2I_3CFZ1XewS8g#MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_LeafCoversItsWingspan(MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_DemandPair)_extremity2 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.LeafCoversItsWingspan(MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.DemandPair).extremity2') is coverd by [leftDP](6hveKTOG2I_3CFZ1XewS8g#MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_LeafCoversItsWingspan(MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_DemandPair)_leftDP 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.LeafCoversItsWingspan(MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.DemandPair).leftDP') and [rightDP](6hveKTOG2I_3CFZ1XewS8g#MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_LeafCoversItsWingspan(MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_MulticutProblem_DemandPair_MulticutInTrees_MulticutProblem_DemandPair)_rightDP 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.LeafCoversItsWingspan(MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.DemandPair).rightDP'), [false](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') otherwise.
