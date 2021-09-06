#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CommandLineArguments](8FnJi1CXQW8K+j80BnIqbg 'MulticutInTrees.CommandLineArguments')
## CommandLineOptions Class
Class containing all command line options for this project.  
```csharp
public class CommandLineOptions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CommandLineOptions  
### Properties

***
[AlgorithmType](33J+yM7pcERDO4qBhkkSAg 'MulticutInTrees.CommandLineArguments.CommandLineOptions.AlgorithmType')

The type of algorithm to run.  

***
[DemandPairFilePath](gMd7mA2LHf3tzACSaw4gxw 'MulticutInTrees.CommandLineArguments.CommandLineOptions.DemandPairFilePath')

The path to the file with the endpoints of the demand pairs. Only necessary for fixed input demand pairs.  

***
[DemandPairSeed](soAfvC42GGWmfQBKIti1_Q 'MulticutInTrees.CommandLineArguments.CommandLineOptions.DemandPairSeed')

The seed to use for the random number generator that generates the demand pairs for the experiments. Note: when there are multiple repetitions, the seed used is this argument + the repetition (0-based). For example, with seed 0 and 5 repetitions, the experiments use seeds 0, 1, 2, 3 and 4 respectively.  

***
[DistanceDistribution](WHblo9z_SbvUJsdgyOx77A 'MulticutInTrees.CommandLineArguments.CommandLineOptions.DistanceDistribution')

The preferred length distribution of the demand pairs.  

***
[Experiments](_pek4_KSMKE6mmlD6SIq0Q 'MulticutInTrees.CommandLineArguments.CommandLineOptions.Experiments')

The number of experiments to run with these settings. Each experiment starts with its own random number generator, that is seeded as the seed argument plus the number of the current experiment. Only works for generated input. When input is read from a file, this option will be used as a multiplier for the number of repetitions per experiment  

***
[InputDemandPairsType](xbs_r_GHtlajdXIhepJAzQ 'MulticutInTrees.CommandLineArguments.CommandLineOptions.InputDemandPairsType')

How to generate the demand pairs for this instance.  

***
[InputTreeType](73sS0ddila8ittO6ghZzPw 'MulticutInTrees.CommandLineArguments.CommandLineOptions.InputTreeType')

How to generate the tree for this instance.  

***
[InstanceDirectory](d_bTQxIkEKSMNLJRhB7WQg 'MulticutInTrees.CommandLineArguments.CommandLineOptions.InstanceDirectory')

The directory where the instances are stored or should be stored.  

***
[InstanceFilePath](SXag8PDiA8Pxo9ii20CRLg 'MulticutInTrees.CommandLineArguments.CommandLineOptions.InstanceFilePath')

The path to the file with either the CNF-SAT or Vertex Cover instance, or the fixed tree. Only necessary for CNFSAT, VertexCover or Fixed input tree types.  

***
[MaxSolutionSize](j64DrWNyJWCt_drPbSUTxw 'MulticutInTrees.CommandLineArguments.CommandLineOptions.MaxSolutionSize')

The maximum size the solution is allowed to be. If this value is 0 or smaller, the optimal possible value will be used.  

***
[MIPTimeLimit](57JRVv2CW1+SgC2xNgKFCw 'MulticutInTrees.CommandLineArguments.CommandLineOptions.MIPTimeLimit')

The maximum time that can be spent by the MIP solver to compute the optimal solution.  

***
[NumberOfDemandPairs](u7+ouct9_UI0pzBN+TBz_w 'MulticutInTrees.CommandLineArguments.CommandLineOptions.NumberOfDemandPairs')

The number of Demand Pairs in the instance.  

***
[NumberOfNodes](7htOM+GsjhIL7GpJzCTS9g 'MulticutInTrees.CommandLineArguments.CommandLineOptions.NumberOfNodes')

The number of nodes in this instance.  

***
[OutputDirectory](ca4qB9YHqLgbzBz6yPMWRQ 'MulticutInTrees.CommandLineArguments.CommandLineOptions.OutputDirectory')

The directory where the output of the experiments should be saved.  

***
[Overwrite](JLW2WE6a+mfz4VKzD6EIaQ 'MulticutInTrees.CommandLineArguments.CommandLineOptions.Overwrite')

Whether to overwrite existing instances if they already exist.  

***
[Repetitions](7wCrOa6D+0Jmud+kOUD_sg 'MulticutInTrees.CommandLineArguments.CommandLineOptions.Repetitions')

The number of repetitions to run per experiment.  

***
[TreeSeed](qTmudIrRrvK3t1n1Z9I39Q 'MulticutInTrees.CommandLineArguments.CommandLineOptions.TreeSeed')

The seed to use for the random number generator that generates the tree for the experiments. Note: when there are multiple repetitions, the seed used is this argument + the repetition (0-based). For example, with seed 0 and 5 repetitions, the experiments use seeds 0, 1, 2, 3 and 4 respectively.  

***
[Verbose](b511hoBdCBOcAbbzN9vyjg 'MulticutInTrees.CommandLineArguments.CommandLineOptions.Verbose')

Whether the program should run in debug mode.  
