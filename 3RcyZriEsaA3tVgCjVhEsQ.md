#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Experiments](RD+hxX7G0NqQKpLWA5y8Eg 'MulticutInTrees.Experiments').[ExperimentManager](8rEbv4fLx8C1bWn1GWh23A 'MulticutInTrees.Experiments.ExperimentManager')
## ExperimentManager.RunBruteForceAlgorithm(int, int, int, int, CommandLineOptions) Method
Runs the Brute Force algorithm on the instance corresponding to the given command line options.  
```csharp
private static MulticutInTrees.Experiments.ExperimentOutput RunBruteForceAlgorithm(int treeSeed, int dpSeed, int currentExperiment, int currentRepetition, MulticutInTrees.CommandLineArguments.CommandLineOptions options);
```
#### Parameters
<a name='MulticutInTrees_Experiments_ExperimentManager_RunBruteForceAlgorithm(int_int_int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_treeSeed'></a>
`treeSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') in the instance.
  
<a name='MulticutInTrees_Experiments_ExperimentManager_RunBruteForceAlgorithm(int_int_int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_dpSeed'></a>
`dpSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed used for the random number generator for the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.
  
<a name='MulticutInTrees_Experiments_ExperimentManager_RunBruteForceAlgorithm(int_int_int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_currentExperiment'></a>
`currentExperiment` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The index of the current experiment in [1..numberOfExperiments].
  
<a name='MulticutInTrees_Experiments_ExperimentManager_RunBruteForceAlgorithm(int_int_int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_currentRepetition'></a>
`currentRepetition` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
How many times this exact experiment has been executed.
  
<a name='MulticutInTrees_Experiments_ExperimentManager_RunBruteForceAlgorithm(int_int_int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_options'></a>
`options` [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions')  
The options given to the program via the command line.
  
#### Returns
[ExperimentOutput](OthJ77IH08WnV3op+MtyYw 'MulticutInTrees.Experiments.ExperimentOutput')  
An [ExperimentOutput](OthJ77IH08WnV3op+MtyYw 'MulticutInTrees.Experiments.ExperimentOutput') with the results of this experiment.
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [options](3RcyZriEsaA3tVgCjVhEsQ#MulticutInTrees_Experiments_ExperimentManager_RunBruteForceAlgorithm(int_int_int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_options 'MulticutInTrees.Experiments.ExperimentManager.RunBruteForceAlgorithm(int, int, int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions).options') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
