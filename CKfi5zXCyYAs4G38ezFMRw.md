#### [MulticutInTrees](home 'home')
### [MulticutInTrees.MulticutProblem](799Lf8pdYfCX5SUBMp3Kew 'MulticutInTrees.MulticutProblem').[MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance')
## MulticutInstance.MulticutInstance(int, int, CommandLineOptions) Constructor
Constructor for a [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance'). Checks using [options](CKfi5zXCyYAs4G38ezFMRw#MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_options 'MulticutInTrees.MulticutProblem.MulticutInstance.MulticutInstance(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions).options') whether the instance already exists. If so, grabs it from the files. If not, it creates it and writes it to the files.  
```csharp
public MulticutInstance(int treeSeed, int dpSeed, MulticutInTrees.CommandLineArguments.CommandLineOptions options);
```
#### Parameters
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_treeSeed'></a>
`treeSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') in the instance.
  
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_dpSeed'></a>
`dpSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.
  
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_options'></a>
`options` [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions')  
The [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions') given to the program.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [options](CKfi5zXCyYAs4G38ezFMRw#MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_options 'MulticutInTrees.MulticutProblem.MulticutInstance.MulticutInstance(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions).options') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
