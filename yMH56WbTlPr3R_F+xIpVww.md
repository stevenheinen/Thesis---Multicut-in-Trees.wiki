#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules')
## OverloadedEdge Class
Implementation of the Overloaded Edge [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  
<br /><b>Rule:</b> If more than k length-two demand paths pass through an edge e, then cut e.  
```csharp
public class OverloadedEdge : MulticutInTrees.ReductionRules.ReductionRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') &#129106; OverloadedEdge  
### Constructors

***
[OverloadedEdge(Graph, CountedCollection&lt;DemandPair&gt;, Algorithm, List&lt;Edge&lt;Node&gt;&gt;, int)](IYgfrrRcbKxkW8+FKAOCfg 'MulticutInTrees.ReductionRules.OverloadedEdge.OverloadedEdge(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Algorithms.Algorithm, System.Collections.Generic.List&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, int)')

Constructor for the [OverloadedEdge](yMH56WbTlPr3R_F+xIpVww 'MulticutInTrees.ReductionRules.OverloadedEdge') reduction rule.  
### Properties

***
[MaxSolutionSize](YLRPpzsm+cmC0B9Cj+VvcQ 'MulticutInTrees.ReductionRules.OverloadedEdge.MaxSolutionSize')

The maximum size the solution is allowed to have.  

***
[PartialSolution](spT9eQ0ML_jSrxcQ8wVGeg 'MulticutInTrees.ReductionRules.OverloadedEdge.PartialSolution')

The part of the solution that has been found thus far.  
### Methods

***
[RunFirstIteration()](jjTeLa4oBDzGiv7W1dzQKQ 'MulticutInTrees.ReductionRules.OverloadedEdge.RunFirstIteration()')

First iteration of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'). There is no information about last iterations available.  

***
[RunLaterIteration()](9x1a7k1nGywfa5YpgnU1hw 'MulticutInTrees.ReductionRules.OverloadedEdge.RunLaterIteration()')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in a later iteration, with information about earlier modifications on the input.  

***
[TryApplyReductionRule(IEnumerable&lt;DemandPair&gt;)](GmrBN1Uy4AHYyG7H2cQCpQ 'MulticutInTrees.ReductionRules.OverloadedEdge.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;)')

Try to apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in [demandPairsToCheck](GmrBN1Uy4AHYyG7H2cQCpQ#MulticutInTrees_ReductionRules_OverloadedEdge_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_demandPairsToCheck 'MulticutInTrees.ReductionRules.OverloadedEdge.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).demandPairsToCheck').  
