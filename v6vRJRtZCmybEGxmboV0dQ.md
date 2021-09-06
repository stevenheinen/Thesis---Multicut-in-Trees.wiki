#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[Degree3TreeGenerator](9Ca4GCIXAivaBDXPBzyYfw 'MulticutInTrees.InstanceGeneration.Degree3TreeGenerator')
## Degree3TreeGenerator.CreateDegree3Tree(int) Method
Creates a tree with a bounded degree 3.  
```csharp
public static MulticutInTrees.Graphs.Graph CreateDegree3Tree(int numberOfNodes);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_Degree3TreeGenerator_CreateDegree3Tree(int)_numberOfNodes'></a>
`numberOfNodes` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of nodes in the tree.
  
#### Returns
[Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
A [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') that is a tree with bounded degree 3.
#### Exceptions
[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Thrown when [numberOfNodes](v6vRJRtZCmybEGxmboV0dQ#MulticutInTrees_InstanceGeneration_Degree3TreeGenerator_CreateDegree3Tree(int)_numberOfNodes 'MulticutInTrees.InstanceGeneration.Degree3TreeGenerator.CreateDegree3Tree(int).numberOfNodes') is smaller than 1.
