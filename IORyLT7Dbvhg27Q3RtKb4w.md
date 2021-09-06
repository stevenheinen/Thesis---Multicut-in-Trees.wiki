#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration')
## TreeFromPruferSequence Class
Class that is able to generate a random tree from a Prüfer sequence.  
```csharp
public static class TreeFromPruferSequence
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TreeFromPruferSequence  
### Methods

***
[GenerateEdgesInTree(int, Random)](S6E4Kf8Yb8mG3wokzP3SZA 'MulticutInTrees.InstanceGeneration.TreeFromPruferSequence.GenerateEdgesInTree(int, System.Random)')

Generate a [System.Collections.Generic.List&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1') with [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') tuples representing the edges in a tree with [numberOfNodes](S6E4Kf8Yb8mG3wokzP3SZA#MulticutInTrees_InstanceGeneration_TreeFromPruferSequence_GenerateEdgesInTree(int_System_Random)_numberOfNodes 'MulticutInTrees.InstanceGeneration.TreeFromPruferSequence.GenerateEdgesInTree(int, System.Random).numberOfNodes') nodes.  

***
[GeneratePruferSequence(int, Random)](reqkvE3tm11Uv8azlnruww 'MulticutInTrees.InstanceGeneration.TreeFromPruferSequence.GeneratePruferSequence(int, System.Random)')

Generate a random Prüfer sequence with length [length](reqkvE3tm11Uv8azlnruww#MulticutInTrees_InstanceGeneration_TreeFromPruferSequence_GeneratePruferSequence(int_System_Random)_length 'MulticutInTrees.InstanceGeneration.TreeFromPruferSequence.GeneratePruferSequence(int, System.Random).length').  

***
[GenerateTree(int, Random)](4pSxokm0z4dbJBDz6j93lg 'MulticutInTrees.InstanceGeneration.TreeFromPruferSequence.GenerateTree(int, System.Random)')

Generates a random [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') with [numberOfNodes](4pSxokm0z4dbJBDz6j93lg#MulticutInTrees_InstanceGeneration_TreeFromPruferSequence_GenerateTree(int_System_Random)_numberOfNodes 'MulticutInTrees.InstanceGeneration.TreeFromPruferSequence.GenerateTree(int, System.Random).numberOfNodes')[Node](MN2v21y8Yxi+9obUcZEixg 'MulticutInTrees.Graphs.Node')s using a random Prüfer sequence.  
