#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Algorithms](W+3+AQO40Ib5vrxCFs2r9g 'MulticutInTrees.Algorithms')
## Algorithm Class
Abstract class for an algorithm that solves the Multicut in Trees problem.  
```csharp
public abstract class Algorithm
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Algorithm  

Derived  
&#8627; [BousquetKernelisation](TNr+oO5YA0y5hgRjp9fKLQ 'MulticutInTrees.Algorithms.BousquetKernelisation')  
&#8627; [ChenKernelisation](DvmmHWnFCkR4UMzyp2NyjA 'MulticutInTrees.Algorithms.ChenKernelisation')  
&#8627; [GuoNiedermeierKernelisation](yzlOEm8DWLtprXZQmJELgQ 'MulticutInTrees.Algorithms.GuoNiedermeierKernelisation')  
### Constructors

***
[Algorithm(MulticutInstance, AlgorithmType)](J9PHW1GU1cYLQN1woW7oZA 'MulticutInTrees.Algorithms.Algorithm.Algorithm(MulticutInTrees.MulticutProblem.MulticutInstance, MulticutInTrees.Algorithms.AlgorithmType)')

Constructor for an [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm').  
### Properties

***
[AlgorithmPerformanceMeasurements](6ssz8YXbw4Q1RU3pACHHjg 'MulticutInTrees.Algorithms.Algorithm.AlgorithmPerformanceMeasurements')

[PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') that are used by the central parts an [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') does that has nothing to do with [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule')s, like preprocessing.  
            

***
[AlgorithmType](hfyDwHGWRiIH9j8+oNBD7A 'MulticutInTrees.Algorithms.Algorithm.AlgorithmType')

The [AlgorithmType](hfyDwHGWRiIH9j8+oNBD7A 'MulticutInTrees.Algorithms.Algorithm.AlgorithmType') of this [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm').  

***
[CaterpillarComponentPerNode](c+TfKRmzRz07XaLva17VnQ 'MulticutInTrees.Algorithms.Algorithm.CaterpillarComponentPerNode')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') with the identifier of the caterpillar component each [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node') is part of, or -1 if it is not part of any caterpillar component.  
            

***
[DemandPairs](VlIssV0L3hpzxnWpuWUq3g 'MulticutInTrees.Algorithms.Algorithm.DemandPairs')

The [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the input.  

***
[DemandPairsPerEdge](dIWro6GvFB94zsg5f4V0AA 'MulticutInTrees.Algorithms.Algorithm.DemandPairsPerEdge')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s per edge.  
            

***
[DemandPairsPerNode](lv5DoNQrTD_PzzniP5s5rw 'MulticutInTrees.Algorithms.Algorithm.DemandPairsPerNode')

[CountedDictionary&lt;TKey,TValue&gt;](WchC95UejwnJfOeoY3F4YA 'MulticutInTrees.CountedDatastructures.CountedDictionary&lt;TKey,TValue&gt;') containing a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') per [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node').  
            

***
[Instance](EgaRwvI7GieqabwVcCf2bQ 'MulticutInTrees.Algorithms.Algorithm.Instance')

The [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance') this [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') is trying to solve.  

***
[K](t0UBNjJUG9X8Y39YX5vSOQ 'MulticutInTrees.Algorithms.Algorithm.K')

The size the cutset is allowed to be.  

***
[MockCounter](NsnNC9idujDkJHIFLtNNfQ 'MulticutInTrees.Algorithms.Algorithm.MockCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that can be used for operations that should <b>NOT</b> be counted for the performance of this [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm').  
            

***
[PartialSolution](0gRroNE6hN5CvGfYjVOjsg 'MulticutInTrees.Algorithms.Algorithm.PartialSolution')

The [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') of tuples of [Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s that contains the already found part of the solution.  

***
[ReductionRules](3xRVrI8jMxxoWjZg1dIY+A 'MulticutInTrees.Algorithms.Algorithm.ReductionRules')

The [System.Collections.ObjectModel.ReadOnlyCollection&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.ObjectModel.ReadOnlyCollection-1 'System.Collections.ObjectModel.ReadOnlyCollection`1') of reduction rules (of type [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule')) this [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') uses.  

***
[Tree](tUYWOd1ybOAhIrQ8vKguGw 'MulticutInTrees.Algorithms.Algorithm.Tree')

The input [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph').  
### Methods

***
[ChangeEndpointOfDemandPair(DemandPair, Node, Node, PerformanceMeasurements)](RpfOUbsISrsh6qhBQ4GYlQ 'MulticutInTrees.Algorithms.Algorithm.ChangeEndpointOfDemandPair(MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Change an endpoint of a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair').  

***
[ContractEdge(Edge&lt;Node&gt;, PerformanceMeasurements)](FeCtLbxhDjhmi8XGg0gUDw 'MulticutInTrees.Algorithms.Algorithm.ContractEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Contract an edge.  

***
[ContractEdges(CountedList&lt;Edge&lt;Node&gt;&gt;, PerformanceMeasurements)](IOQCVQ4gj6ofIdXnIwzPCA 'MulticutInTrees.Algorithms.Algorithm.ContractEdges(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Contract multiple edges.  

***
[CreateReductionRules()](wwMxW+tzDqsa+D8zSdYMpg 'MulticutInTrees.Algorithms.Algorithm.CreateReductionRules()')

Fills [ReductionRules](3xRVrI8jMxxoWjZg1dIY+A 'MulticutInTrees.Algorithms.Algorithm.ReductionRules') with the [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule')s used by this algorithm.  

***
[CutEdge(Edge&lt;Node&gt;, PerformanceMeasurements)](9HwTbfOFtNgrQ2WXxgwgMw 'MulticutInTrees.Algorithms.Algorithm.CutEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Add this edge to the solution, remove all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that go over this edge, and contract it.  

***
[CutEdges(CountedList&lt;Edge&lt;Node&gt;&gt;, PerformanceMeasurements)](xlkOtXuNGyBIXMyEzz5hpg 'MulticutInTrees.Algorithms.Algorithm.CutEdges(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Add multiple edges to the solution, remove all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that go over these edges, and contract them.  

***
[FillDemandPathsPerEdge()](ExqE6hHclZyJ+n+mt6F5mA 'MulticutInTrees.Algorithms.Algorithm.FillDemandPathsPerEdge()')

Fills [DemandPairsPerEdge](dIWro6GvFB94zsg5f4V0AA 'MulticutInTrees.Algorithms.Algorithm.DemandPairsPerEdge') and [DemandPairsPerNode](lv5DoNQrTD_PzzniP5s5rw 'MulticutInTrees.Algorithms.Algorithm.DemandPairsPerNode').  

***
[RemoveDemandPair(DemandPair, PerformanceMeasurements)](+cS3FYVjKV6lPcFXa94oRw 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPair(MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Remove a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') from the problem instance.  

***
[RemoveDemandPairFromEdge(Edge&lt;Node&gt;, DemandPair, PerformanceMeasurements)](h_ZROnGd+ZDz8wJIS3aSEw 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPairFromEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Removes a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') from a given edge in [DemandPairsPerEdge](dIWro6GvFB94zsg5f4V0AA 'MulticutInTrees.Algorithms.Algorithm.DemandPairsPerEdge').  

***
[RemoveDemandPairFromNode(Node, DemandPair, PerformanceMeasurements)](2nNFlWokJWWl15kg8AHxlQ 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPairFromNode(MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.DemandPair, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Removes a [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') from a given edge in [DemandPairsPerNode](lv5DoNQrTD_PzzniP5s5rw 'MulticutInTrees.Algorithms.Algorithm.DemandPairsPerNode').  

***
[RemoveDemandPairs(CountedList&lt;DemandPair&gt;, PerformanceMeasurements)](ThRCf3_przTUStzLB9ytPA 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPairs(MulticutInTrees.CountedDatastructures.CountedList&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Remove multiple [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s from the problem instance.  

***
[RemoveDemandPairsFromContractedEdge(Edge&lt;Node&gt;, Node, PerformanceMeasurements)](rO3PzTDpN6RRrydbJUV8pw 'MulticutInTrees.Algorithms.Algorithm.RemoveDemandPairsFromContractedEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Removes all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s from the edge that will be contracted.  

***
[Run()](SrCGj7DljSZPTDY+b9WiuQ 'MulticutInTrees.Algorithms.Algorithm.Run()')

Try to solve the instance.  

***
[RunNaively()](H50SbMOnNY19VuzZaVzReg 'MulticutInTrees.Algorithms.Algorithm.RunNaively()')

Runs the algorithm by using the [RunFirstIteration()](jwYnGQHxDfsGh2HNDOMeuA 'MulticutInTrees.ReductionRules.ReductionRule.RunFirstIteration()') method exclusively. This means unnecessary parts of the graph are checked, but it results in smaller kernels. This part is still WIP. We would like to find a way to skip checking unnecessary parts, but still find the smallest kernel.  

***
[UpdateCaterpillarComponents(Edge&lt;Node&gt;, PerformanceMeasurements)](KrnrKevWBqq1eoFV0lOKrg 'MulticutInTrees.Algorithms.Algorithm.UpdateCaterpillarComponents(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Update the caterpillar components for the affected nodes when an edge is contracted.  

***
[UpdateCaterpillarComponentsI1I2Node(Node, PerformanceMeasurements)](BEcak3M2BWSWNpJ3Qf1YUA 'MulticutInTrees.Algorithms.Algorithm.UpdateCaterpillarComponentsI1I2Node(MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Update the caterpillar components when an edge between a [I1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I1 'MulticutInTrees.Graphs.NodeType.I1')-node and a [I2](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I2 'MulticutInTrees.Graphs.NodeType.I2')-node is contracted.  

***
[UpdateCaterpillarComponentsI1I3Node(Node, PerformanceMeasurements)](VYsMYEUtk8bmKiMo1jrVOg 'MulticutInTrees.Algorithms.Algorithm.UpdateCaterpillarComponentsI1I3Node(MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Update the caterpillar components when an edge between a [I1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I1 'MulticutInTrees.Graphs.NodeType.I1')-node and a [I3](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I3 'MulticutInTrees.Graphs.NodeType.I3')-node is contracted.  

***
[UpdateCaterpillarComponentsI2I3Node(Node, PerformanceMeasurements)](SCXXmaG4prHHQvahquIQbA 'MulticutInTrees.Algorithms.Algorithm.UpdateCaterpillarComponentsI2I3Node(MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Update the caterpillar components when an edge between a [I2](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I2 'MulticutInTrees.Graphs.NodeType.I2')-node and a [I3](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I3 'MulticutInTrees.Graphs.NodeType.I3')-node is contracted.  

***
[UpdateCaterpillarComponentsL1I1Node(Node, PerformanceMeasurements)](oVRbfg5NuMY1EQtkuy243g 'MulticutInTrees.Algorithms.Algorithm.UpdateCaterpillarComponentsL1I1Node(MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Update the caterpillar components when an edge between a [L1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_L1 'MulticutInTrees.Graphs.NodeType.L1')-leaf and a [I1](GoBQncyQ7ImkibcW4Ml4AQ#MulticutInTrees_Graphs_NodeType_I1 'MulticutInTrees.Graphs.NodeType.I1')-node is contracted.  

***
[UpdateDemandPairsStartingAtContractedEdge(Edge&lt;Node&gt;, Node, Node, PerformanceMeasurements)](aSdBOtXy2aQbaoYQbduoyQ 'MulticutInTrees.Algorithms.Algorithm.UpdateDemandPairsStartingAtContractedEdge(MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Node, MulticutInTrees.Graphs.Node, MulticutInTrees.MulticutProblem.PerformanceMeasurements)')

Update all [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that start at an edge that will be contracted.  
