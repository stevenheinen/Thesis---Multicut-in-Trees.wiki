#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[KnownSolutionDemandPairs](4SrUiNSTscnvU8HjsSyu3Q 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs')
## KnownSolutionDemandPairs.GenerateDemandPairsThroughKnownSolution(Graph, int, int, Random) Method
Generates [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s through a known solution of a given size.  
```csharp
public static System.Collections.Generic.List<MulticutInTrees.MulticutProblem.DemandPair> GenerateDemandPairsThroughKnownSolution(MulticutInTrees.Graphs.Graph tree, int numberOfDemandPairs, int solutionSize, System.Random random);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateDemandPairsThroughKnownSolution(MulticutInTrees_Graphs_Graph_int_int_System_Random)_tree'></a>
`tree` [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
The [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') in the instance.
  
<a name='MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateDemandPairsThroughKnownSolution(MulticutInTrees_Graphs_Graph_int_int_System_Random)_numberOfDemandPairs'></a>
`numberOfDemandPairs` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s to be generated.
  
<a name='MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateDemandPairsThroughKnownSolution(MulticutInTrees_Graphs_Graph_int_int_System_Random)_solutionSize'></a>
`solutionSize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The size of the known solution.
  
<a name='MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateDemandPairsThroughKnownSolution(MulticutInTrees_Graphs_Graph_int_int_System_Random)_random'></a>
`random` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
The [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random') to be used for random number generation.
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
A [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s that each go through exactly one [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;') in a known solution.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [tree](+kkOT9lhgKbpHvOacOzy1Q#MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateDemandPairsThroughKnownSolution(MulticutInTrees_Graphs_Graph_int_int_System_Random)_tree 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.GenerateDemandPairsThroughKnownSolution(MulticutInTrees.Graphs.Graph, int, int, System.Random).tree') or [random](+kkOT9lhgKbpHvOacOzy1Q#MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateDemandPairsThroughKnownSolution(MulticutInTrees_Graphs_Graph_int_int_System_Random)_random 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.GenerateDemandPairsThroughKnownSolution(MulticutInTrees.Graphs.Graph, int, int, System.Random).random') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Thrown when [numberOfDemandPairs](+kkOT9lhgKbpHvOacOzy1Q#MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateDemandPairsThroughKnownSolution(MulticutInTrees_Graphs_Graph_int_int_System_Random)_numberOfDemandPairs 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.GenerateDemandPairsThroughKnownSolution(MulticutInTrees.Graphs.Graph, int, int, System.Random).numberOfDemandPairs') or [solutionSize](+kkOT9lhgKbpHvOacOzy1Q#MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateDemandPairsThroughKnownSolution(MulticutInTrees_Graphs_Graph_int_int_System_Random)_solutionSize 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.GenerateDemandPairsThroughKnownSolution(MulticutInTrees.Graphs.Graph, int, int, System.Random).solutionSize') is smaller than 1.
[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Thrown when [numberOfDemandPairs](+kkOT9lhgKbpHvOacOzy1Q#MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateDemandPairsThroughKnownSolution(MulticutInTrees_Graphs_Graph_int_int_System_Random)_numberOfDemandPairs 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.GenerateDemandPairsThroughKnownSolution(MulticutInTrees.Graphs.Graph, int, int, System.Random).numberOfDemandPairs') is smaller than [solutionSize](+kkOT9lhgKbpHvOacOzy1Q#MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateDemandPairsThroughKnownSolution(MulticutInTrees_Graphs_Graph_int_int_System_Random)_solutionSize 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.GenerateDemandPairsThroughKnownSolution(MulticutInTrees.Graphs.Graph, int, int, System.Random).solutionSize').
