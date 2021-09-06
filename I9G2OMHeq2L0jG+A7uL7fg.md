#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Experiments](RD+hxX7G0NqQKpLWA5y8Eg 'MulticutInTrees.Experiments').[ExperimentManager](8rEbv4fLx8C1bWn1GWh23A 'MulticutInTrees.Experiments.ExperimentManager')
## ExperimentManager.RunExperiment(CommandLineOptions) Method
Run an experiment given the command line options.  
```csharp
internal static void RunExperiment(MulticutInTrees.CommandLineArguments.CommandLineOptions options);
```
#### Parameters
<a name='MulticutInTrees_Experiments_ExperimentManager_RunExperiment(MulticutInTrees_CommandLineArguments_CommandLineOptions)_options'></a>
`options` [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions')  
The options given to the program via the command line.
  
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [options](I9G2OMHeq2L0jG+A7uL7fg#MulticutInTrees_Experiments_ExperimentManager_RunExperiment(MulticutInTrees_CommandLineArguments_CommandLineOptions)_options 'MulticutInTrees.Experiments.ExperimentManager.RunExperiment(MulticutInTrees.CommandLineArguments.CommandLineOptions).options') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/System.NotSupportedException 'System.NotSupportedException')  
Thrown when there is no experiment that can be executed given these command line options.
