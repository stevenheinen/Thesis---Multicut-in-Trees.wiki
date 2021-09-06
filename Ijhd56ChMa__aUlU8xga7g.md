#### [MulticutInTrees](home 'home')
### [MulticutInTrees.MulticutProblem](799Lf8pdYfCX5SUBMp3Kew 'MulticutInTrees.MulticutProblem').[MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance')
## MulticutInstance.CreateInputTreeAndDemandPairs(int, int, CommandLineOptions) Method
Create the input [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') and [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s given the commandline options.  
```csharp
private static (MulticutInTrees.Graphs.Graph tree,MulticutInTrees.CountedDatastructures.CountedCollection<MulticutInTrees.MulticutProblem.DemandPair> demandPairs,int optimalK) CreateInputTreeAndDemandPairs(int treeSeed, int dpSeed, MulticutInTrees.CommandLineArguments.CommandLineOptions options);
```
#### Parameters
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_CreateInputTreeAndDemandPairs(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_treeSeed'></a>
`treeSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed for the current random number generator for the [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph').
  
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_CreateInputTreeAndDemandPairs(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_dpSeed'></a>
`dpSeed` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The seed for the current random number generator for the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s.
  
<a name='MulticutInTrees_MulticutProblem_MulticutInstance_CreateInputTreeAndDemandPairs(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_options'></a>
`options` [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions')  
The [CommandLineOptions](ir+sWF4uWydRVWtRbFD00w 'MulticutInTrees.CommandLineArguments.CommandLineOptions').
  
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MulticutInTrees.CountedDatastructures.CountedCollection&lt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')[DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')[&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
A tuple with a [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph'), a [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s, and the optimal K value for this instance.
#### Exceptions
[System.ApplicationException](https://docs.microsoft.com/en-us/dotnet/api/System.ApplicationException 'System.ApplicationException')  
Thrown when an invalid combination of [InputTreeType](73sS0ddila8ittO6ghZzPw 'MulticutInTrees.CommandLineArguments.CommandLineOptions.InputTreeType') and [InputDemandPairsType](xbs_r_GHtlajdXIhepJAzQ 'MulticutInTrees.CommandLineArguments.CommandLineOptions.InputDemandPairsType') is provided.
[System.Exception](https://docs.microsoft.com/en-us/dotnet/api/System.Exception 'System.Exception')  
Thrown when Gurobi finds a differently sized solution than expected when creating [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s through a known solution.
