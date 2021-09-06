#### [MulticutInTrees](home 'home')
### [MulticutInTrees.Experiments](RD+hxX7G0NqQKpLWA5y8Eg 'MulticutInTrees.Experiments').[ExperimentManager](8rEbv4fLx8C1bWn1GWh23A 'MulticutInTrees.Experiments.ExperimentManager')
## ExperimentManager.CreateAlgorithmInstance(AlgorithmType, MulticutInstance) Method
Returns an instance of the correct subclass of [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm') given [algorithmType](C7j2aMJFtEtXLpaaa4t3RA#MulticutInTrees_Experiments_ExperimentManager_CreateAlgorithmInstance(MulticutInTrees_Algorithms_AlgorithmType_MulticutInTrees_MulticutProblem_MulticutInstance)_algorithmType 'MulticutInTrees.Experiments.ExperimentManager.CreateAlgorithmInstance(MulticutInTrees.Algorithms.AlgorithmType, MulticutInTrees.MulticutProblem.MulticutInstance).algorithmType').  
```csharp
private static MulticutInTrees.Algorithms.Algorithm CreateAlgorithmInstance(MulticutInTrees.Algorithms.AlgorithmType algorithmType, MulticutInTrees.MulticutProblem.MulticutInstance instance);
```
#### Parameters
<a name='MulticutInTrees_Experiments_ExperimentManager_CreateAlgorithmInstance(MulticutInTrees_Algorithms_AlgorithmType_MulticutInTrees_MulticutProblem_MulticutInstance)_algorithmType'></a>
`algorithmType` [AlgorithmType](H5BOnZMNf5F7QwFP73Mm3g 'MulticutInTrees.Algorithms.AlgorithmType')  
The [AlgorithmType](H5BOnZMNf5F7QwFP73Mm3g 'MulticutInTrees.Algorithms.AlgorithmType') the return type should have.
  
<a name='MulticutInTrees_Experiments_ExperimentManager_CreateAlgorithmInstance(MulticutInTrees_Algorithms_AlgorithmType_MulticutInTrees_MulticutProblem_MulticutInstance)_instance'></a>
`instance` [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance')  
The instance we are going to solve.
  
#### Returns
[Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm')  
An instance of a subclass of [Algorithm](oaK6S+D2xseyhEJgt8jPJQ 'MulticutInTrees.Algorithms.Algorithm').
#### Exceptions
[System.ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentNullException 'System.ArgumentNullException')  
Thrown when [instance](C7j2aMJFtEtXLpaaa4t3RA#MulticutInTrees_Experiments_ExperimentManager_CreateAlgorithmInstance(MulticutInTrees_Algorithms_AlgorithmType_MulticutInTrees_MulticutProblem_MulticutInstance)_instance 'MulticutInTrees.Experiments.ExperimentManager.CreateAlgorithmInstance(MulticutInTrees.Algorithms.AlgorithmType, MulticutInTrees.MulticutProblem.MulticutInstance).instance') is [null](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null').
[System.NotSupportedException](https://docs.microsoft.com/en-us/dotnet/api/System.NotSupportedException 'System.NotSupportedException')  
Thrown when [algorithmType](C7j2aMJFtEtXLpaaa4t3RA#MulticutInTrees_Experiments_ExperimentManager_CreateAlgorithmInstance(MulticutInTrees_Algorithms_AlgorithmType_MulticutInTrees_MulticutProblem_MulticutInstance)_algorithmType 'MulticutInTrees.Experiments.ExperimentManager.CreateAlgorithmInstance(MulticutInTrees.Algorithms.AlgorithmType, MulticutInTrees.MulticutProblem.MulticutInstance).algorithmType') is not supported as algorithm.
