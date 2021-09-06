#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[TreeFromPruferSequence](IORyLT7Dbvhg27Q3RtKb4w 'MulticutInTrees.InstanceGeneration.TreeFromPruferSequence')
## TreeFromPruferSequence.GenerateEdgesInTree(int, Random) Method
Generate a [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') with [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') tuples representing the edges in a tree with [numberOfNodes](S6E4Kf8Yb8mG3wokzP3SZA#MulticutInTrees_InstanceGeneration_TreeFromPruferSequence_GenerateEdgesInTree(int_System_Random)_numberOfNodes 'MulticutInTrees.InstanceGeneration.TreeFromPruferSequence.GenerateEdgesInTree(int, System.Random).numberOfNodes') nodes.  
```csharp
private static System.Collections.Generic.List<(int,int)> GenerateEdgesInTree(int numberOfNodes, System.Random random);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_TreeFromPruferSequence_GenerateEdgesInTree(int_System_Random)_numberOfNodes'></a>
`numberOfNodes` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The required number of nodes in the resulting tree.
  
<a name='MulticutInTrees_InstanceGeneration_TreeFromPruferSequence_GenerateEdgesInTree(int_System_Random)_random'></a>
`random` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
The [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random') used for random number generation.
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
A [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') with tuples of [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')s that represent the edges in the tree.
