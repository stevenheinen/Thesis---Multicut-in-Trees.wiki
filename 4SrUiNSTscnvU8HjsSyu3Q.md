#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration')
## KnownSolutionDemandPairs Class
Generator class for [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s through a known solution.  
```csharp
public static class KnownSolutionDemandPairs
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; KnownSolutionDemandPairs  
### Fields

***
[MockCounter](gNOEdQp8wm2zVCRIKEAjnw 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.MockCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that can be used for operations that should not affect performance.  
            
### Methods

***
[ComputePossibleDemandPairEndpoints(IEnumerable&lt;Edge&lt;Node&gt;&gt;, IEnumerable&lt;DemandPair&gt;, Edge&lt;Node&gt;)](z6JwW89DPmMbO2992iUAsg 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.ComputePossibleDemandPairEndpoints(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;)')

Picks possible endpoints for the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair') that will go through [currentEdge](z6JwW89DPmMbO2992iUAsg#MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_ComputePossibleDemandPairEndpoints(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node___System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair__MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node_)_currentEdge 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.ComputePossibleDemandPairEndpoints(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;, System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;).currentEdge').  

***
[ComputePossibleExtraDemandPairEndpoints(IEnumerable&lt;Edge&lt;Node&gt;&gt;)](i80YSTuLdd2guAQ5p8QD1g 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.ComputePossibleExtraDemandPairEndpoints(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;)')

Finds the connected components on both sides of each [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;') in [solutionEdges](i80YSTuLdd2guAQ5p8QD1g#MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_ComputePossibleExtraDemandPairEndpoints(System_Collections_Generic_IEnumerable_MulticutInTrees_Graphs_Edge_MulticutInTrees_Graphs_Node__)_solutionEdges 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.ComputePossibleExtraDemandPairEndpoints(System.Collections.Generic.IEnumerable&lt;MulticutInTrees.Graphs.Edge&lt;MulticutInTrees.Graphs.Node&gt;&gt;).solutionEdges'). These are the possible endpoints for the generated [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s.  

***
[GenerateDemandPairsThroughKnownSolution(Graph, int, int, Random)](+kkOT9lhgKbpHvOacOzy1Q 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.GenerateDemandPairsThroughKnownSolution(MulticutInTrees.Graphs.Graph, int, int, System.Random)')

Generates [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s through a known solution of a given size.  

***
[GenerateKnownSolution(Graph, int, Random)](_qfmbYSlVXlgJGAhOXnddQ 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.GenerateKnownSolution(MulticutInTrees.Graphs.Graph, int, System.Random)')

Picks random [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')s in [tree](_qfmbYSlVXlgJGAhOXnddQ#MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateKnownSolution(MulticutInTrees_Graphs_Graph_int_System_Random)_tree 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.GenerateKnownSolution(MulticutInTrees.Graphs.Graph, int, System.Random).tree') as the known solution for the instance.  
