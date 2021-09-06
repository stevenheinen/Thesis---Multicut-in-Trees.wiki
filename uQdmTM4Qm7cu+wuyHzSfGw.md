#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules')
## GeneralisedDominatingWingspan Class
Implementation of the Generalised Dominating Wingspan reduction rule.  
<br /><b>Rule:</b> Assume that u is an L2-leaf of the caterpillar C, and that u covers C. Assume that for every closest neighbour v of u in A(u), there exist k+1 endpoint-disjoint demand paths between a node lying toward b(u) from u and a node toward v from a(u). Then we contract the edge connected to u.  
```csharp
public class GeneralisedDominatingWingspan : MulticutInTrees.ReductionRules.ReductionRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') &#129106; GeneralisedDominatingWingspan  
### Constructors

***
[GeneralisedDominatingWingspan(Graph, CountedCollection&lt;DemandPair&gt;, Algorithm, CountedDictionary&lt;Node,CountedCollection&lt;DemandPair&gt;&gt;, CountedDictionary&lt;Node,int&gt;, List&lt;Edge&lt;Node&gt;&gt;, int)](rMmU3sSRsbqID7d21YBzhA 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.GeneralisedDominatingWingspan(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Algorithms.Algorithm, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Node,MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;&gt;, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Node,int&gt;, System.Collections.Generic.List&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, int)')

Constructor for [GeneralisedDominatingWingspan](uQdmTM4Qm7cu+wuyHzSfGw 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan').  
### Properties

***
[CaterpillarComponentPerNode](I8T5zpW117RDeIbAUyYS1Q 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.CaterpillarComponentPerNode')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') with the identifier of the caterpillar component each [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') is part of, or -1 if it is not part of any caterpillar component.  
            

***
[DemandPairsPerNode](+BrPadXop3xMWaHs1CLVrw 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.DemandPairsPerNode')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') per [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node').  
            

***
[MaxSolutionSize](xVfJRJv+zRUaXfSelRFWuw 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.MaxSolutionSize')

The size the cutset is allowed to be.  

***
[PartialSolution](7AwNkgvpAvmXkzbewaCpRQ 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.PartialSolution')

The [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') of tuples of [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s that contains the already found part of the solution.  
### Methods

***
[ApplyReductionRule(Node)](khRKJEE1loK8+aJUKKovnw 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.ApplyReductionRule(MulticutInTrees.Graphs.Node)')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on a single [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node').  

***
[ComputeExtremities(Node)](n5dHyWP1JbzvIzbLO7hy4w 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.ComputeExtremities(MulticutInTrees.Graphs.Node)')

Find the extremities of the caterpillar component [node](n5dHyWP1JbzvIzbLO7hy4w#MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_ComputeExtremities(MulticutInTrees_Graphs_Node)_node 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.ComputeExtremities(MulticutInTrees.Graphs.Node).node') belongs to.  

***
[CreateGraphAndComputeMatching(IEnumerable&lt;Node&gt;, IEnumerable&lt;DemandPair&gt;)](gHj+Q4TXy9hHYsmF8U4pIQ 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.CreateGraphAndComputeMatching(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Node&gt;, System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;)')

Create a [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') with a node for each element in [allNodes](gHj+Q4TXy9hHYsmF8U4pIQ#MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_CreateGraphAndComputeMatching(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Node__System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_allNodes 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.CreateGraphAndComputeMatching(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Node&gt;, System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).allNodes') nodes and an edge for each element in [dpsInMatching](gHj+Q4TXy9hHYsmF8U4pIQ#MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_CreateGraphAndComputeMatching(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Node__System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_dpsInMatching 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.CreateGraphAndComputeMatching(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Node&gt;, System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).dpsInMatching'), and perform a matching on it.  

***
[LeafCoversItsWingspan(Node, Node, DemandPair, DemandPair)](6hveKTOG2I_3CFZ1XewS8g 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.LeafCoversItsWingspan(MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.DemandPair)')

Checks whether the caterpillar component of a [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') is covered by that node given the extremities of the wingspan and the minimal [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s going left and right.  

***
[MinimalDPs(Node)](80roylEbZ0VUiSoJYPjUKg 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.MinimalDPs(MulticutInTrees.Graphs.Node)')

Find the minimal [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') going left and the minimal [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') going right from [node](80roylEbZ0VUiSoJYPjUKg#MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_MinimalDPs(MulticutInTrees_Graphs_Node)_node 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.MinimalDPs(MulticutInTrees.Graphs.Node).node').  

***
[RunFirstIteration()](gcOUma80I_fADRpGAv7+Ig 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.RunFirstIteration()')

First iteration of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'). There is no information about last iterations available.  

***
[RunLaterIteration()](OhVyxw64XxxBtMOEGgKdwQ 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.RunLaterIteration()')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in a later iteration, with information about earlier modifications on the input.  

***
[TryApplyReductionRule(IEnumerable&lt;Node&gt;)](ZeyMrlW5ctjRUEOcfWK1tQ 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Node&gt;)')

Try to apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on all [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s in [nodesToCheck](ZeyMrlW5ctjRUEOcfWK1tQ#MulticutInTrees_ReductionRules_GeneralisedDominatingWingspan_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Node_)_nodesToCheck 'MulticutInTrees.ReductionRules.GeneralisedDominatingWingspan.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Node&gt;).nodesToCheck').  
<br /><b>NOTE:</b> This [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') is only applied on a single node per application!  
