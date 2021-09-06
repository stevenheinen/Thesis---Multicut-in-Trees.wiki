#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules')
## CommonFactor Class
[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') that removes [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s when they intersect enough other [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s to be automatically separated.  
            <br /><b>Rule:</b> Let P0 be a demand path. If k + 1 demand paths P1, ..., P(k + 1) different from P0 but intersecting P0 are such that for every i != j, the common factor of Pi and Pj is a subset of P0, i.e. (Pi ∩ Pj) ⊆ P0, then delete P0 from the set of demand paths.  
            
```csharp
public class CommonFactor : MulticutInTrees.ReductionRules.ReductionRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') &#129106; CommonFactor  
### Constructors

***
[CommonFactor(Graph, CountedCollection&lt;DemandPair&gt;, Algorithm, CountedDictionary&lt;Edge&lt;Node&gt;,CountedCollection&lt;DemandPair&gt;&gt;, CountedDictionary&lt;Node,CountedCollection&lt;DemandPair&gt;&gt;, List&lt;Edge&lt;Node&gt;&gt;, int)](9_gyt+_hIhl86yxm4dkyvQ 'MulticutInTrees.ReductionRules.CommonFactor.CommonFactor(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Algorithms.Algorithm, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;,MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;&gt;, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Node,MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;&gt;, System.Collections.Generic.List&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, int)')

Constructor for [CommonFactor](+xi3viUw4T1llu1LDu8QpA 'MulticutInTrees.ReductionRules.CommonFactor').  
### Properties

***
[DemandPairsPerEdge](4h5zccI7FSB8CizLxo4c1A 'MulticutInTrees.ReductionRules.CommonFactor.DemandPairsPerEdge')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') per [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;').  
            

***
[DemandPairsPerNode](ymEgHQaKsH0Qw7xVi4EVuA 'MulticutInTrees.ReductionRules.CommonFactor.DemandPairsPerNode')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') per [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node').  
            

***
[MaxSolutionSize](Eobe7QlIeVVJXIoKFWgZsw 'MulticutInTrees.ReductionRules.CommonFactor.MaxSolutionSize')

The maximum size the solution is allowed to have.  

***
[PartialSolution](u5x+_UIRPoYCC3YXza28Iw 'MulticutInTrees.ReductionRules.CommonFactor.PartialSolution')

The part of the solution that has been found thus far.  
### Methods

***
[CheckApplicability(IEnumerable&lt;DemandPair&gt;)](X9_wfusAf5VVu4wc2gor7w 'MulticutInTrees.ReductionRules.CommonFactor.CheckApplicability(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;)')

Checks whether this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') is applicable on any of the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in [demandPairsToCheck](X9_wfusAf5VVu4wc2gor7w#MulticutInTrees_ReductionRules_CommonFactor_CheckApplicability(System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_demandPairsToCheck 'MulticutInTrees.ReductionRules.CommonFactor.CheckApplicability(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).demandPairsToCheck'), and applies it.  

***
[CheckApplicabilitySinglePair(DemandPair)](Pq3jdbMITsjwPYADOHbP+Q 'MulticutInTrees.ReductionRules.CommonFactor.CheckApplicabilitySinglePair(MulticutInTrees.MulticutProblem.DemandPair)')

Create the matching graph for the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[p0](Pq3jdbMITsjwPYADOHbP+Q#MulticutInTrees_ReductionRules_CommonFactor_CheckApplicabilitySinglePair(MulticutInTrees_MulticutProblem_DemandPair)_p0 'MulticutInTrees.ReductionRules.CommonFactor.CheckApplicabilitySinglePair(MulticutInTrees.MulticutProblem.DemandPair).p0') and check whether it has a matching of sufficient size.  

***
[FindEdgesForMatchingGraph(IEnumerable&lt;Edge&lt;Node&gt;&gt;)](B2jB4+wlgIl9f9HRbMP5kA 'MulticutInTrees.ReductionRules.CommonFactor.FindEdgesForMatchingGraph(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;)')

Find the set of edges in the matching graph. An edge exists between two vertices if there is a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') that goes through both edges the vertices represent.  

***
[FindSetY(DemandPair, HashSet&lt;Edge&lt;Node&gt;&gt;, HashSet&lt;DemandPair&gt;)](dMUfK35IlYBSHkRAFQ_7vg 'MulticutInTrees.ReductionRules.CommonFactor.FindSetY(MulticutInTrees.MulticutProblem.DemandPair, System.Collections.Generic.HashSet&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, System.Collections.Generic.HashSet&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;)')

Find the set Y: the set of edges in Z, such that there starts a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') at a node on P_0 that goes through this edge.  

***
[FindSetZ(DemandPair, HashSet&lt;DemandPair&gt;)](NwYoIrr4Zsd8TGhGIpWx+A 'MulticutInTrees.ReductionRules.CommonFactor.FindSetZ(MulticutInTrees.MulticutProblem.DemandPair, System.Collections.Generic.HashSet&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;)')

Find the set of edges Z: the edges that share an endpoint with a node on [p0](NwYoIrr4Zsd8TGhGIpWx+A#MulticutInTrees_ReductionRules_CommonFactor_FindSetZ(MulticutInTrees_MulticutProblem_DemandPair_System_Collections_Generic_HashSet_MulticutInTrees_MulticutProblem_DemandPair_)_p0 'MulticutInTrees.ReductionRules.CommonFactor.FindSetZ(MulticutInTrees.MulticutProblem.DemandPair, System.Collections.Generic.HashSet&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).p0'), but do not lie on [p0](NwYoIrr4Zsd8TGhGIpWx+A#MulticutInTrees_ReductionRules_CommonFactor_FindSetZ(MulticutInTrees_MulticutProblem_DemandPair_System_Collections_Generic_HashSet_MulticutInTrees_MulticutProblem_DemandPair_)_p0 'MulticutInTrees.ReductionRules.CommonFactor.FindSetZ(MulticutInTrees.MulticutProblem.DemandPair, System.Collections.Generic.HashSet&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).p0') itself. Also computes the set [dps](NwYoIrr4Zsd8TGhGIpWx+A#MulticutInTrees_ReductionRules_CommonFactor_FindSetZ(MulticutInTrees_MulticutProblem_DemandPair_System_Collections_Generic_HashSet_MulticutInTrees_MulticutProblem_DemandPair_)_dps 'MulticutInTrees.ReductionRules.CommonFactor.FindSetZ(MulticutInTrees.MulticutProblem.DemandPair, System.Collections.Generic.HashSet&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).dps') with [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that start at a node on [p0](NwYoIrr4Zsd8TGhGIpWx+A#MulticutInTrees_ReductionRules_CommonFactor_FindSetZ(MulticutInTrees_MulticutProblem_DemandPair_System_Collections_Generic_HashSet_MulticutInTrees_MulticutProblem_DemandPair_)_p0 'MulticutInTrees.ReductionRules.CommonFactor.FindSetZ(MulticutInTrees.MulticutProblem.DemandPair, System.Collections.Generic.HashSet&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).p0').  

***
[GetIntersectionKey(Edge&lt;Node&gt;, Edge&lt;Node&gt;)](8Z8OVgiTVwFv6HmWq_XRnQ 'MulticutInTrees.ReductionRules.CommonFactor.GetIntersectionKey(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;)')

Uses the [MulticutInTrees.Graphs.AbstractNode&lt;&gt;.ID](https://docs.microsoft.com/en-us/dotnet/api/MulticutInTrees.Graphs.AbstractNode-1.ID 'MulticutInTrees.Graphs.AbstractNode`1.ID') of the endpoints of [e1](8Z8OVgiTVwFv6HmWq_XRnQ#MulticutInTrees_ReductionRules_CommonFactor_GetIntersectionKey(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_e1 'MulticutInTrees.ReductionRules.CommonFactor.GetIntersectionKey(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;).e1') and [e2](8Z8OVgiTVwFv6HmWq_XRnQ#MulticutInTrees_ReductionRules_CommonFactor_GetIntersectionKey(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_e2 'MulticutInTrees.ReductionRules.CommonFactor.GetIntersectionKey(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;).e2') to sort [e1](8Z8OVgiTVwFv6HmWq_XRnQ#MulticutInTrees_ReductionRules_CommonFactor_GetIntersectionKey(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_e1 'MulticutInTrees.ReductionRules.CommonFactor.GetIntersectionKey(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;).e1') and [e2](8Z8OVgiTVwFv6HmWq_XRnQ#MulticutInTrees_ReductionRules_CommonFactor_GetIntersectionKey(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_e2 'MulticutInTrees.ReductionRules.CommonFactor.GetIntersectionKey(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;).e2') in order to be used as key.  

***
[RunFirstIteration()](Dymwda19AAVqY_LFDbNcVA 'MulticutInTrees.ReductionRules.CommonFactor.RunFirstIteration()')

First iteration of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'). There is no information about last iterations available.  

***
[RunLaterIteration()](am7_RnZFTTsWz_IR1JICQw 'MulticutInTrees.ReductionRules.CommonFactor.RunLaterIteration()')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in a later iteration, with information about earlier modifications on the input.  
