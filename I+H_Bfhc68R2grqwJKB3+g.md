#### [MulticutInTrees](home 'home')
### [MulticutInTrees.InstanceGeneration](hpS9OnlNpdmb73UEme4oKQ 'MulticutInTrees.InstanceGeneration')
## InstanceFromCNFSAT Class
Class that creates a [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance') from a file with a CNF-SAT instance.  
<br />  
Based on the method in Theorem 11 in [https://doi.org/10.1016/S0196-6774(03)00073-7](https://doi.org/10.1016/S0196-6774(03)00073-7 'https://doi.org/10.1016/S0196-6774(03)00073-7').  
```csharp
public static class InstanceFromCNFSAT
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; InstanceFromCNFSAT  
### Fields

***
[MockCounter](cWGnih9xYsIT6Ae8WOEAiQ 'MulticutInTrees.InstanceGeneration.InstanceFromCNFSAT.MockCounter')

[Counter](n2c5nlE9Q7DJREsHeRcjYw 'MulticutInTrees.CountedDatastructures.Counter') that can be used for operations that should not affect performance.  
            
### Methods

***
[AddClausesToGraph(List&lt;List&lt;int&gt;&gt;, Graph, Node, CountedCollection&lt;DemandPair&gt;, Dictionary&lt;int,Node&gt;, Random, uint, uint)](jbwHQT_iFFhaqoO2jtH_7g 'MulticutInTrees.InstanceGeneration.InstanceFromCNFSAT.AddClausesToGraph(System.Collections.Generic.List&lt;System.Collections.Generic.List&lt;int&gt;&gt;, MulticutInTrees.Graphs.Graph, MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, System.Collections.Generic.Dictionary&lt;int,MulticutInTrees.Graphs.Node&gt;, System.Random, uint, uint)')

Adds the structures for the clauses in the CNF-SAT instance to [graph](jbwHQT_iFFhaqoO2jtH_7g#MulticutInTrees_InstanceGeneration_InstanceFromCNFSAT_AddClausesToGraph(System_Collections_Generic_List_System_Collections_Generic_List_int___MulticutInTrees_Graphs_Graph_MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__System_Collections_Generic_Dictionary_int_MulticutInTrees_Graphs_Node__System_Random_uint_uint)_graph 'MulticutInTrees.InstanceGeneration.InstanceFromCNFSAT.AddClausesToGraph(System.Collections.Generic.List&lt;System.Collections.Generic.List&lt;int&gt;&gt;, MulticutInTrees.Graphs.Graph, MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, System.Collections.Generic.Dictionary&lt;int,MulticutInTrees.Graphs.Node&gt;, System.Random, uint, uint).graph') and their [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s to [demandPairs](jbwHQT_iFFhaqoO2jtH_7g#MulticutInTrees_InstanceGeneration_InstanceFromCNFSAT_AddClausesToGraph(System_Collections_Generic_List_System_Collections_Generic_List_int___MulticutInTrees_Graphs_Graph_MulticutInTrees_Graphs_Node_MulticutInTrees_CountedDatastructures_CountedCollection_MulticutInTrees_MulticutProblem_DemandPair__System_Collections_Generic_Dictionary_int_MulticutInTrees_Graphs_Node__System_Random_uint_uint)_demandPairs 'MulticutInTrees.InstanceGeneration.InstanceFromCNFSAT.AddClausesToGraph(System.Collections.Generic.List&lt;System.Collections.Generic.List&lt;int&gt;&gt;, MulticutInTrees.Graphs.Graph, MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, System.Collections.Generic.Dictionary&lt;int,MulticutInTrees.Graphs.Node&gt;, System.Random, uint, uint).demandPairs').  

***
[AddVariablesToGraph(int, Graph, CountedCollection&lt;DemandPair&gt;, Dictionary&lt;int,Node&gt;, Node, Random, uint, uint)](KSIGfxJpXiEHtQ96OoTCDQ 'MulticutInTrees.InstanceGeneration.InstanceFromCNFSAT.AddVariablesToGraph(int, MulticutInTrees.Graphs.Graph, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, System.Collections.Generic.Dictionary&lt;int,MulticutInTrees.Graphs.Node&gt;, MulticutInTrees.Graphs.Node, System.Random, uint, uint)')

Create a [Graph](gQUyBdUzPlwzLg3_39+_fA 'MulticutInTrees.Graphs.Graph') with a root, and the structure with variables. Also creates the [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s between the variables themselves.  

***
[CreateBackBoneStructure(int, Graph, Node, uint)](5+bQmC15Hdk+O_OWW2S7gg 'MulticutInTrees.InstanceGeneration.InstanceFromCNFSAT.CreateBackBoneStructure(int, MulticutInTrees.Graphs.Graph, MulticutInTrees.Graphs.Node, uint)')

Create a path in the graph to attach either nodes, variable structures or clause structures to.  

***
[CreateClauseStructure(List&lt;int&gt;, Graph, Node, CountedCollection&lt;DemandPair&gt;, Dictionary&lt;int,Node&gt;, Random, uint, uint)](vbdnW0SyCwiNJttgMWqmHA 'MulticutInTrees.InstanceGeneration.InstanceFromCNFSAT.CreateClauseStructure(System.Collections.Generic.List&lt;int&gt;, MulticutInTrees.Graphs.Graph, MulticutInTrees.Graphs.Node, MulticutInTrees.CountedDatastructures.CountedCollection&lt;MulticutInTrees.MulticutProblem.DemandPair&gt;, System.Collections.Generic.Dictionary&lt;int,MulticutInTrees.Graphs.Node&gt;, System.Random, uint, uint)')

Create the structure for a single clause.  

***
[GenerateInstance(CommandLineOptions)](pN7FJosq44iDrcXT20wanw 'MulticutInTrees.InstanceGeneration.InstanceFromCNFSAT.GenerateInstance(MulticutInTrees.CommandLineArguments.CommandLineOptions)')

Create an instance for MulticutInTrees from a file with a CNF-SAT instance.  

***
[ReadCNFSATInstance(string, Random)](u8TLj0F7Hisby_rczH+DHA 'MulticutInTrees.InstanceGeneration.InstanceFromCNFSAT.ReadCNFSATInstance(string, System.Random)')

Read the CNF-SAT instance from its file.  
