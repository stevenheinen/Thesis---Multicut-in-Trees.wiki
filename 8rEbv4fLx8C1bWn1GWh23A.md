#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Experiments](RD+hxX7G0NqQKpLWA5y8Eg 'MulticutInTrees.Experiments')
## ExperimentManager Class
Class that manages the experiments that are run. Contains methods to run the correct experiments given the command line options.  
```csharp
internal static class ExperimentManager
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ExperimentManager  
### Methods

***
[CreateAlgorithmInstance(AlgorithmType, MulticutInstance)](C7j2aMJFtEtXLpaaa4t3RA 'MulticutInTrees.Experiments.ExperimentManager.CreateAlgorithmInstance(MulticutInTrees.Algorithms.AlgorithmType, MulticutInTrees.MulticutProblem.MulticutInstance)')

Returns an instance of the correct subclass of [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') given [algorithmType](C7j2aMJFtEtXLpaaa4t3RA#MulticutInTrees_Experiments_ExperimentManager_CreateAlgorithmInstance(MulticutInTrees_Algorithms_AlgorithmType_MulticutInTrees_MulticutProblem_MulticutInstance)_algorithmType 'MulticutInTrees.Experiments.ExperimentManager.CreateAlgorithmInstance(MulticutInTrees.Algorithms.AlgorithmType, MulticutInTrees.MulticutProblem.MulticutInstance).algorithmType').  

***
[FormatParseOutput(string, int, int, int, int, CommandLineOptions)](UyJLCdGAwrkB+0wj8WVbIg 'MulticutInTrees.Experiments.ExperimentManager.FormatParseOutput(string, int, int, int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions)')

Formats the input the program got from the command line arguments into a nice message.  

***
[RunBranchingAlgorithm(int, int, int, int, CommandLineOptions)](yBYZdwftjndki5ENeFWUPA 'MulticutInTrees.Experiments.ExperimentManager.RunBranchingAlgorithm(int, int, int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions)')

Runs an experiment with the branching algorithm.  

***
[RunBruteForceAlgorithm(int, int, int, int, CommandLineOptions)](3RcyZriEsaA3tVgCjVhEsQ 'MulticutInTrees.Experiments.ExperimentManager.RunBruteForceAlgorithm(int, int, int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions)')

Runs the Brute Force algorithm on the instance corresponding to the given command line options.  

***
[RunExperiment(CommandLineOptions)](I9G2OMHeq2L0jG+A7uL7fg 'MulticutInTrees.Experiments.ExperimentManager.RunExperiment(MulticutInTrees.CommandLineArguments.CommandLineOptions)')

Run an experiment given the command line options.  

***
[RunGenerateInstance(int, int, int, int, CommandLineOptions)](_8JRKCtoKR_Aq7LRh0m5BQ 'MulticutInTrees.Experiments.ExperimentManager.RunGenerateInstance(int, int, int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions)')

Does not run any algorithm, but does generate instances for future use. If these instances do not exist already, the Gurobi MIP solver will be used to compute the optimal K value for these instances.  

***
[RunGurobiMIPAlgorithm(int, int, int, int, CommandLineOptions)](xvTSkDtvAbIR795bO9qOxw 'MulticutInTrees.Experiments.ExperimentManager.RunGurobiMIPAlgorithm(int, int, int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions)')

Uses the Gurobi MIP solver to determine the smallest possible solution size on this instance.  

***
[RunKernelisationAlgorithm(int, int, int, int, CommandLineOptions)](c8MOwbn7gb1yN8lxykveKQ 'MulticutInTrees.Experiments.ExperimentManager.RunKernelisationAlgorithm(int, int, int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions)')

Runs an experiment with a kernelisation algorithm.  

***
[RunMultipleExperiments(CommandLineOptions, Func&lt;int,int,int,int,CommandLineOptions,ExperimentOutput&gt;)](J6F6j5f2x0oRxiMIxAqlFA 'MulticutInTrees.Experiments.ExperimentManager.RunMultipleExperiments(MulticutInTrees.CommandLineArguments.CommandLineOptions, System.Func&lt;int,int,int,int,MulticutInTrees.CommandLineArguments.CommandLineOptions,MulticutInTrees.Experiments.ExperimentOutput&gt;)')

Runs a number of experiments.  
