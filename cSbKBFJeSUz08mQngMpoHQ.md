#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules')
## DominatedEdge Class
[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') that contracts an edge if all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s whose path go over this edge also go over another edge.  
            <br />  
            Rule: If all demand paths that pass through edge e_1 also pass through edge e_2, then contract e_1.  
            
```csharp
public class DominatedEdge : MulticutInTrees.ReductionRules.ReductionRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') &#129106; DominatedEdge  
### Constructors

***
[DominatedEdge(Graph, CountedCollection&lt;DemandPair&gt;, Algorithm, CountedDictionary&lt;Edge&lt;Node&gt;,CountedCollection&lt;DemandPair&gt;&gt;)](_Dz2vQkBtT+if8ZvfaVrjA 'MulticutInTrees.ReductionRules.DominatedEdge.DominatedEdge(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Algorithms.Algorithm, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;,MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;&gt;)')

Constructor for [DominatedEdge](cSbKBFJeSUz08mQngMpoHQ 'MulticutInTrees.ReductionRules.DominatedEdge').  
### Properties

***
[DemandPairsPerEdge](UX1JM6A+t9L+jzVMVwZqAg 'MulticutInTrees.ReductionRules.DominatedEdge.DemandPairsPerEdge')

A [CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') with [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')s as key and a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s as value.  
The value is all the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s whose path passes through the key.  
### Methods

***
[AllDemandPairsPassThroughAnotherEdge(Edge&lt;Node&gt;, Edge&lt;Node&gt;)](iGuIgBg_963DwfSLWjaVQA 'MulticutInTrees.ReductionRules.DominatedEdge.AllDemandPairsPassThroughAnotherEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;)')

Checks whether we can contract [contractEdge](iGuIgBg_963DwfSLWjaVQA#MulticutInTrees_ReductionRules_DominatedEdge_AllDemandPairsPassThroughAnotherEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_contractEdge 'MulticutInTrees.ReductionRules.DominatedEdge.AllDemandPairsPassThroughAnotherEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;).contractEdge'). We can do this if all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s passing through it also pass through [otherEdge](iGuIgBg_963DwfSLWjaVQA#MulticutInTrees_ReductionRules_DominatedEdge_AllDemandPairsPassThroughAnotherEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_otherEdge 'MulticutInTrees.ReductionRules.DominatedEdge.AllDemandPairsPassThroughAnotherEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;).otherEdge').  

***
[FindEdgesOnShortestDemandPathThroughEdge(Edge&lt;Node&gt;)](9FhoODE45f7Ysq1HjlC7cQ 'MulticutInTrees.ReductionRules.DominatedEdge.FindEdgesOnShortestDemandPathThroughEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;)')

Finds all edges that are on the shortest [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') through [edge](9FhoODE45f7Ysq1HjlC7cQ#MulticutInTrees_ReductionRules_DominatedEdge_FindEdgesOnShortestDemandPathThroughEdge(MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_edge 'MulticutInTrees.ReductionRules.DominatedEdge.FindEdgesOnShortestDemandPathThroughEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;).edge').  

***
[RunFirstIteration()](7UsZzkddzkyAp9wDBVJoTg 'MulticutInTrees.ReductionRules.DominatedEdge.RunFirstIteration()')

First iteration of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'). There is no information about last iterations available.  

***
[RunLaterIteration()](R7AEQr+tlRrhjRGWg+B4wQ 'MulticutInTrees.ReductionRules.DominatedEdge.RunLaterIteration()')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in a later iteration, with information about earlier modifications on the input.  

***
[TryApplyReductionRule(IEnumerable&lt;Edge&lt;Node&gt;&gt;)](0OaM6FMlbprGF4l+MqnMSQ 'MulticutInTrees.ReductionRules.DominatedEdge.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;)')

Try to apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on the edges in [edgesToCheck](0OaM6FMlbprGF4l+MqnMSQ#MulticutInTrees_ReductionRules_DominatedEdge_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_edgesToCheck 'MulticutInTrees.ReductionRules.DominatedEdge.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;).edgesToCheck').  
