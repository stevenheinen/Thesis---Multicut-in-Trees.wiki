#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms')
## GuoNiedermeierBranching Class
Implementation of the branching algorithm by Guo and Niedermeier to solve Multicut in Trees.  
<br />  
Source: [https://doi.org/10.1002/net.20081](https://doi.org/10.1002/net.20081 'https://doi.org/10.1002/net.20081')
```csharp
public class GuoNiedermeierBranching
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GuoNiedermeierBranching  
### Constructors

***
[GuoNiedermeierBranching(MulticutInstance)](UHoxVBlaC9jgK1gN_zqUXA 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.GuoNiedermeierBranching(MulticutInTrees.MulticutProblem.MulticutInstance)')

Instructor for [GuoNiedermeierBranching](dTuxIeMs_0PJA5Kqa9syqw 'MulticutInTrees.Algorithms.GuoNiedermeierBranching').  
### Properties

***
[DemandPairs](169JjmXgD012eyG6+RwUsg 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.DemandPairs')

The [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the input.  

***
[DemandPairsPerEdge](v3k1aCyzmBvAD8pnm3U4ww 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.DemandPairsPerEdge')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing a [CountedList&lt;T&gt;](dZ4rfi6LIrWN8oMtdGD_NA 'MulticutInTrees.CountedDatastructures.CountedList&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s per edge.  
            

***
[Instance](rF7JvIhj4APIlxYyq1dMuw 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.Instance')

The [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance') this [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') runs on.  

***
[LeastCommonAncestors](MQvQwFKKvKluXFFJPE8CbQ 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.LeastCommonAncestors')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing the [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode') that is the least common ancestor per [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  
            

***
[Measurements](n+20ZJ6eG6oKWNI1D7gt_w 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.Measurements')

[PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') this [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') used.  
            

***
[MockCounter](nO1GlIUdgQ4kEGyMJEzOSA 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.MockCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that can be used for operations that should not impact performance of this [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm').  
            

***
[NodeToRootedTreeNode](LibHua27Ds0_Q0NYaIlwVg 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.NodeToRootedTreeNode')

[System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') to go from [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s as used in the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s to the [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')s used in the instance here.  
            

***
[RootedTreeNodeToNode](BVig60F7dsx1yorYntMoLA 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.RootedTreeNodeToNode')

[System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2') to go from [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s as used in the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s to the [RootedTreeNode](NH7JN7Qsjzt7kSOKjDaR+A 'MulticutInTrees.Graphs.RootedTreeNode')s used in the instance here.  
            
### Methods

***
[FillDemandPathsPerEdge()](GijcMWWzJG46h3g+f5w_uA 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.FillDemandPathsPerEdge()')

Fills [DemandPairsPerEdge](v3k1aCyzmBvAD8pnm3U4ww 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.DemandPairsPerEdge').  

***
[FindLeastCommonAncestors()](UFDfoYjwY5ItAo+9mYFFUQ 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.FindLeastCommonAncestors()')

Find all the least common ancestors for each demandpair in [DemandPairs](169JjmXgD012eyG6+RwUsg 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.DemandPairs') and save them in [LeastCommonAncestors](MQvQwFKKvKluXFFJPE8CbQ 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.LeastCommonAncestors').  

***
[RecSolve(CountedList&lt;DemandPair&gt;, int, HashSet&lt;DemandPair&gt;, List&lt;Edge&lt;Node&gt;&gt;)](i+IfYWclH4OLp8WkfFWrQg 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.RecSolve(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, int, System.Collections.Generic.HashSet&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, System.Collections.Generic.List&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;)')

Recursive function used when solving the instance.  

***
[Run()](F9yIw9F3glebBHCv2mIVYQ 'MulticutInTrees.Algorithms.GuoNiedermeierBranching.Run()')

Try to solve the instance.  
