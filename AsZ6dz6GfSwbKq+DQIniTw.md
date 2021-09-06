#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[InstanceReaderWriter](ZQvoJkpJjJ9b0kOXD81uxg 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter')
## InstanceReaderWriter.ReadInstance(int, int, CommandLineOptions) Method
Read an instance from a file.  
```csharp
public static (MulticutInTrees.Graphs.Graph tree,MulticutInTrees.CountedDatastructures.CountedCollection<MulticutInTrees.MulticutProblem.DemandPair> demandPairs,int optimalK) ReadInstance(int treeSeed, int dpSeed, MulticutInTrees.CommandLineArguments.CommandLineOptions options);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_ReadInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_treeSeed'></a>
`treeSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') in the instance.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_ReadInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_dpSeed'></a>
`dpSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_ReadInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_options'></a>
`options` [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions')  
The [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions') for this experiment.
  
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MulticutInTrees.CountedDatastructures.CountedCollection&lt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
If the file with this instance exists: a tuple with the [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph'), a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s and the optimal K value. Otherwise, a tuple with [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null'), [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null') and -1.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [options](AsZ6dz6GfSwbKq+DQIniTw#MulticutInTrees_InstanceGeneration_InstanceReaderWriter_ReadInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_options 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter.ReadInstance(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions).options') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[BadFileFormatException](bjZznvFRgXZW7etcLv3t5Q 'MulticutInTrees.Exceptions.BadFileFormatException')  
Thrown when one of the lines in the file we are reading is not in the correct format.
