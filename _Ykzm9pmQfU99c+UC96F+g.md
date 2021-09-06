#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules')
## DisjointPaths Class
Implementation of the Disjoint Paths reduction rule.  
<br /><b>Rule:</b> If there are more than k pairwise edge-disjoint demand paths, then there is no solution with parameter value k.  
```csharp
public class DisjointPaths : MulticutInTrees.ReductionRules.ReductionRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') &#129106; DisjointPaths  
### Constructors

***
[DisjointPaths(Graph, CountedCollection&lt;DemandPair&gt;, Algorithm, List&lt;Edge&lt;Node&gt;&gt;, int)](s_mbZBB4L43O13M8ed5TSA 'MulticutInTrees.ReductionRules.DisjointPaths.DisjointPaths(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Algorithms.Algorithm, System.Collections.Generic.List&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, int)')

Constructor for the [DisjointPaths](_Ykzm9pmQfU99c+UC96F+g 'MulticutInTrees.ReductionRules.DisjointPaths') reduction rule.  
### Properties

***
[MaxSolutionSize](RlBVdVFZWXF9JgvuaXbGtA 'MulticutInTrees.ReductionRules.DisjointPaths.MaxSolutionSize')

The maximum size the solution is allowed to have.  

***
[PartialSolution](KBKMjumlsevIvmBrz0RCgw 'MulticutInTrees.ReductionRules.DisjointPaths.PartialSolution')

The part of the solution that has been found thus far.  
### Methods

***
[DisjointPathsGreaterThanK()](MHbM3JzDs1nPybxM1AbMzg 'MulticutInTrees.ReductionRules.DisjointPaths.DisjointPathsGreaterThanK()')

Returns whether the current number of edge-disjoint demand pairs in the instance is larger than what can be added to the solution.  

***
[RunFirstIteration()](Qhv1PrrhelZl2npYk_K32A 'MulticutInTrees.ReductionRules.DisjointPaths.RunFirstIteration()')

First iteration of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'). There is no information about last iterations available.  

***
[RunLaterIteration()](GqMwEOyFerAI3DSuLW3CcA 'MulticutInTrees.ReductionRules.DisjointPaths.RunLaterIteration()')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in a later iteration, with information about earlier modifications on the input.  
