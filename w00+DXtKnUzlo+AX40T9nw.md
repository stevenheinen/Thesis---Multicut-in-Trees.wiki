#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules')
## ReductionRule Class
Abstract class to be used as baseclass for each reduction rule.  
```csharp
public abstract class ReductionRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ReductionRule  

Derived  
&#8627; [BidimensionalDominatingWingspan](XmH4KpT9ITto_+6nSLUibg 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan')  
&#8627; [CommonFactor](+xi3viUw4T1llu1LDu8QpA 'MulticutInTrees.ReductionRules.CommonFactor')  
&#8627; [DisjointPaths](_Ykzm9pmQfU99c+UC96F+g 'MulticutInTrees.ReductionRules.DisjointPaths')  
&#8627; [DominatedEdge](cSbKBFJeSUz08mQngMpoHQ 'MulticutInTrees.ReductionRules.DominatedEdge')  
&#8627; [DominatedPath](umsoHJ2Eqq8pbIFLZ11Kgw 'MulticutInTrees.ReductionRules.DominatedPath')  
&#8627; [GeneralisedDominatingWingspan](uQdmTM4Qm7cu+wuyHzSfGw 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan')  
&#8627; [IdleEdge](CDUZIEDqr5251hkh_w5O4A 'MulticutInTrees.ReductionRules.IdleEdge')  
&#8627; [OverloadedCaterpillar](jRI6KYMDcanY9uoWjIwc4Q 'MulticutInTrees.ReductionRules.OverloadedCaterpillar')  
&#8627; [OverloadedEdge](yMH56WbTlPr3R_F+xIpVww 'MulticutInTrees.ReductionRules.OverloadedEdge')  
&#8627; [OverloadedL3Leaves](Ce8Fte+H29Bv+cweHVj_YA 'MulticutInTrees.ReductionRules.OverloadedL3Leaves')  
&#8627; [UniqueDirection](4bN++fD6+sA9znsqlE88uQ 'MulticutInTrees.ReductionRules.UniqueDirection')  
&#8627; [UnitPath](BEoGvx11JTxhGL0scGsCKw 'MulticutInTrees.ReductionRules.UnitPath')  
### Constructors

***
[ReductionRule(Graph, CountedCollection&lt;DemandPair&gt;, Algorithm, bool)](u15MquEuHOwACsUFR_8mQw 'MulticutInTrees.ReductionRules.ReductionRule.ReductionRule(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Algorithms.Algorithm, bool)')

Constructor for a [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  
### Properties

***
[Algorithm](rVVRGD5OfSxfGx5ggHCSxg 'MulticutInTrees.ReductionRules.ReductionRule.Algorithm')

The [Algorithm](rVVRGD5OfSxfGx5ggHCSxg 'MulticutInTrees.ReductionRules.ReductionRule.Algorithm') this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') is used by.  

***
[DemandPairs](BwGCRfCwUStZu3moEnAKOA 'MulticutInTrees.ReductionRules.ReductionRule.DemandPairs')

The [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.  

***
[HasRun](iHgrEnK+zXvb8wVmvPcARQ 'MulticutInTrees.ReductionRules.ReductionRule.HasRun')

Keeps track of whether this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') has run at least once.  

***
[LastChangedDemandPairs](rsJ7tQKMpdwGljAe0unojw 'MulticutInTrees.ReductionRules.ReductionRule.LastChangedDemandPairs')

A [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;') of tuples of changed edges for a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') and the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') itself.  

***
[LastContractedEdges](orBOWywcfcP4JqeKy4XtnQ 'MulticutInTrees.ReductionRules.ReductionRule.LastContractedEdges')

A [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;') of all edges that were removed in the last iteration, their contracted nodes, and the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s on the contracted edge.  

***
[LastRemovedDemandPairs](9b234YXz9sykdszV+sOAsQ 'MulticutInTrees.ReductionRules.ReductionRule.LastRemovedDemandPairs')

A [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;') of all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that were removed in the last iteration.  

***
[Measurements](vWL5sKyejNVZr4IW0VWBOQ 'MulticutInTrees.ReductionRules.ReductionRule.Measurements')

The [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') used to measure the performance of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  

***
[MockCounter](VQHpahSu510U5XSGeKNNAA 'MulticutInTrees.ReductionRules.ReductionRule.MockCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that can be used for operations that should not impact performance.  
            

***
[Tree](XJWsLQHRn1jNqv_ygb05zA 'MulticutInTrees.ReductionRules.ReductionRule.Tree')

The input [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;').  

***
[TrueMeansInfeasibleInstance](HClFr4tkqksK6aEOh9XKLg 'MulticutInTrees.ReductionRules.ReductionRule.TrueMeansInfeasibleInstance')

If a [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') returns [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool') when it is checked for applicability, and this value is also [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool'), we have an instance that cannot be solved.  
### Methods

***
[RunFirstIteration()](jwYnGQHxDfsGh2HNDOMeuA 'MulticutInTrees.ReductionRules.ReductionRule.RunFirstIteration()')

First iteration of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'). There is no information about last iterations available.  

***
[RunLaterIteration()](nhXRaBqvQJGcwYKg2kbnwQ 'MulticutInTrees.ReductionRules.ReductionRule.RunLaterIteration()')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in a later iteration, with information about earlier modifications on the input.  

***
[TryContractEdges(CountedList&lt;Edge&lt;Node&gt;&gt;)](5G9Q5y9AMAIX9UvC0KKwVg 'MulticutInTrees.ReductionRules.ReductionRule.TryContractEdges(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;)')

Contract all edges in [edgesToBeContracted](5G9Q5y9AMAIX9UvC0KKwVg#MulticutInTrees_ReductionRules_ReductionRule_TryContractEdges(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edgesToBeContracted 'MulticutInTrees.ReductionRules.ReductionRule.TryContractEdges(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;).edgesToBeContracted').  

***
[TryCutEdges(CountedList&lt;Edge&lt;Node&gt;&gt;)](LJdritJOapnEH2fH8bNSUg 'MulticutInTrees.ReductionRules.ReductionRule.TryCutEdges(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;)')

Cut all edges in [edgesToBeCut](LJdritJOapnEH2fH8bNSUg#MulticutInTrees_ReductionRules_ReductionRule_TryCutEdges(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edgesToBeCut 'MulticutInTrees.ReductionRules.ReductionRule.TryCutEdges(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;).edgesToBeCut').  

***
[TryRemoveDemandPairs(CountedList&lt;DemandPair&gt;)](joPuZrX1M7Xp0WICuYsZjA 'MulticutInTrees.ReductionRules.ReductionRule.TryRemoveDemandPairs(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;)')

Remove all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in [pairsToBeRemoved](joPuZrX1M7Xp0WICuYsZjA#MulticutInTrees_ReductionRules_ReductionRule_TryRemoveDemandPairs(MulticutInTrees_CountedDatastructures_CountedList_MulticutInTrees_MulticutProblem_DemandPair_)_pairsToBeRemoved 'MulticutInTrees.ReductionRules.ReductionRule.TryRemoveDemandPairs(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).pairsToBeRemoved').  
