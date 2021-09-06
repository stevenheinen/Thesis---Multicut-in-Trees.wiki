#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[InstanceReaderWriter](ZQvoJkpJjJ9b0kOXD81uxg 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter')
## InstanceReaderWriter.WriteInstance(int, int, CommandLineOptions, Graph, IEnumerable&lt;DemandPair&gt;, int) Method
Write an instance to a file.  
```csharp
public static void WriteInstance(int treeSeed, int dpSeed, MulticutInTrees.CommandLineArguments.CommandLineOptions options, MulticutInTrees.Graphs.Graph tree, System.Collections.Generic.IEnumerable<MulticutInTrees.MulticutProblem.DemandPair> demandPairs, int optimalK);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_WriteInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions_MulticutInTrees_Graphs_Graph_System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair__int)_treeSeed'></a>
`treeSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') in the instance.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_WriteInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions_MulticutInTrees_Graphs_Graph_System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair__int)_dpSeed'></a>
`dpSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_WriteInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions_MulticutInTrees_Graphs_Graph_System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair__int)_options'></a>
`options` [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions')  
The [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions') for this experiment.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_WriteInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions_MulticutInTrees_Graphs_Graph_System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair__int)_tree'></a>
`tree` [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')  
The [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') to be written.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_WriteInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions_MulticutInTrees_Graphs_Graph_System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair__int)_demandPairs'></a>
`demandPairs` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s to be written.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_WriteInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions_MulticutInTrees_Graphs_Graph_System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair__int)_optimalK'></a>
`optimalK` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The optimal K value for the current instance.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [options](eblwjFbvY4koUY0wFVldhw#MulticutInTrees_InstanceGeneration_InstanceReaderWriter_WriteInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions_MulticutInTrees_Graphs_Graph_System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair__int)_options 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter.WriteInstance(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions, MulticutInTrees.Graphs.Graph, System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, int).options'), [tree](eblwjFbvY4koUY0wFVldhw#MulticutInTrees_InstanceGeneration_InstanceReaderWriter_WriteInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions_MulticutInTrees_Graphs_Graph_System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair__int)_tree 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter.WriteInstance(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions, MulticutInTrees.Graphs.Graph, System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, int).tree') or [demandPairs](eblwjFbvY4koUY0wFVldhw#MulticutInTrees_InstanceGeneration_InstanceReaderWriter_WriteInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions_MulticutInTrees_Graphs_Graph_System_Collections_Generic_IEnumerable_MulticutInTrees_MulticutProblem_DemandPair__int)_demandPairs 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter.WriteInstance(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions, MulticutInTrees.Graphs.Graph, System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, int).demandPairs') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.UnauthorizedAccessException](https://docs.microsoft.com/en-us/dotnet/api/System.UnauthorizedAccessException 'System.UnauthorizedAccessException')  
Thrown when the file to write to cannot be opened.
