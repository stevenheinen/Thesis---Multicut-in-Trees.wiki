#### [MulticutInTrees](home 'home')
### [MulticutInTrees.MulticutProblem](799Lf8pdYfCX5SUBMp3Kew 'MulticutInTrees.MulticutProblem').[MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance')
## MulticutInstance.MulticutInstance(InputTreeType, InputDemandPairsType, int, int, string, string, Graph, CountedCollection&lt;DemandPair&gt;, int, int) Constructor
Constructor for a [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance') with an already computed tree and list of demand pairs.  
```csharp
internal MulticutInstance(MulticutInTrees.InstanceGeneration.InputTreeType treeType, MulticutInTrees.InstanceGeneration.InputDemandPairsType dpType, int treeSeed, int dpSeed, string treeFileName, string dpFileName, MulticutInTrees.Graphs.Graph tree, MulticutInTrees.CountedDatastructures.CountedCollection<MulticutInTrees.MulticutProblem.DemandPair> demandPairs, int k, int optimalK);
```
#### Parameters
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(MulticutInTrees_InstanceGeneration_InputTreeType_MulticutInTrees_InstanceGeneration_InputDemandPairsType_int_int_string_string_MulticutInTrees_Graphs_Graph_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__int_int)_treeType'></a>
`treeType` [InputTreeType](XQjsoKi7i6a3xQUbSQc65w 'MulticutInTrees.InstanceGeneration.InputTreeType')  
The [InputTreeType](XQjsoKi7i6a3xQUbSQc65w 'MulticutInTrees.InstanceGeneration.InputTreeType') used to generate the tree in the instance.
  
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(MulticutInTrees_InstanceGeneration_InputTreeType_MulticutInTrees_InstanceGeneration_InputDemandPairsType_int_int_string_string_MulticutInTrees_Graphs_Graph_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__int_int)_dpType'></a>
`dpType` [InputDemandPairsType](HQSwiFMuIWZCACG77Epx_Q 'MulticutInTrees.InstanceGeneration.InputDemandPairsType')  
The [InputDemandPairsType](HQSwiFMuIWZCACG77Epx_Q 'MulticutInTrees.InstanceGeneration.InputDemandPairsType') used to generate the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.
  
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(MulticutInTrees_InstanceGeneration_InputTreeType_MulticutInTrees_InstanceGeneration_InputDemandPairsType_int_int_string_string_MulticutInTrees_Graphs_Graph_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__int_int)_treeSeed'></a>
`treeSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') in the instance.
  
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(MulticutInTrees_InstanceGeneration_InputTreeType_MulticutInTrees_InstanceGeneration_InputDemandPairsType_int_int_string_string_MulticutInTrees_Graphs_Graph_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__int_int)_dpSeed'></a>
`dpSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.
  
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(MulticutInTrees_InstanceGeneration_InputTreeType_MulticutInTrees_InstanceGeneration_InputDemandPairsType_int_int_string_string_MulticutInTrees_Graphs_Graph_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__int_int)_treeFileName'></a>
`treeFileName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the file from which the tree was generated.
  
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(MulticutInTrees_InstanceGeneration_InputTreeType_MulticutInTrees_InstanceGeneration_InputDemandPairsType_int_int_string_string_MulticutInTrees_Graphs_Graph_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__int_int)_dpFileName'></a>
`dpFileName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the file from which the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s were generated.
  
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(MulticutInTrees_InstanceGeneration_InputTreeType_MulticutInTrees_InstanceGeneration_InputDemandPairsType_int_int_string_string_MulticutInTrees_Graphs_Graph_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__int_int)_tree'></a>
`tree` [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
The tree of in the instance.
  
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(MulticutInTrees_InstanceGeneration_InputTreeType_MulticutInTrees_InstanceGeneration_InputDemandPairsType_int_int_string_string_MulticutInTrees_Graphs_Graph_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__int_int)_demandPairs'></a>
`demandPairs` [MulticutInTrees.CountedDatastructures.CountedCollection&lt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')  
The [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.
  
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(MulticutInTrees_InstanceGeneration_InputTreeType_MulticutInTrees_InstanceGeneration_InputDemandPairsType_int_int_string_string_MulticutInTrees_Graphs_Graph_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__int_int)_k'></a>
`k` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The size the cutset is allowed to be.
  
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(MulticutInTrees_InstanceGeneration_InputTreeType_MulticutInTrees_InstanceGeneration_InputDemandPairsType_int_int_string_string_MulticutInTrees_Graphs_Graph_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__int_int)_optimalK'></a>
`optimalK` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The minimum possible size the cutset can be.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [tree](o0NovICJ2fO8edL4ZELrJA#MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(MulticutInTrees_InstanceGeneration_InputTreeType_MulticutInTrees_InstanceGeneration_InputDemandPairsType_int_int_string_string_MulticutInTrees_Graphs_Graph_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__int_int)_tree 'MulticutInTrees.MulticutProblem.MulticutInstance.MulticutInstance(MulticutInTrees.InstanceGeneration.InputTreeType, MulticutInTrees.InstanceGeneration.InputDemandPairsType, int, int, string, string, MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, int, int).tree') or [demandPairs](o0NovICJ2fO8edL4ZELrJA#MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(MulticutInTrees_InstanceGeneration_InputTreeType_MulticutInTrees_InstanceGeneration_InputDemandPairsType_int_int_string_string_MulticutInTrees_Graphs_Graph_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__int_int)_demandPairs 'MulticutInTrees.MulticutProblem.MulticutInstance.MulticutInstance(MulticutInTrees.InstanceGeneration.InputTreeType, MulticutInTrees.InstanceGeneration.InputDemandPairsType, int, int, string, string, MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, int, int).demandPairs') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Thrown when [k](o0NovICJ2fO8edL4ZELrJA#MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(MulticutInTrees_InstanceGeneration_InputTreeType_MulticutInTrees_InstanceGeneration_InputDemandPairsType_int_int_string_string_MulticutInTrees_Graphs_Graph_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__int_int)_k 'MulticutInTrees.MulticutProblem.MulticutInstance.MulticutInstance(MulticutInTrees.InstanceGeneration.InputTreeType, MulticutInTrees.InstanceGeneration.InputDemandPairsType, int, int, string, string, MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, int, int).k') is smaller than zero.
