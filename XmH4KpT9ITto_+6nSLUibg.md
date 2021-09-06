#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules')
## BidimensionalDominatingWingspan Class
Implementation of the Bidimensional Dominating Wingspan reduction rule.  
<br /><b>Rule:</b> If u is an L2-leaf of a caterpillar C with a wingspan W such that W ∩ C dominates at least k + 1 endpoint-disjoint demand pairs, then contract the edge connected to u.  
```csharp
public class BidimensionalDominatingWingspan : MulticutInTrees.ReductionRules.ReductionRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') &#129106; BidimensionalDominatingWingspan  
### Constructors

***
[BidimensionalDominatingWingspan(Graph, CountedCollection&lt;DemandPair&gt;, Algorithm, CountedDictionary&lt;Node,CountedCollection&lt;DemandPair&gt;&gt;, CountedDictionary&lt;Node,int&gt;, List&lt;Edge&lt;Node&gt;&gt;, int)](DnmnBGE8Jhbk1aApr2zEjw 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.BidimensionalDominatingWingspan(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Algorithms.Algorithm, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Node,MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;&gt;, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Node,int&gt;, System.Collections.Generic.List&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, int)')

Constructor for [BidimensionalDominatingWingspan](XmH4KpT9ITto_+6nSLUibg 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan').  
### Properties

***
[CaterpillarComponentPerNode](2p+vRWoX2VkUh+Txaf0Z3Q 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.CaterpillarComponentPerNode')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') with the identifier of the caterpillar component each [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') is part of, or -1 if it is not part of any caterpillar component.  
            

***
[DemandPairsPerNode](GvvFGGFeUrLAIIwawTxCnA 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.DemandPairsPerNode')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') per [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node').  
            

***
[MaxSolutionSize](wKApsNN6UG5W_KWTzygRoA 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.MaxSolutionSize')

The size the cutset is allowed to be.  

***
[PartialSolution](_CYD_BexgsmoQwhrZLotAw 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.PartialSolution')

The [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') of tuples of [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s that contains the already found part of the solution.  
### Methods

***
[ApplyReductionRule(Node)](oJMuaye5j8LINC8Y_QqNEg 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.ApplyReductionRule(MulticutInTrees.Graphs.Node)')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on a single [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node').  

***
[ComputeWingspanEndpoints(Node)](dBUP_vSyEan9ltCHrQQDbQ 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.ComputeWingspanEndpoints(MulticutInTrees.Graphs.Node)')

Compute the endpoints of the wingspan of [node](dBUP_vSyEan9ltCHrQQDbQ#MulticutInTrees_ReductionRules_BidimensionalDominatingWingspan_ComputeWingspanEndpoints(MulticutInTrees_Graphs_Node)_node 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.ComputeWingspanEndpoints(MulticutInTrees.Graphs.Node).node').  

***
[RunFirstIteration()](1_ma+L7xhrayY8Hi0+GF7Q 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.RunFirstIteration()')

First iteration of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'). There is no information about last iterations available.  

***
[RunLaterIteration()](riFusfb0fhusqBGooduYAg 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.RunLaterIteration()')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in a later iteration, with information about earlier modifications on the input.  

***
[SubcaterpillarOfWingspan(Node, Node, Node)](1lg2mHQxhwbJ9143F9TuDQ 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.SubcaterpillarOfWingspan(MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node)')

Computes all the nodes in the subcaterpillar of the wingspan of [node](1lg2mHQxhwbJ9143F9TuDQ#MulticutInTrees_ReductionRules_BidimensionalDominatingWingspan_SubcaterpillarOfWingspan(MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node_MulticutInTrees_Graphs_Node)_node 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.SubcaterpillarOfWingspan(MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node).node').  

***
[TryApplyReductionRule(IEnumerable&lt;Node&gt;)](GXA9Wollli2wZHztOczwPQ 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Node&gt;)')

Try to apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on all [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in [nodesToCheck](GXA9Wollli2wZHztOczwPQ#MulticutInTrees_ReductionRules_BidimensionalDominatingWingspan_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Node_)_nodesToCheck 'MulticutInTrees.ReductionRules.BidimensionalDominatingWingspan.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Node&gt;).nodesToCheck').  
<br /><b>NOTE:</b> This [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') is only applied on a single node per application!  
