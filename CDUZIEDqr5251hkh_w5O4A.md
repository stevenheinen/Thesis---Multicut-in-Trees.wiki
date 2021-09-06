#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules')
## IdleEdge Class
[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') that contracts edges that are not used by any [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s.  
            <br />  
            Rule: If there is a tree edge with no demand path passing through it, contract this edge.  
            
```csharp
public class IdleEdge : MulticutInTrees.ReductionRules.ReductionRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') &#129106; IdleEdge  
### Constructors

***
[IdleEdge(Graph, CountedCollection&lt;DemandPair&gt;, Algorithm, CountedDictionary&lt;Edge&lt;Node&gt;,CountedCollection&lt;DemandPair&gt;&gt;)](nWtsn6JL+sooIxlkQElJlw 'MulticutInTrees.ReductionRules.IdleEdge.IdleEdge(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Algorithms.Algorithm, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;,MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;&gt;)')

Constructor for [IdleEdge](CDUZIEDqr5251hkh_w5O4A 'MulticutInTrees.ReductionRules.IdleEdge').  
### Properties

***
[DemandPairsPerEdge](TdLqEZUKg0w2OyTl4BKBWQ 'MulticutInTrees.ReductionRules.IdleEdge.DemandPairsPerEdge')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s per edge.  
            
### Methods

***
[CanEdgeBeContracted(Edge&lt;Node&gt;)](9S+DOK3R_ic7guv87tmc+A 'MulticutInTrees.ReductionRules.IdleEdge.CanEdgeBeContracted(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;)')

Checks whether an edge can be contracted. This is the case when no demand pairs use this edge.  

***
[RunFirstIteration()](apjo2Ss1xP6mO9uFYLwFCw 'MulticutInTrees.ReductionRules.IdleEdge.RunFirstIteration()')

First iteration of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'). There is no information about last iterations available.  

***
[RunLaterIteration()](Y8dIkjwoR+2HLjXDq3iRiQ 'MulticutInTrees.ReductionRules.IdleEdge.RunLaterIteration()')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in a later iteration, with information about earlier modifications on the input.  

***
[TryApplyReductionRule(IEnumerable&lt;Edge&lt;Node&gt;&gt;)](sZCZqEBrH6ZX6iN5bwsthQ 'MulticutInTrees.ReductionRules.IdleEdge.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;)')

Try to apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on the edges in [edgesToCheck](sZCZqEBrH6ZX6iN5bwsthQ#MulticutInTrees_ReductionRules_IdleEdge_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edgesToCheck 'MulticutInTrees.ReductionRules.IdleEdge.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;).edgesToCheck').  
