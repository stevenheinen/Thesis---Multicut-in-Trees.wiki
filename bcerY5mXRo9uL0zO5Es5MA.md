#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[RandomDemandPairs](eC2Z5b_7WjHnTUG_NjTodQ 'MulticutInTrees.InstanceGeneration.RandomDemandPairs')
## RandomDemandPairs.GenerateRandomDemandPairs(int, Graph, Random) Method
Generate a [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') of [numberOfDemandPairs](bcerY5mXRo9uL0zO5Es5MA#MulticutInTrees_InstanceGeneration_RandomDemandPairs_GenerateRandomDemandPairs(int_MulticutInTrees_Graphs_Graph_System_Random)_numberOfDemandPairs 'MulticutInTrees.InstanceGeneration.RandomDemandPairs.GenerateRandomDemandPairs(int, MulticutInTrees.Graphs.Graph, System.Random).numberOfDemandPairs') random [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in [tree](bcerY5mXRo9uL0zO5Es5MA#MulticutInTrees_InstanceGeneration_RandomDemandPairs_GenerateRandomDemandPairs(int_MulticutInTrees_Graphs_Graph_System_Random)_tree 'MulticutInTrees.InstanceGeneration.RandomDemandPairs.GenerateRandomDemandPairs(int, MulticutInTrees.Graphs.Graph, System.Random).tree').  
```csharp
public static System.Collections.Generic.List<MulticutInTrees.MulticutProblem.DemandPair> GenerateRandomDemandPairs(int numberOfDemandPairs, MulticutInTrees.Graphs.Graph tree, System.Random random);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_RandomDemandPairs_GenerateRandomDemandPairs(int_MulticutInTrees_Graphs_Graph_System_Random)_numberOfDemandPairs'></a>
`numberOfDemandPairs` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The required number of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s.
  
<a name='MulticutInTrees_InstanceGeneration_RandomDemandPairs_GenerateRandomDemandPairs(int_MulticutInTrees_Graphs_Graph_System_Random)_tree'></a>
`tree` [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
The [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') in which to generate the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s.
  
<a name='MulticutInTrees_InstanceGeneration_RandomDemandPairs_GenerateRandomDemandPairs(int_MulticutInTrees_Graphs_Graph_System_Random)_random'></a>
`random` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
The [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random') used for random number generation.
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
A [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') of [numberOfDemandPairs](bcerY5mXRo9uL0zO5Es5MA#MulticutInTrees_InstanceGeneration_RandomDemandPairs_GenerateRandomDemandPairs(int_MulticutInTrees_Graphs_Graph_System_Random)_numberOfDemandPairs 'MulticutInTrees.InstanceGeneration.RandomDemandPairs.GenerateRandomDemandPairs(int, MulticutInTrees.Graphs.Graph, System.Random).numberOfDemandPairs') random [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in [tree](bcerY5mXRo9uL0zO5Es5MA#MulticutInTrees_InstanceGeneration_RandomDemandPairs_GenerateRandomDemandPairs(int_MulticutInTrees_Graphs_Graph_System_Random)_tree 'MulticutInTrees.InstanceGeneration.RandomDemandPairs.GenerateRandomDemandPairs(int, MulticutInTrees.Graphs.Graph, System.Random).tree').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [tree](bcerY5mXRo9uL0zO5Es5MA#MulticutInTrees_InstanceGeneration_RandomDemandPairs_GenerateRandomDemandPairs(int_MulticutInTrees_Graphs_Graph_System_Random)_tree 'MulticutInTrees.InstanceGeneration.RandomDemandPairs.GenerateRandomDemandPairs(int, MulticutInTrees.Graphs.Graph, System.Random).tree') or [random](bcerY5mXRo9uL0zO5Es5MA#MulticutInTrees_InstanceGeneration_RandomDemandPairs_GenerateRandomDemandPairs(int_MulticutInTrees_Graphs_Graph_System_Random)_random 'MulticutInTrees.InstanceGeneration.RandomDemandPairs.GenerateRandomDemandPairs(int, MulticutInTrees.Graphs.Graph, System.Random).random') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Thrown when [numberOfDemandPairs](bcerY5mXRo9uL0zO5Es5MA#MulticutInTrees_InstanceGeneration_RandomDemandPairs_GenerateRandomDemandPairs(int_MulticutInTrees_Graphs_Graph_System_Random)_numberOfDemandPairs 'MulticutInTrees.InstanceGeneration.RandomDemandPairs.GenerateRandomDemandPairs(int, MulticutInTrees.Graphs.Graph, System.Random).numberOfDemandPairs') is negative.
