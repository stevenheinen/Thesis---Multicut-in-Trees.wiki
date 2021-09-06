#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration')
## InstanceReaderWriter Class
Class that handles writing instances to files and creating instances from such files.  
```csharp
public static class InstanceReaderWriter
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; InstanceReaderWriter  
### Fields

***
[MockCounter](A7glpP2ztmvFiwK65xdnpA 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter.MockCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that can be used for operations that should not affect performance.  
            
### Methods

***
[CreateFilePath(int, int, CommandLineOptions)](NLHMHF49dvPkAEgfi8O5Ug 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter.CreateFilePath(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions)')

Create the path of the file with the correct identifiers.  

***
[ReadDemandPairs(string, StreamReader, int)](JNqd5080nel6NJ6_J1vcUg 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter.ReadDemandPairs(string, System.IO.StreamReader, int)')

Read the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s from the instance file.  

***
[ReadEdges(string, StreamReader, int)](PjuBTpip2jwhIJPGoOWxfw 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter.ReadEdges(string, System.IO.StreamReader, int)')

Read the edges from the instance file.  

***
[ReadInstance(int, int, CommandLineOptions)](AsZ6dz6GfSwbKq+DQIniTw 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter.ReadInstance(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions)')

Read an instance from a file.  

***
[WriteInstance(int, int, CommandLineOptions, Graph, IEnumerable&lt;DemandPair&gt;, int)](eblwjFbvY4koUY0wFVldhw 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter.WriteInstance(int, int, MulticutInTrees.CommandLineArguments.CommandLineOptions, MulticutInTrees.Graphs.Graph, System.Collections.Generic.IEnumerable&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, int)')

Write an instance to a file.  
