#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules')
## UniqueDirection Class
[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') that contracts edges when all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s starting at a node go in the same direction.  
            <br /><b>Rule:</b> If all the demand paths starting at a leaf u have the same direction (for at least 2 edges), then contract the edge that is connected to u. If all the demand paths starting at an internal node u without leaves and degree 2 have the same direction (for at least 1 edge), then contract the edge e adjacent to u which does not belong to any demand path starting at u.  
            
```csharp
public class UniqueDirection : MulticutInTrees.ReductionRules.ReductionRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') &#129106; UniqueDirection  
### Constructors

***
[UniqueDirection(Graph, CountedCollection&lt;DemandPair&gt;, Algorithm, CountedDictionary&lt;Node,CountedCollection&lt;DemandPair&gt;&gt;, CountedDictionary&lt;Edge&lt;Node&gt;,CountedCollection&lt;DemandPair&gt;&gt;, bool)](zUGsezcIt1DLVzpMn+5B1g 'MulticutInTrees.ReductionRules.UniqueDirection.UniqueDirection(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Algorithms.Algorithm, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Node,MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;&gt;, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;,MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;&gt;, bool)')

Constructor for the [DominatedPath](umsoHJ2Eqq8pbIFLZ11Kgw 'MulticutInTrees.ReductionRules.DominatedPath') reduction rule.  
### Properties

***
[AllowLeafAttachedToInnerNode](HJkQkjdi1A8Mx1ApAb+y5w 'MulticutInTrees.ReductionRules.UniqueDirection.AllowLeafAttachedToInnerNode')

Whether the definition of inner node is "internal degree-2 vertex" (true) or "internal degree-2 vertex without leaves" (false).  

***
[DemandPairsPerEdge](otvKPnUeWFIATyTWVcKx1Q 'MulticutInTrees.ReductionRules.UniqueDirection.DemandPairsPerEdge')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s per edge.  
            

***
[DemandPairsPerNode](12jtZDLNbBfTEe8gU+7AGA 'MulticutInTrees.ReductionRules.UniqueDirection.DemandPairsPerNode')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s per [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node').  
            
### Methods

***
[CanContractNeighbouringEdge(Edge&lt;Node&gt;, HashSet&lt;Edge&lt;Node&gt;&gt;)](dskb0b_BKLGAk2X+DgD78g 'MulticutInTrees.ReductionRules.UniqueDirection.CanContractNeighbouringEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, System.Collections.Generic.HashSet&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;)')

Checks for a given edge whether it can be contracted. This is the case when it is not used by a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') whose all other edges will be contracted.  

***
[CheckApplicabilityInternalNode(Node, HashSet&lt;Edge&lt;Node&gt;&gt;)](vOmnS7MwyZgnoKEYyYtMRg 'MulticutInTrees.ReductionRules.UniqueDirection.CheckApplicabilityInternalNode(MulticutInTrees.Graphs.Node, System.Collections.Generic.HashSet&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;)')

Determine for a given internal [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') which edges can be contracted according to this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  

***
[CheckApplicabilityLeaf(Node, HashSet&lt;Edge&lt;Node&gt;&gt;)](goF+8otYYr8U8mVHBwnKMg 'MulticutInTrees.ReductionRules.UniqueDirection.CheckApplicabilityLeaf(MulticutInTrees.Graphs.Node, System.Collections.Generic.HashSet&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;)')

Determine for a given leaf [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') which edges can be contracted according to this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  

***
[CheckApplicabilityNode(Node, HashSet&lt;Edge&lt;Node&gt;&gt;)](sr_TBiZjopanGVZdjTBVhQ 'MulticutInTrees.ReductionRules.UniqueDirection.CheckApplicabilityNode(MulticutInTrees.Graphs.Node, System.Collections.Generic.HashSet&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;)')

Determine for a given [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') which edges can be contracted according to this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  

***
[DetermineCommonEdge(Node, CountedCollection&lt;DemandPair&gt;)](Z2lYBkpqdzRuXQkh1rtk7Q 'MulticutInTrees.ReductionRules.UniqueDirection.DetermineCommonEdge(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;)')

Determine the edge that all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that start at [node](Z2lYBkpqdzRuXQkh1rtk7Q#MulticutInTrees_ReductionRules_UniqueDirection_DetermineCommonEdge(MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair_)_node 'MulticutInTrees.ReductionRules.UniqueDirection.DetermineCommonEdge(MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).node') have in common, if it exists.  

***
[RunFirstIteration()](8EHzKiO3vpUy7m11Q5ZiDw 'MulticutInTrees.ReductionRules.UniqueDirection.RunFirstIteration()')

First iteration of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'). There is no information about last iterations available.  

***
[RunLaterIteration()](38r4DP1DcC7of7m2KH6IJg 'MulticutInTrees.ReductionRules.UniqueDirection.RunLaterIteration()')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in a later iteration, with information about earlier modifications on the input.  

***
[TryApplyReductionRule(IEnumerable&lt;Node&gt;)](CsSsF6WaI4lVgtCDDLC_pw 'MulticutInTrees.ReductionRules.UniqueDirection.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Node&gt;)')

Finds and contracts all edges that can be contracted by checking all [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in [nodesToCheck](CsSsF6WaI4lVgtCDDLC_pw#MulticutInTrees_ReductionRules_UniqueDirection_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Node_)_nodesToCheck 'MulticutInTrees.ReductionRules.UniqueDirection.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Node&gt;).nodesToCheck').  
