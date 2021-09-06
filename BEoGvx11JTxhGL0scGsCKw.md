#### [MulticutInTrees](home 'home')
### [MulticutInTrees.ReductionRules](ym3SJq_LLBiMQR1lDbwy7A 'MulticutInTrees.ReductionRules')
## UnitPath Class
[ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') that finds paths of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s of length one and cuts the corresponding edges.  
            <br />  
            Rule: If a demand path has length one, cut its edge e.  
            
```csharp
public class UnitPath : MulticutInTrees.ReductionRules.ReductionRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') &#129106; UnitPath  
### Constructors

***
[UnitPath(Graph, CountedCollection&lt;DemandPair&gt;, Algorithm)](m6ecx1zsELdfTPxkgRWBRg 'MulticutInTrees.ReductionRules.UnitPath.UnitPath(MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Algorithms.Algorithm)')

Constructor for the [UnitPath](BEoGvx11JTxhGL0scGsCKw 'MulticutInTrees.ReductionRules.UnitPath') rule.  
### Methods

***
[DemandPathHasLengthOne(DemandPair)](keTW1Uo_h5J78YZADgBS7w 'MulticutInTrees.ReductionRules.UnitPath.DemandPathHasLengthOne(MulticutInTrees.MulticutProblem.DemandPair)')

Returns whether a given [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') has a path of length one.  

***
[RunFirstIteration()](QWOTfabuAfIAq8wWawklNg 'MulticutInTrees.ReductionRules.UnitPath.RunFirstIteration()')

First iteration of this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule'). There is no information about last iterations available.  

***
[RunLaterIteration()](N_M8MeTR_VTb3j+gUWkTVA 'MulticutInTrees.ReductionRules.UnitPath.RunLaterIteration()')

Apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in a later iteration, with information about earlier modifications on the input.  

***
[TryApplyReductionRule(IEnumerable&lt;DemandPair&gt;)](AYSPyzpUdWmvtscn2RiF7w 'MulticutInTrees.ReductionRules.UnitPath.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;)')

Try to apply this [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') on the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in [demandPairsToCheck](AYSPyzpUdWmvtscn2RiF7w#MulticutInTrees_ReductionRules_UnitPath_TryApplyReductionRule(System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair_)_demandPairsToCheck 'MulticutInTrees.ReductionRules.UnitPath.TryApplyReductionRule(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;).demandPairsToCheck').  
