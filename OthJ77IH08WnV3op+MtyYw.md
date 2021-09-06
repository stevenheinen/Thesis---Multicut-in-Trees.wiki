#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Experiments](RD+hxX7G0NqQKpLWA5y8Eg 'MulticutInTrees.Experiments')
## ExperimentOutput Class
Class containing the output of an experiment.  
```csharp
public class ExperimentOutput
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ExperimentOutput  
### Constructors

***
[ExperimentOutput(int, int, InputTreeType, InputDemandPairsType, AlgorithmType, int, int, string, string, int, int, bool, int, int, int, PerformanceMeasurements, ReadOnlyCollection&lt;PerformanceMeasurements&gt;)](6cqdYv9sSC051P9v498QxQ 'MulticutInTrees.Experiments.ExperimentOutput.ExperimentOutput(int, int, MulticutInTrees.InstanceGeneration.InputTreeType, MulticutInTrees.InstanceGeneration.InputDemandPairsType, MulticutInTrees.Algorithms.AlgorithmType, int, int, string, string, int, int, bool, int, int, int, MulticutInTrees.MulticutProblem.PerformanceMeasurements, System.Collections.ObjectModel.ReadOnlyCollection&lt;MulticutInTrees.MulticutProblem.PerformanceMeasurements&gt;)')

Constructor for a [ExperimentOutput](OthJ77IH08WnV3op+MtyYw 'MulticutInTrees.Experiments.ExperimentOutput').  
### Properties

***
[Algorithm](33zqzMeQBe4et1DS6wzRZw 'MulticutInTrees.Experiments.ExperimentOutput.Algorithm')

The [AlgorithmType](H5BOnZMNf5F7QwFP73Mm3g 'MulticutInTrees.Algorithms.AlgorithmType') used to solve the instance.  

***
[AlgorithmOperations](kErLqT7I2ZaTFXdnjjgSyA 'MulticutInTrees.Experiments.ExperimentOutput.AlgorithmOperations')

The [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') the [Algorithm](33zqzMeQBe4et1DS6wzRZw 'MulticutInTrees.Experiments.ExperimentOutput.Algorithm') itself used.  

***
[DemandPairs](7VNimvdL+r27CWdTKq5RVg 'MulticutInTrees.Experiments.ExperimentOutput.DemandPairs')

The original number of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.  

***
[DPFileName](n5mRk1v2a0vOm1DpWxItnQ 'MulticutInTrees.Experiments.ExperimentOutput.DPFileName')

The name of the file from which the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s were generated.  

***
[DPSeed](NWXU9N3NdC90dyLWYGTC1A 'MulticutInTrees.Experiments.ExperimentOutput.DPSeed')

The seed used for the random number generator for the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.  

***
[DPType](g3r3Cl8xjDHvo7oTC1b6YA 'MulticutInTrees.Experiments.ExperimentOutput.DPType')

The [InputDemandPairsType](HQSwiFMuIWZCACG77Epx_Q 'MulticutInTrees.InstanceGeneration.InputDemandPairsType') used to generate the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.  

***
[MaxSolutionSize](R47FDOd3degaXkQSk4GDsA 'MulticutInTrees.Experiments.ExperimentOutput.MaxSolutionSize')

The maximum size the solution is allowed to be in this experiment.  

***
[Nodes](42O8Z9pP3ksfU4KybNLlmQ 'MulticutInTrees.Experiments.ExperimentOutput.Nodes')

The original number of nodes in the instance.  

***
[OptimalMaxSolutionSize](h1BKSkAVl6iS2zESv+ubVw 'MulticutInTrees.Experiments.ExperimentOutput.OptimalMaxSolutionSize')

The minimum possible solution size for this instance.  

***
[ReductionRulesOperations](Ehg9UNqs3lBm3MvWsBu91Q 'MulticutInTrees.Experiments.ExperimentOutput.ReductionRulesOperations')

[System.Collections.ObjectModel.ReadOnlyCollection&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.ObjectModel.ReadOnlyCollection-1 'System.Collections.ObjectModel.ReadOnlyCollection`1') of the [PerformanceMeasurements](fxYJXJDMlOkFyKDVpX0AzQ 'MulticutInTrees.MulticutProblem.PerformanceMeasurements') per [ReductionRule](w00+DXtKnUzlo+AX40T9nw 'MulticutInTrees.ReductionRules.ReductionRule') in the algorithm.  
            

***
[RemainingDPs](JgSqGNdl3F9gMmURtSXTYg 'MulticutInTrees.Experiments.ExperimentOutput.RemainingDPs')

The remaining number of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the kernel.  

***
[RemainingK](TkPpiHekqNMnOunweGsjjw 'MulticutInTrees.Experiments.ExperimentOutput.RemainingK')

The number of edges that can still be cut in the kernel.  

***
[RemainingNodes](h0W8PGW+ENLDnQCzxxOIeg 'MulticutInTrees.Experiments.ExperimentOutput.RemainingNodes')

The remaining number of nodes in the kernel.  

***
[Solvable](fxMYS5bMp58OsxJ3hPtGlQ 'MulticutInTrees.Experiments.ExperimentOutput.Solvable')

Whether the instance is solvable.  

***
[TreeFileName](fn6GS3dgBHbGhxUOE6aCrQ 'MulticutInTrees.Experiments.ExperimentOutput.TreeFileName')

The name of the file from which the tree was generated.  

***
[TreeSeed](HqwQ5lah4sNUvuKPk0JKCA 'MulticutInTrees.Experiments.ExperimentOutput.TreeSeed')

The seed used for the random number generator for the [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') in the instance.  

***
[TreeType](cIPIFSXygp7ZUgTWLLSp7A 'MulticutInTrees.Experiments.ExperimentOutput.TreeType')

The [InputTreeType](XQjsoKi7i6a3xQUbSQc65w 'MulticutInTrees.InstanceGeneration.InputTreeType') used to generate the tree in the instance.  
