#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[TreeFromPruferSequence](IORyLT7Dbvhg27Q3RtKb4w 'MulticutInTrees.InstanceGeneration.TreeFromPruferSequence')
## TreeFromPruferSequence.GenerateTree(int, Random) Method
Generates a random [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') with [numberOfNodes](4pSxokm0z4dbJBDz6j93lg#MulticutInTrees_InstanceGeneration_TreeFromPruferSequence_GenerateTree(int_System_Random)_numberOfNodes 'MulticutInTrees.InstanceGeneration.TreeFromPruferSequence.GenerateTree(int, System.Random).numberOfNodes')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s using a random Prüfer sequence.  
```csharp
public static MulticutInTrees.Graphs.Graph GenerateTree(int numberOfNodes, System.Random random);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_TreeFromPruferSequence_GenerateTree(int_System_Random)_numberOfNodes'></a>
`numberOfNodes` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The required number of nodes in the resulting tree. Should be at least 3.
  
<a name='MulticutInTrees_InstanceGeneration_TreeFromPruferSequence_GenerateTree(int_System_Random)_random'></a>
`random` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
The [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random') used for random number generation.
  
#### Returns
[Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
A [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') that is randomly generated using a Prüfer sequence.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [random](4pSxokm0z4dbJBDz6j93lg#MulticutInTrees_InstanceGeneration_TreeFromPruferSequence_GenerateTree(int_System_Random)_random 'MulticutInTrees.InstanceGeneration.TreeFromPruferSequence.GenerateTree(int, System.Random).random') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Thrown when [numberOfNodes](4pSxokm0z4dbJBDz6j93lg#MulticutInTrees_InstanceGeneration_TreeFromPruferSequence_GenerateTree(int_System_Random)_numberOfNodes 'MulticutInTrees.InstanceGeneration.TreeFromPruferSequence.GenerateTree(int, System.Random).numberOfNodes') is less than three.
