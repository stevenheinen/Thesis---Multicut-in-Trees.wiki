#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[ErdosRenyiGraph](F60lJF_4szYzHV4+1FMIXg 'MulticutInTrees.InstanceGeneration.ErdosRenyiGraph')
## ErdosRenyiGraph.CreateErdosRenyiGraph(int, double, Random) Method
Creates a random Erdos-Renyi graph using the G(n, p) model.  
```csharp
public static MulticutInTrees.Graphs.Graph CreateErdosRenyiGraph(int numberOfNodes, double chancePerEdge, System.Random random);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_ErdosRenyiGraph_CreateErdosRenyiGraph(int_double_System_Random)_numberOfNodes'></a>
`numberOfNodes` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of nodes that should be in the graph. Should be zero or greater.
  
<a name='MulticutInTrees_InstanceGeneration_ErdosRenyiGraph_CreateErdosRenyiGraph(int_double_System_Random)_chancePerEdge'></a>
`chancePerEdge` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
The chance for each possible edge to exist in the graph. There will be roughly [numberOfNodes](DskVLHXgWkTxrixrhfdbSA#MulticutInTrees_InstanceGeneration_ErdosRenyiGraph_CreateErdosRenyiGraph(int_double_System_Random)_numberOfNodes 'MulticutInTrees.InstanceGeneration.ErdosRenyiGraph.CreateErdosRenyiGraph(int, double, System.Random).numberOfNodes') * [numberOfNodes](DskVLHXgWkTxrixrhfdbSA#MulticutInTrees_InstanceGeneration_ErdosRenyiGraph_CreateErdosRenyiGraph(int_double_System_Random)_numberOfNodes 'MulticutInTrees.InstanceGeneration.ErdosRenyiGraph.CreateErdosRenyiGraph(int, double, System.Random).numberOfNodes') * [chancePerEdge](DskVLHXgWkTxrixrhfdbSA#MulticutInTrees_InstanceGeneration_ErdosRenyiGraph_CreateErdosRenyiGraph(int_double_System_Random)_chancePerEdge 'MulticutInTrees.InstanceGeneration.ErdosRenyiGraph.CreateErdosRenyiGraph(int, double, System.Random).chancePerEdge') edges. Should be zero or greater.
  
<a name='MulticutInTrees_InstanceGeneration_ErdosRenyiGraph_CreateErdosRenyiGraph(int_double_System_Random)_random'></a>
`random` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
The [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random') used for random number generation.
  
#### Returns
[Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
A randomly generated [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') with [numberOfNodes](DskVLHXgWkTxrixrhfdbSA#MulticutInTrees_InstanceGeneration_ErdosRenyiGraph_CreateErdosRenyiGraph(int_double_System_Random)_numberOfNodes 'MulticutInTrees.InstanceGeneration.ErdosRenyiGraph.CreateErdosRenyiGraph(int, double, System.Random).numberOfNodes')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s according to the Erdos-Renyi model.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [random](DskVLHXgWkTxrixrhfdbSA#MulticutInTrees_InstanceGeneration_ErdosRenyiGraph_CreateErdosRenyiGraph(int_double_System_Random)_random 'MulticutInTrees.InstanceGeneration.ErdosRenyiGraph.CreateErdosRenyiGraph(int, double, System.Random).random') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Thrown when [numberOfNodes](DskVLHXgWkTxrixrhfdbSA#MulticutInTrees_InstanceGeneration_ErdosRenyiGraph_CreateErdosRenyiGraph(int_double_System_Random)_numberOfNodes 'MulticutInTrees.InstanceGeneration.ErdosRenyiGraph.CreateErdosRenyiGraph(int, double, System.Random).numberOfNodes') or [chancePerEdge](DskVLHXgWkTxrixrhfdbSA#MulticutInTrees_InstanceGeneration_ErdosRenyiGraph_CreateErdosRenyiGraph(int_double_System_Random)_chancePerEdge 'MulticutInTrees.InstanceGeneration.ErdosRenyiGraph.CreateErdosRenyiGraph(int, double, System.Random).chancePerEdge') is negative.
