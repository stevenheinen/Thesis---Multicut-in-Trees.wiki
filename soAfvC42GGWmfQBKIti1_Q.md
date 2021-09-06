#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CommandLineArguments](8FnJi1CXQW8K+j80BnIqbg 'MulticutInTrees.CommandLineArguments').[CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions')
## CommandLineOptions.DemandPairSeed Property
The seed to use for the random number generator that generates the demand pairs for the experiments. Note: when there are multiple repetitions, the seed used is this argument + the repetition (0-based). For example, with seed 0 and 5 repetitions, the experiments use seeds 0, 1, 2, 3 and 4 respectively.  
```csharp
public int DemandPairSeed { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
