#### [MulticutInTrees](home 'home')
### [MulticutInTrees.MulticutProblem](799Lf8pdYfCX5SUBMp3Kew 'MulticutInTrees.MulticutProblem')
## MulticutInstance Class
Class that represents an instance for the Multicut problem.  
```csharp
public class MulticutInstance
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; MulticutInstance  
### Constructors

***
[MulticutInstance(int, int, CommandLineOptions)](CKfi5zXCyYAs4G38ezFMRw 'MulticutInTrees.MulticutProblem.MulticutInstance.MulticutInstance(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions)')

Constructor for a [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance'). Checks using [options](CKfi5zXCyYAs4G38ezFMRw#MulticutInTrees_MulticutProblem_MulticutInstance_MulticutInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_options 'MulticutInTrees.MulticutProblem.MulticutInstance.MulticutInstance(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions).options') whether the instance already exists. If so, grabs it from the files. If not, it creates it and writes it to the files.  

***
[MulticutInstance(InputTreeType, InputDemandPairsType, int, int, string, string, Graph, CountedCollection&lt;DemandPair&gt;, int, int)](o0NovICJ2fO8edL4ZELrJA 'MulticutInTrees.MulticutProblem.MulticutInstance.MulticutInstance(MulticutInTrees.InstanceGeneration.InputTreeType, MulticutInTrees.InstanceGeneration.InputDemandPairsType, int, int, string, string, MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, int, int)')

Constructor for a [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance') with an already computed tree and list of demand pairs.  
### Properties

***
[DemandPairs](LUB3gqvaefxwxA_Xl23wbg 'MulticutInTrees.MulticutProblem.MulticutInstance.DemandPairs')

The [CountedCollection&lt;T&gt;](gzP2EbQ6ZXrDL0Z1Ywa7xw 'MulticutInTrees.CountedDatastructures.CountedCollection&lt;T&gt;') of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.  

***
[DPFileName](M2kmsbqvmwCtY8b5EhohdQ 'MulticutInTrees.MulticutProblem.MulticutInstance.DPFileName')

The name of the file from which the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s were generated.  

***
[DPSeed](NgRiN+v7vriLpEVMvEzbvA 'MulticutInTrees.MulticutProblem.MulticutInstance.DPSeed')

The seed used for the random number generator for the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.  

***
[DPType](YPujKIyCqeSBrWJ8QZVnqg 'MulticutInTrees.MulticutProblem.MulticutInstance.DPType')

The [InputDemandPairsType](HQSwiFMuIWZCACG77Epx_Q 'MulticutInTrees.InstanceGeneration.InputDemandPairsType') used to generate the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.  

***
[K](hZgfoLbh1R+kqdOnRbrSGw 'MulticutInTrees.MulticutProblem.MulticutInstance.K')

The maximum size the cutset is allowed to be.  

***
[NumberOfDemandPairs](BVBttKzbIoxEDqF+cFYkWA 'MulticutInTrees.MulticutProblem.MulticutInstance.NumberOfDemandPairs')

The original number of [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s in the instance.  

***
[NumberOfNodes](E+PXAWhMGB5CfifX72vMPQ 'MulticutInTrees.MulticutProblem.MulticutInstance.NumberOfNodes')

The original number of nodes in the instance.  

***
[OptimalK](zwb_JIPg6EEkUl0fD9zGxQ 'MulticutInTrees.MulticutProblem.MulticutInstance.OptimalK')

The minimum possible solution size for this instance.  

***
[Tree](sMcpoCSyYiB1UYYamVkA2Q 'MulticutInTrees.MulticutProblem.MulticutInstance.Tree')

The input [Tree](sMcpoCSyYiB1UYYamVkA2Q 'MulticutInTrees.MulticutProblem.MulticutInstance.Tree').  

***
[TreeFileName](a9YYdhMWZlqX3E386r_NlQ 'MulticutInTrees.MulticutProblem.MulticutInstance.TreeFileName')

The name of the file from which the tree was generated.  

***
[TreeSeed](ekbSqWR3xzs35SgqE_s1cg 'MulticutInTrees.MulticutProblem.MulticutInstance.TreeSeed')

The seed used for the random number generator for the [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') in the instance.  

***
[TreeType](y6JoDoOOHWx4XNx3cVy0CQ 'MulticutInTrees.MulticutProblem.MulticutInstance.TreeType')

The [InputTreeType](XQjsoKi7i6a3xQUbSQc65w 'MulticutInTrees.InstanceGeneration.InputTreeType') used to generate the tree in the instance.  
### Methods

***
[CreateInputTreeAndDemandPairs(int, int, CommandLineOptions)](Ijhd56ChMa__aUlU8xga7g 'MulticutInTrees.MulticutProblem.MulticutInstance.CreateInputTreeAndDemandPairs(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions)')

Create the input [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') and [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s given the commandline options.  

***
[CreateInstance(int, int, CommandLineOptions)](wH+Al08ZjG3jeyFQ+uscMQ 'MulticutInTrees.MulticutProblem.MulticutInstance.CreateInstance(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions)')

The instance corresponding to [options](wH+Al08ZjG3jeyFQ+uscMQ#MulticutInTrees_MulticutProblem_MulticutInstance_CreateInstance(int_int_MulticutInTrees_CommandLineArguments_CommandLineOptions)_options 'MulticutInTrees.MulticutProblem.MulticutInstance.CreateInstance(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions).options') does not exist yet, so we will create it here.  

***
[ParseLengthDistributionDictionary(string)](FaiP_nyf3LLl0rbD5tatDQ 'MulticutInTrees.MulticutProblem.MulticutInstance.ParseLengthDistributionDictionary(string)')

Parses the demand pair length distribution to a dictionary.  
