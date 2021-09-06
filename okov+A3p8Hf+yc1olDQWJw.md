#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[GNMGraph](W7IBC_58EGo4eesCo9Fxdg 'MulticutInTrees.InstanceGeneration.GNMGraph')
## GNMGraph.CreateGNMGraph(int, int, Random) Method
Creates a random graph using the G(n, m) model.  
```csharp
public static MulticutInTrees.Graphs.Graph CreateGNMGraph(int numberOfNodes, int numberOfEdges, System.Random random);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_GNMGraph_CreateGNMGraph(int_int_System_Random)_numberOfNodes'></a>
`numberOfNodes` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of nodes that should be in the graph. Should be zero or greater.
  
<a name='MulticutInTrees_InstanceGeneration_GNMGraph_CreateGNMGraph(int_int_System_Random)_numberOfEdges'></a>
`numberOfEdges` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of edges that should be in the graph. Should be zero or greater.
  
<a name='MulticutInTrees_InstanceGeneration_GNMGraph_CreateGNMGraph(int_int_System_Random)_random'></a>
`random` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
The [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random') used for random number generation.
  
#### Returns
[Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
A randomly generated [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') with [numberOfNodes](okov+A3p8Hf+yc1olDQWJw#MulticutInTrees_InstanceGeneration_GNMGraph_CreateGNMGraph(int_int_System_Random)_numberOfNodes 'MulticutInTrees.InstanceGeneration.GNMGraph.CreateGNMGraph(int, int, System.Random).numberOfNodes')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s and [numberOfEdges](okov+A3p8Hf+yc1olDQWJw#MulticutInTrees_InstanceGeneration_GNMGraph_CreateGNMGraph(int_int_System_Random)_numberOfEdges 'MulticutInTrees.InstanceGeneration.GNMGraph.CreateGNMGraph(int, int, System.Random).numberOfEdges')[Edge&lt;TNode&gt;](GJQ6kaf4mqip7T8Sc1_LGw 'MulticutInTrees.Graphs.Edge&lt;TNode&gt;')s.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [random](okov+A3p8Hf+yc1olDQWJw#MulticutInTrees_InstanceGeneration_GNMGraph_CreateGNMGraph(int_int_System_Random)_random 'MulticutInTrees.InstanceGeneration.GNMGraph.CreateGNMGraph(int, int, System.Random).random') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Thrown when [numberOfNodes](okov+A3p8Hf+yc1olDQWJw#MulticutInTrees_InstanceGeneration_GNMGraph_CreateGNMGraph(int_int_System_Random)_numberOfNodes 'MulticutInTrees.InstanceGeneration.GNMGraph.CreateGNMGraph(int, int, System.Random).numberOfNodes') or [numberOfEdges](okov+A3p8Hf+yc1olDQWJw#MulticutInTrees_InstanceGeneration_GNMGraph_CreateGNMGraph(int_int_System_Random)_numberOfEdges 'MulticutInTrees.InstanceGeneration.GNMGraph.CreateGNMGraph(int, int, System.Random).numberOfEdges') is negative.
