#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules')
## DominatedPath Class
[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') that gets rid of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s with a path that is a superset of the path of another [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  
            <br />  
            Rule: If Pi is a subset of Pj for two distinct demand pairs Pi, Pj, then delete Pj.  
            
```csharp
public class DominatedPath : MulticutInTrees.ReductionRules.ReductionRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') &#129106; DominatedPath  
### Constructors

***
[DominatedPath(Graph, CountedCollection&lt;DemandPair&gt;, Algorithm, CountedDictionary&lt;Edge&lt;Node&gt;,CountedCollection&lt;DemandPair&gt;&gt;)](qJJjGcGflOX_p2LpOCs6nw 'MulticutInTrees.ReductionRules.DominatedPath.DominatedPath(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Algorithms.Algorithm, MulticutInTrees.CountedDatastructures.CountedDictionary&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;,MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;&gt;)')

Constructor for the [DominatedPath](umsoHJ2Eqq8pbIFLZ11Kgw 'MulticutInTrees.ReductionRules.DominatedPath') reduction rule.  
### Properties

***
[DemandPairsPerEdge](eXeA0j2da5U25eDpKhCR1g 'MulticutInTrees.ReductionRules.DominatedPath.DemandPairsPerEdge')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s per edge.  
            
### Methods

***
[RunFirstIteration()](8fiGTQFkgu+4Q+A0DbI7kw 'MulticutInTrees.ReductionRules.DominatedPath.RunFirstIteration()')

First iteration of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'). There is no information about last iterations available.  

***
[RunLaterIteration()](G0pi95dTN8hDB_3h8J8J1A 'MulticutInTrees.ReductionRules.DominatedPath.RunLaterIteration()')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in a later iteration, with information about earlier modifications on the input.  

***
[TryApplyReductionRule(IEnumerable&lt;DemandPair&gt;)](H5SK_05yW_FaG87dJRigvg 'MulticutInTrees.ReductionRules.DominatedPath.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;)')

Try to apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in [demandPairsToCheck](H5SK_05yW_FaG87dJRigvg#MulticutInTrees_ReductionRules_DominatedPath_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_demandPairsToCheck 'MulticutInTrees.ReductionRules.DominatedPath.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).demandPairsToCheck').  
