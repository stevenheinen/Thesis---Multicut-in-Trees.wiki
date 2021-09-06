#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration').[InstanceReaderWriter](ZQvoJkpJjJ9b0kOXD81uxg 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter')
## InstanceReaderWriter.CreateFilePath(int, int, CommandLineOptions) Method
Create the path of the file with the correct identifiers.  
```csharp
private static string CreateFilePath(int treeSeed, int dpSeed, MulticutInTrees.CommandLineArguments.CommandLineOptions options);
```
#### Parameters
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_CreateFilePath(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_treeSeed'></a>
`treeSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') in the instance.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_CreateFilePath(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_dpSeed'></a>
`dpSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.
  
<a name='MulticutInTrees_InstanceGeneration_InstanceReaderWriter_CreateFilePath(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_options'></a>
`options` [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions')  
The [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions') for this experiment.
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The path of the file for the instance with the given parameters.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [options](NLHMHF49dvPkAEgfi8O5Ug#MulticutInTrees_InstanceGeneration_InstanceReaderWriter_CreateFilePath(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_options 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter.CreateFilePath(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions).options') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
