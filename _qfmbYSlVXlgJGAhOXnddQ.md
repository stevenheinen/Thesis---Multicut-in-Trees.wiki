#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[KnownSolutionDemandPairs](4SrUiNSTscnvU8HjsSyu3Q 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs')
## KnownSolutionDemandPairs.GenerateKnownSolution(Graph, int, Random) Method
Picks random [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')s in [tree](_qfmbYSlVXlgJGAhOXnddQ#MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateKnownSolution(MulticutInTrees_Graphs_Graph_int_System_Random)_tree 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs.GenerateKnownSolution(MulticutInTrees.Graphs.Graph, int, System.Random).tree') as the known solution for the instance.  
```csharp
private static System.Collections.Generic.IEnumerable<MulticutInTrees.Graphs.Edge<MulticutInTrees.Graphs.Node>> GenerateKnownSolution(MulticutInTrees.Graphs.Graph tree, int solutionSize, System.Random random);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateKnownSolution(MulticutInTrees_Graphs_Graph_int_System_Random)_tree'></a>
`tree` [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
The [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') in the instance.
  
<a name='MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateKnownSolution(MulticutInTrees_Graphs_Graph_int_System_Random)_solutionSize'></a>
`solutionSize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The size the solution should be.
  
<a name='MulticutInTrees_InstanceGeneration_KnownSolutionDemandPairs_GenerateKnownSolution(MulticutInTrees_Graphs_Graph_int_System_Random)_random'></a>
`random` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
The [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random') to be used to pick the solution.
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[MulticutInTrees.Graphs.Edge&lt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')[&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An [System.Collections.Generic.IEnumerable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1') with [Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')s that form the known solution.
