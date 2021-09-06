#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules')
## OverloadedCaterpillar Class
Implementation of the Overloaded Caterpillar [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule').  
<br /><b>Rule:</b> If there are k+1 demand pairs (v,u1), (v,u2), ..., (v,u(k+1)) such that nodes u1, ..., u(k+1) belong to the same caterpillar component that does not contain v, then (one of) the longest of these demand paths can be deleted.  
```csharp
public class OverloadedCaterpillar : MulticutInTrees.ReductionRules.ReductionRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') &#129106; OverloadedCaterpillar  
### Constructors

***
[OverloadedCaterpillar(Graph, CountedCollection&lt;DemandPair&gt;, Algorithm, CountedDictionary&lt;Node,CountedCollection&lt;DemandPair&gt;&gt;, CountedDictionary&lt;Node,int&gt;, List&lt;Edge&lt;Node&gt;&gt;, int)](UdQ1s5ILqoJ82hdXdH1srg 'MulticutInTrees.ReductionRules.OverloadedCaterpillar.OverloadedCaterpillar(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Algorithms.Algorithm, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Node,MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;&gt;, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Node,int&gt;, System.Collections.Generic.List&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, int)')

Constructor for [OverloadedCaterpillar](jRI6KYMDcanY9uoWjIwc4Q 'MulticutInTrees.ReductionRules.OverloadedCaterpillar').  
### Properties

***
[CaterpillarComponentPerNode](uNYPjK00qFuUr2fId67KLA 'MulticutInTrees.ReductionRules.OverloadedCaterpillar.CaterpillarComponentPerNode')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') with the identifier of the caterpillar component each [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') is part of, or -1 if it is not part of any caterpillar component.  
            

***
[DemandPairsPerNode](B0N6Kdgg+H6l7HsIsk82Rg 'MulticutInTrees.ReductionRules.OverloadedCaterpillar.DemandPairsPerNode')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') per [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node').  
            

***
[MaxSolutionSize](jf6Tpqcqmdecdl4ilmpCNw 'MulticutInTrees.ReductionRules.OverloadedCaterpillar.MaxSolutionSize')

The maximum size the solution is allowed to have.  

***
[PartialSolution](THepAu4Y1cb7lv217KSOsg 'MulticutInTrees.ReductionRules.OverloadedCaterpillar.PartialSolution')

The part of the solution that has been found thus far.  
### Methods

***
[DeterminePairToBeDeleted()](gkNyu+X+mZ0qtzj+5J+l3A 'MulticutInTrees.ReductionRules.OverloadedCaterpillar.DeterminePairToBeDeleted()')

Determine the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') that can be deleted. A [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') can be deleted when there are at least k+1 [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s starting at a node v and going to nodes in the same caterpillar component that does not contain v. We delete the longest of these paths.  

***
[RunFirstIteration()](s+5YbkCj06VVqjwABC0jnA 'MulticutInTrees.ReductionRules.OverloadedCaterpillar.RunFirstIteration()')

First iteration of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'). There is no information about last iterations available.  

***
[RunLaterIteration()](NtjBFjiQnhy7eJku11I4tg 'MulticutInTrees.ReductionRules.OverloadedCaterpillar.RunLaterIteration()')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in a later iteration, with information about earlier modifications on the input.  
