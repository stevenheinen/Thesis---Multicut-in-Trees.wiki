#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules')
## OverloadedL3Leaves Class
Implementation of the Overloaded L3-Leaves [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  
<br /><b>Rule:</b> If there are k+1 demand pairs (v,u1), (v,u2), ..., (v,u(k+1)) such that nodes u1, ..., u(k+1) are all L3-leaves of an I3-node u, then remove all these demand paths and add a new demand path between v and u.  
```csharp
public class OverloadedL3Leaves : MulticutInTrees.ReductionRules.ReductionRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') &#129106; OverloadedL3Leaves  
### Constructors

***
[OverloadedL3Leaves(Graph, CountedCollection&lt;DemandPair&gt;, Algorithm, CountedDictionary&lt;Node,CountedCollection&lt;DemandPair&gt;&gt;, List&lt;Edge&lt;Node&gt;&gt;, int)](cHMtMMSr3u11XyjGDM4ygA 'MulticutInTrees.ReductionRules.OverloadedL3Leaves.OverloadedL3Leaves(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Algorithms.Algorithm, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Node,MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;&gt;, System.Collections.Generic.List&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, int)')

Constructor for [OverloadedL3Leaves](Ce8Fte+H29Bv+cweHVj_YA 'MulticutInTrees.ReductionRules.OverloadedL3Leaves').  
### Properties

***
[DemandPairsPerNode](a3qaWhiqJRyVnipg3rU9Vw 'MulticutInTrees.ReductionRules.OverloadedL3Leaves.DemandPairsPerNode')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') per [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node').  
            

***
[MaxSolutionSize](p8eIkBo+ePdr26tWOASQhg 'MulticutInTrees.ReductionRules.OverloadedL3Leaves.MaxSolutionSize')

The maximum size the solution is allowed to have.  

***
[PartialSolution](wUvTYWOBY0LwnamB2ZGALg 'MulticutInTrees.ReductionRules.OverloadedL3Leaves.PartialSolution')

The part of the solution that has been found thus far.  
### Methods

***
[FindOverloadedL3Leaves()](94bksZyesonTRVQCZXUXmg 'MulticutInTrees.ReductionRules.OverloadedL3Leaves.FindOverloadedL3Leaves()')

Determines the first group of L3-Leaves on which this reduction rule is applicable.  

***
[RunFirstIteration()](7amLvL9mMCJr8J6zUAQPAg 'MulticutInTrees.ReductionRules.OverloadedL3Leaves.RunFirstIteration()')

First iteration of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'). There is no information about last iterations available.  

***
[RunLaterIteration()](YrkPy_6vw2GZ3EGDOU1BXg 'MulticutInTrees.ReductionRules.OverloadedL3Leaves.RunLaterIteration()')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in a later iteration, with information about earlier modifications on the input.  
