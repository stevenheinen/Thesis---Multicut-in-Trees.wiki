#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules').[GeneralisedDominatingWingspan](uQdmTM4Qm7cu+wuyHzSfGw 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan')
## GeneralisedDominatingWingspan.MinimalDPs(Node) Method
Find the minimal [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') going left and the minimal [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') going right from [node](80roylEbZ0VUiSoJYPjUKg#MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_MinimalDPs(MulticutInTrees_Graphs_Node)_node 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.MinimalDPs(MulticutInTrees.Graphs.Node).node').  
```csharp
private (MulticutInTrees.MulticutProblem.DemandPair,MulticutInTrees.MulticutProblem.DemandPair) MinimalDPs(MulticutInTrees.Graphs.Node node);
```
#### Parameters
<a name='MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_MinimalDPs(MulticutInTrees_Graphs_Node)_node'></a>
`node` [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')  
The [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') for which we want to knwo its minimal [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s.
  
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
The minimal [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') going left and the minimal [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') going right from [node](80roylEbZ0VUiSoJYPjUKg#MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_MinimalDPs(MulticutInTrees_Graphs_Node)_node 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.MinimalDPs(MulticutInTrees.Graphs.Node).node'), or [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null') if any of these cannot be found.
