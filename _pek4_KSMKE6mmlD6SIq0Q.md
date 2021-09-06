#### [MulticutInTrees](home 'home')
### [MulticutInTrees.CommandLineArguments](8FnJi1CXQW8K+j80BnIqbg 'MulticutInTrees.CommandLineArguments').[CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions')
## CommandLineOptions.Experiments Property
The number of experiments to run with these settings. Each experiment starts with its own random number generator, that is seeded as the seed argument plus the number of the current experiment. Only works for generated input. When input is read from a file, this option will be used as a multiplier for the number of repetitions per experiment  
```csharp
public int Experiments { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
