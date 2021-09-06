#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Experiments](RD+hxX7G0NqQKpLWA5y8Eg 'MulticutInTrees.Experiments').[ExperimentManager](8rEbv4fLx8C1bWn1GWh23A 'MulticutInTrees.Experiments.ExperimentManager')
## ExperimentManager.FormatParseOutput(string, int, int, int, int, CommandLineOptions) Method
Formats the input the program got from the command line arguments into a nice message.  
```csharp
private static string FormatParseOutput(string experimentMessage, int treeSeed, int dpSeed, int currentExperiment, int currentRepetition, MulticutInTrees.CommandLineArguments.CommandLineOptions options);
```
#### Parameters
<a name='MulticutInTrees_Experiments_ExperimentManager_FormatParseOutput(string_int_int_int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_experimentMessage'></a>
`experimentMessage` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The message that is specific to an experiment.
  
<a name='MulticutInTrees_Experiments_ExperimentManager_FormatParseOutput(string_int_int_int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_treeSeed'></a>
`treeSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') in the instance.
  
<a name='MulticutInTrees_Experiments_ExperimentManager_FormatParseOutput(string_int_int_int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_dpSeed'></a>
`dpSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.
  
<a name='MulticutInTrees_Experiments_ExperimentManager_FormatParseOutput(string_int_int_int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_currentExperiment'></a>
`currentExperiment` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The index of the current experiment in [1..numberOfExperiments].
  
<a name='MulticutInTrees_Experiments_ExperimentManager_FormatParseOutput(string_int_int_int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_currentRepetition'></a>
`currentRepetition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
How many times this exact experiment has been executed.
  
<a name='MulticutInTrees_Experiments_ExperimentManager_FormatParseOutput(string_int_int_int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_options'></a>
`options` [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions')  
The options given to the program via the command line.
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') with a formatted representation of the command line arguments.
