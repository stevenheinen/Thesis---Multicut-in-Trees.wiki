#### [MulticutInTrees](home 'home')
## MulticutInTrees.InstanceGeneration Namespace
This part of the project contains the different ways to generate problem instances.  
### Classes

***
[CaterpillarGenerator](o5hMRXkrkUG8OPTiNnR51Q 'MulticutInTrees.InstanceGeneration.CaterpillarGenerator')

Class that can generate a random caterpillar.  

***
[Degree3TreeGenerator](9Ca4GCIXAivaBDXPBzyYfw 'MulticutInTrees.InstanceGeneration.Degree3TreeGenerator')

Class that generates a Degree3 tree, that is, a tree with bounded degree 3.  

***
[ErdosRenyiGraph](F60lJF_4szYzHV4+1FMIXg 'MulticutInTrees.InstanceGeneration.ErdosRenyiGraph')

Generator for a simple Erdos-Renyi graph.  

***
[FixedDemandPairsReader](KX_xFy5z9u3lxQH1PNSwIw 'MulticutInTrees.InstanceGeneration.FixedDemandPairsReader')

Class for reading [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s from a file.  

***
[FixedTreeReader](Yz3XXFcsKO3s3R+hPJwXig 'MulticutInTrees.InstanceGeneration.FixedTreeReader')

Class for reading a [AbstractGraph&lt;TEdge,TNode&gt;](o984yKl1hQoRQb6hQHQXmA 'MulticutInTrees.Graphs.AbstractGraph&lt;TEdge,TNode&gt;') from a file.  

***
[GNMGraph](W7IBC_58EGo4eesCo9Fxdg 'MulticutInTrees.InstanceGeneration.GNMGraph')

Generator for a random graph using the G(n, p) model.  

***
[InstanceFromCNFSAT](I+H_Bfhc68R2grqwJKB3+g 'MulticutInTrees.InstanceGeneration.InstanceFromCNFSAT')

Class that creates a [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance') from a file with a CNF-SAT instance.  
<br />  
Based on the method in Theorem 11 in [https://doi.org/10.1016/S0196-6774(03)00073-7](https://doi.org/10.1016/S0196-6774(03)00073-7 'https://doi.org/10.1016/S0196-6774(03)00073-7').  

***
[InstanceFromVertexCover](jsXlhibv71_iRVCEXGQEBQ 'MulticutInTrees.InstanceGeneration.InstanceFromVertexCover')

Class that creates a [MulticutInstance](_iPgU9fOGCFN42Q5_Sx3gg 'MulticutInTrees.MulticutProblem.MulticutInstance') from a file with a Vertex Cover instance.  
<br />  
Based on the method in Proposition 3.1 in [https://link.springer.com/article/10.1007/BF02523685](https://link.springer.com/article/10.1007/BF02523685 'https://link.springer.com/article/10.1007/BF02523685').  

***
[InstanceReaderWriter](ZQvoJkpJjJ9b0kOXD81uxg 'MulticutInTrees.InstanceGeneration.InstanceReaderWriter')

Class that handles writing instances to files and creating instances from such files.  

***
[KnownSolutionDemandPairs](4SrUiNSTscnvU8HjsSyu3Q 'MulticutInTrees.InstanceGeneration.KnownSolutionDemandPairs')

Generator class for [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s through a known solution.  

***
[LengthDistributionDemandPairs](bNWSdhQf_0+VEMNCwig40g 'MulticutInTrees.InstanceGeneration.LengthDistributionDemandPairs')

Class that generates [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s according to a length distribution.  

***
[RandomDemandPairs](eC2Z5b_7WjHnTUG_NjTodQ 'MulticutInTrees.InstanceGeneration.RandomDemandPairs')

Class that can generate random [DemandPair](JZB0x1jgCXTgRYcCG1A7Pg 'MulticutInTrees.MulticutProblem.DemandPair')s.  

***
[TreeFromPruferSequence](IORyLT7Dbvhg27Q3RtKb4w 'MulticutInTrees.InstanceGeneration.TreeFromPruferSequence')

Class that is able to generate a random tree from a Prüfer sequence.  
### Enums

***
[InputDemandPairsType](HQSwiFMuIWZCACG77Epx_Q 'MulticutInTrees.InstanceGeneration.InputDemandPairsType')

The type of input demand pairs used in an experiment.  

***
[InputTreeType](XQjsoKi7i6a3xQUbSQc65w 'MulticutInTrees.InstanceGeneration.InputTreeType')

The type of input tree used in an experiment.  
